Unfortunately, due to an issue completely out of our control, `/ct import` is broken for most users. The reason for this is that our website uses a certain certificate which the Java version that comes with the MC launcher (which is _very_ old) doesn't support. Fortunately the fix is simple, all you need to do is update your Java installation. In order to update, follow these steps:

1. Download the newest Java 8 version. You can download the appropriate version for your platform from [Oracle](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html). If you don't know what a JDK is, then you'll want the "Java SE Runtime Environment".
1. Install the downloaded version. Be sure to pay attention to the installation directory when installing it, as you'll need it for the next step.
1. Open your Minecraft launcher and navigate to the settings of the profile you use for CT. Then click "More Options", and in the "Java Executable" field, put the path to the Java version you just installed.

With those steps done, `/ct import` should be fixed. If these steps did not work, please ask for help in our Discord. 