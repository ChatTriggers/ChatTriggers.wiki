Unfortunately, due to an issue completely out of our control, `/ct import` is broken for most users. The reason for this is that our website uses a certain certificate which the Java version that comes with the MC launcher (which is _very_ old) doesn't support. Fortunately the fix is simple, all you need to do is update your Java installation. In order to update, follow these steps:

1. Download the newest Java 8 version. You can download the appropriate version for your platform from OpenJDK via [Adoptium](https://adoptium.net/temurin/releases/?version=8). Here are the direct links for [Windows](https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u372-b07/OpenJDK8U-jre_x64_windows_hotspot_8u372b07.msi) and [MacOS](https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u372-b07/OpenJDK8U-jre_x64_mac_hotspot_8u372b07.pkg). Be sure to download the installer and not the zip file. This will be `.msi` on Windows and `.pkg` on MacOS.
2. Install the downloaded version. Be sure to pay attention to the installation directory when installing it, as you'll need it for the next step. 
    1. During the install, if you click on the "JRE with HotSpot" option, it will show you the install location on the bottom of the window:
![image](https://i.imgur.com/bw0lHgG.png)<br />Note that this is the _directory_ it installs to. You will need the path to the executable, which can typically be found by appending `bin\javaw.exe` (or `bin/java` on MacOS) to the path. 
3. Open your Minecraft launcher and navigate to the settings of the profile you use for CT. Then click "More Options", and in the "Java Executable" field, put the path to the Java version you just installed. Be sure to select `javaw.exe` and not `java.exe`.
![image](https://github.com/ChatTriggers/ChatTriggers/assets/10331479/25f7589d-9a2c-498c-a6e7-f2a9ec4fba53)



With those steps done, `/ct import` should be fixed. If these steps did not work, please ask for help in our Discord. 