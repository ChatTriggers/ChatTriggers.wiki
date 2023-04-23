# ASM Injection

### Introduction: What is ASM?

Normally, ct.js modules run when the mod is initially loaded, and keep running for the duration the game is open. These modules are handled directly by the mod, and can be reloaded at any point with `/ct load`. While ct.js provides an extremely powerful API, and gives module creators access to the entire power of the JVM, sometimes that isn't enough.

Forge is a powerful framework, but it doesn't provide everything. And it can't. There will always be something someone wants to do that isn't included in forge. Because of this, many mods, including ct.js, utilitize JVM bytecode injection via [ASM](https://asm.ow2.io/) in order to modify base Minecraft classes to add features. ct.js uses this to add support for many triggers, including `screenshotTaken`, `spawnParticle`, and most of the Gui triggers. Fortunately, we also give this power to our module creators. 

This article will cover exactly how to inject your own code into a base Minecraft class. This article will **not** cover JVM bytecode, how it works, or the particular instructions. There are many resources online that you can use to learn about bytecode. 

_Note: ASM injection is only available in ct.js 1.1.0 or higher._

### Injecting into a class

Let's take a look at how we'd actually choose a class to inject into. As an example, let's print a message everytime the user takes a screenshot. We'll go through how to setup the module and metadata, how to format the files, how to target the correct class, and finally, how to actually write the ASM injection

### Setup

The first thing one needs to do to inject ASM is setup the `metadata.json` file. A module's ASM configuration is specified in it's `metadata.json` file. Let's create our metadata file.

```json
{
  "name": "ScreenshotTakenTrigger",
  "description": "Adds a screenshotTaken event",
  "asmEntry": "asm/asm.js"
}
```

The `asmEntry` key defines which file will be ran during the mod's ASM generation phase, however, unlike a regular entry point, the ASM entry file must be formatted a very specific way. The file can contain whatever is needed, such as imports from other ASM-related files, but it **must** have a default function export that takes one argument, which will be used to do the actual injection. In our case, we are putting all of our ASM-related code in an `asm` folder, to keep it separate from normal module code. 

Here is a barebones version of that `asm.js` file:

```js
export default ASM => {
    ASM.injectBuilder(
        'CLASSNAME',
        'METHODNAME',
        'METHOD_DESCRIPTION',
        'AT TARGET'
    ).instructions($ => { /* ASM here */ })
     .execute()
}
```

We start an ASM injection by calling `ASM.injectBuilder` with the details of our injection point. For our screenshot trigger, we're interested in injecting into `net.minecraft.util.ScreenShotHelper#saveScreenshot`. Note that, in ASM, classnames never have dots, they always use forward slashes. So the classname we would provide as the first argument would be `net/minecraft/util/ScreenShotHelper`, and the method name would be `saveScreenshot`. Using Intellij's decompiler, we can open that class and take a look at the method signature:

```java
public static IChatComponent saveScreenshot(File gameDirectory, int width, int height, Framebuffer buffer) {
    return saveScreenshot(gameDirectory, (String)null, width, height, buffer);
}
```

The descriptor for this method would be `(Ljava/io/File;IILnet/minecraft/client/shader/FrameBuffer;)Lnet/minecraft/util/IChatComponent;`. You can read more about method descriptors [here](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.3). We could just give the method this string manually, but having raw strings everywhere introduces a large possibility for error. Instead, we provide a utility in the `ASM` object for generating descriptions. In order to make this description with that utility, we would do the following:

```js
const { desc, L, ICHATCOMPONENT, FILE } = ASM;

const descriptor = desc(L(ICHATCOMPONENT), L(FILE), 'I', 'I', L('net/minecraft/client/shader/FrameBuffer'));
```

The first argument to the `desc` function is the method's return type. The rest of the arguments are the functions parameters, from first to last. We provide some common types as static members of the `ASM` object. Note that we have to call `L` with the provided types. This function simply adds an `L` at the beginning of the string, and an `;` at the end. The static string variables we provide do not include those characters because class descriptors do not have the `L` or `;`. If you were trying to use one of our built in objects for a class name descriptor, and they had those two characters, it would crash your game. So we provide the `L()` function to avoid string interpolation everywhere. (_Note that, similarly to the `L()` function, we also provide an `ARRAY()` function that adds an `[` at the beginning of a string_).

Finally, let's talk about `At` targets. ASM now knows which class we want to inject into, and which particular method we want to inject into, but it doesn't know where inside of that method we want to inject into. That's where `At` targets come in. There are five different `At` targets:

- `At.HEAD`
  - Targets the beginning of the method, before any other instruction
- `At.RETURN(<ordinal: number>)`
  - Targets a particular `return` instruction, selectable via the ordinal argument
- `At.INVOKE(<owner: string>, <name: string>, <descriptor: string>)`
  - Targets a particular function invokation described by the arguments
- `At.TAIL`
  - Similar to `At.HEAD`, but targets the end of the method, after all other instructions
- `At.CUSTOM(<finder: function>)`
  - Custom `At` selector, allows the function you pass in to find the desired location 

For our example, we want to inject into the beginning of the method. Let's see what our code looks like now:

```js
export default ASM => {
    const { desc, L, ICHATCOMPONENT, FILE } = ASM;

    ASM.injectBuilder(
        'net/minecraft/util/ScreenShotHelper',
        'saveScreenshot',
        desc(L(ICHATCOMPONENT), L(FILE), 'I', 'I', L('net/minecraft/client/shader/Framebuffer')),
        ASM.At(ASM.At.HEAD)
    ).instructions($ => { /* ASM here */ })
     .execute()
}
```

### ASM Generations

The actual ASM instructions happen in the `.instructions` block. ct.js's ASM functionality is powered by a library written by Falsehonesty called [ASMHelper](https://github.com/FalseHonesty/AsmHelper). For more information about the particular methods ASMHelper provides, see the respository. Since this article is not an ASM article, we will show the completed instructions block and explain some key concepts, but will not go in depth into the particulars of ASM. Here is the completed `instructions` block:

```js
export default ASM => {
    const {
        desc, L, ARRAY, JumpCondition,
        ICHATCOMPONENT, FILE, CANCELLABLE_EVENT, TRIGGER_TYPE, OBJECT, STRING, DOUBLE
    } = ASM;

    const className = 'net/minecraft/util/ScreenShotHelper';

    ASM.injectBuilder(
        className,
        'saveScreenshot',
        desc(ICHATCOMPONENT |> L, FILE |> L, 'I', 'I', 'net/minecraft/client/shader/Framebuffer' |> L),
        ASM.At(ASM.At.HEAD)
    )
        .methodMaps({
            getTimestampedPNGFileForDirectory: 'func_74290_a',
            saveScreenshot: 'func_148260_a'
        })
        .instructions($ => {
            $.createInstance(CANCELLABLE_EVENT, desc('V'));
            const event = $.astore();

            $.invokeStatic('com/chattriggers/ctjs/minecraft/libs/ChatLib', 'chat', desc('V', OBJECT |> L), $ => {
                    $.iconst_0().anewarray(OBJECT).invokeJS('myFunc');
                })
                .getStatic(TRIGGER_TYPE, 'ScreenshotTaken', L(TRIGGER_TYPE))
                .array(2, OBJECT, $ => {
                    $.aadd($ => {
                        $.createInstance(FILE, desc('V', FILE |> L, STRING |> L), $ => {
                            $.aload(0).ldc('screenshots');
                        })
                            .invokeStatic(className, 'getTimestampedPNGFileForDirectory', desc(FILE |> L, FILE |> L))
                            .invokeVirtual(FILE, 'getName', desc(STRING |> L));
                    })
                        .aadd($ => $.load(event));
                })
                .invokeVirtual(TRIGGER_TYPE, 'triggerAll', desc('V', OBJECT |> L |> ARRAY))
                .load(event)
                .invokeVirtual(CANCELLABLE_EVENT, 'isCancelled', desc('Z'))
                .ifClause([JumpCondition.FALSE], $ => $.aconst_null().areturn());
        })
        .execute()
}
```

The first thing to note is that any ASMHelper that takes a Kotlin lambda can simply be passed an arrow function, whose first argument is the lambda receiver. Secondly, we have used the pipeline operator to break up some function calls. Finally, let's talk about the `$.iconst_0().anewarray(OBJECT).invokeJS('myFunc');` line.

### ASM Exposed Functions

With pure ASM injection, some features would not be possible. For example, incrementing a module state variable everytime something in a base Minecraft class happened. That Minecraft class has no idea about your module, so it certainly cannot access it's variables or local scope. This is where "ASM Exposed Functions" come into play. With ct.js's ASM feature, you can export JavaScript functions which run during module execution (and can access anything a normal module can), but are invoked in the target of an ASM injection. Let's take a look at how we would use this to our advantage.

Exposed Function files are very similar to the ASM entry point file in that they **must** have a default function export that takes a single argument. Unlike the ASM entry point file, a module can have as many exposed functions as it needs. As always, this starts in the `metadata.json` file:

```json5
{
    // other fields omitted
    "asmExposedFunctions": {
        "myFunc1": "asm/functions/f1.js",
        "myFunc2": "asm/functions/f2.js",
        // ...
    }
}
```

The keys of the `asmExposedFunctions` object are the function IDs, and the values are the file paths of the respective functions. The function ID is what you pass to `invokeJS` when you want to call the respective function.

For our screenshot example, our `asmExposedFunctions` would be the following object: `{ "myfunc": "asm/functions/myfunc.js" }`. Let's look at the contents of that file:

```js
import { myVariable } from './myModule.js';

export default () => {
    return myVariable;
}
```

As you can see, this looks like normal module code. Exposed Functions have access to the complete providedLibs file, as well as the entire module code (since they will actually be executed during the normal course of the game, not during ASM injection).

Exposed Functions have a very specific signature internally: `([Ljava/lang/Object;)Ljava/lang/Object;`. This means that if you want to pass arguments to the exposed function, all arguments must be put into an Object array before the `invokeJS` call. Your function will receive them in the first parameter, and will never receive more than one parameter. Note that it will always try to get an object array off of the stack. So if you don't want to pass parameters, you still need an empty Object array on the stack, which is why our example does `$.iconst_0().anewarray(OBJECT)` before the actual `invokeJS` call. Note that `.ldc(0)` would not have worked because all JS number are doubles, and `anewarray` expected an integer. Explicitly converting the value to an integer would also work (i.e. `$.ldc(0).d2i()`).

The particular function signature also means that the function invocation will put an object on the stack. If your function doesn't return anything, then `undefined` will be put on the stack (which, in terms of Java classes, is `org/mozilla/javascript/Undefined`). If you don't need the function return value, you should pop it off the stack. Note that the JVM does not care if you have extra values on the stack when you return, but it's good practice to keep unnecessary values off of it to avoid bugs. 

This specific example is about the simplest example one could possibly make with invokeJS, however hopefully it is clear to see that being able to access your entire module in combination with ASM injection is a very useful feature.

### Limitations

In your ASM injectors (the entry point and anything it imports), you can do as much plain JavaScript as you want. You can even import objects from normal module code. However, anything you do in the ASM entry point **cannot** classload any base Minecraft class. If a module file uses a Minecraft type (via `Java.type`), ASM entry points cannot import anything from that module.

Additionally, although these ASM files looks similar to regular modules, they have one glaring limitation: **they cannot be reloaded**. Because class loading happens at launch, and classes cannot be reloaded, any ASM modifications a module makes cannot be reloaded with `/ct load`. If changes are made in an ASM entry point, the game must be restartedin order for those changes to be reflected. Please note that this is a JVM limitation, so there is nothing we can do to bypass it. This only applies to the ASM entry files (the files that do the actual injecting). Exposed functions are reloading just like normal module code.

Also, the files that run at ASM injection time (the asmEntry point and any files it imports) have access to only a subset of the full providedLibs that ct.js provides. Here is the _complete_ list of all provided functions available at ASM injection time:
- `Java.type`
  - Again, note that you can only use this with certain classes during ASM injection time.
- `sync()`
- `Thread`
- `setTimeout`
- `print`
- The `console` polyfill