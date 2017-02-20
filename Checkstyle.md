The Checkstyle plugin adds a static source code analyzer to the Eclipse IDE.  The program is called "Checkstyle" for the standalone, or alternatively, "Eclipse-CS" for the Eclipse-based plugin.  It is an open source development tools to check for coding standards in Java source code.  Once installed, the plugin will check the code as you save each modification to the code.

You can read more about the Checkstyle program at: http://checkstyle.sourceforge.net/
or read about the Eclipse-CS Plugin at: http://eclipse-cs.sourceforge.net/

### Contents
1. [Requirements](https://github.com/rsanchez-wsu/jfiles/wiki/Checkstyle/#requirements)
2. [Installation](https://github.com/rsanchez-wsu/jfiles/wiki/Checkstyle/#installation)
3. [Usage](https://github.com/rsanchez-wsu/jfiles/wiki/Checkstyle/#usage)
4. [Troubleshooting](https://github.com/rsanchez-wsu/jfiles/wiki/Checkstyle/#troubleshooting)

***
## **[Requirements](#requirements)**
* **Eclipse**: Eclipse IDE will be our recommended development environment for this project.  Download Eclipse at this link: https://www.eclipse.org/downloads/

* **JDK**:  A Java Development Kit of 1.5.0 or later is required.  You most likely have this installed from a previous class.  Otherwise, head here to download and install the latest version: http://www.oracle.com/technetwork/java/javase/downloads/index.html.

***
## **[Installation](#installation)**
**1)**  Open Eclipse.  Click on the `Help` menu, then the `Eclipse Marketplace` menu item. 

![See image.](https://cloud.githubusercontent.com/assets/22056291/22902655/c39c5fee-f203-11e6-84ad-982fa5ec8827.png)

**2)** Search for `Checkstyle` in the search box for the `Eclipse Marketplace`.  Make sure you choose the Eclipse-CS version from Lars Ködderitzsch.  Click `Install` and follow the prompts.  If you run into installation issues, follow the [troubleshooting section](https://github.com/rsanchez-wsu/jfiles/wiki/Checkstyle/#troubleshooting).


***
## **[Usage](#usage)**
In Eclipse, open a project.  In the `Package Explorer` on the left-hand menu (tree view), right-click on your project and find the `Checkstyle` menu option.  Select the `Check Code with Checkstyle` option.  The problem markers are displayed in the source window, similar to Eclipse problem markers.  Alternatively, save your code.  Every save will call Checkstyle to check your code.

If you do not see the `Package Explorer` view, simply click on the `Window` menu at the top of Eclipse, choose `Show View`, and select `Package Explorer`.

![View image.](https://cloud.githubusercontent.com/assets/22056291/22907698/73448eee-f218-11e6-8259-9e2064a7f077.png)


***
## **[Troubleshooting](#troubleshooting)**
### Installation Troubleshooting

![See image.](https://cloud.githubusercontent.com/assets/22056291/22903706/90569fe2-f207-11e6-9207-a9cb558d4534.png)

**[2a)](#2a)** The fastest solution would be to download the plugin as a ZIP file, then allow Eclipse to install the plugin from the ZIP file.  Download the ZIP file from here (grab the latest one):
https://sourceforge.net/projects/eclipse-cs/files/Eclipse%20Checkstyle%20Plug-in/

In Eclipse, head to the `Help` menu, then select `Install New Software`.  In the new window, click the `Add` button.  You will be browsing your local disk for the ZIP file you just downloaded, so click the `Archive` button and point the installation wizard to the ZIP file.

![See image.](https://cloud.githubusercontent.com/assets/22056291/22903952/85bffa5a-f208-11e6-93d9-1f9e7999596d.png)

Follow the installation prompts, and this time Eclipse should find all of the required items for a Checkstyle plugin installation since it is not hindered by the URL it was unable to resolve through the Eclipse Marketplace.

![See image.](https://cloud.githubusercontent.com/assets/22056291/22904057/f470f6ca-f208-11e6-9895-515206128613.png)

**2b)** If you attempt to force your way through the installation, Eclipse may offer a you a suggested automatic solution.  You may attempt it, but it may not help.

**2c)** Alternatively, you can manually add the repository to Eclipse.  However, if the Marketplace link did not work, the repository will most likely be the same URL used by the Eclipse Marketplace.  

**2d)** Installation issues are usually related to missing or old SSL certificates or a downed URL.  To update your JDK SSL, download and install the latest JDK from this link:  http://www.oracle.com/technetwork/java/javase/downloads

**2e)** If you are still having issues, the latest JDK you downloaded does not contain the proper SSL certificates. You may download and install them separately from this link:  http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html.  If none of the solutions for SSL updates, JDK updates, or manual repository entry has worked, then the server is having issues.  You will have to complete this installation by manually downloading and installing from the ZIP file ([step 2a](https://github.com/rsanchez-wsu/jfiles/wiki/Checkstyle/#2a)).