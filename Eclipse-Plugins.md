The instructor uses the Eclipse IDE and so is best able to render assistance to students also using Eclipse. However, students are welcome to use any development environment which suits their needs. Popular alternatives include NetBeans and IntelliJ IDEA.  
  
##Eclipse Plugins:##
* IvyDE  
* Check Style  
* Eclipse DTP  
* FindBugs  

##IvyDE (and Ant) Plugin for Eclipse Neon.2##
These steps are similar for other versions of Eclipse.

1. Click on the `Help` menu in Eclipse, then choose `Install New Software`.

2. Click on the `Add` button next to the "Work with:" dropdown.  We'll add a new repository.

3. In the new pop-up window, give the `Name:` as 'Apache Ivy update site'.  Give the `Location:` as `http://www.apache.org/dist/ant/ivyde/updatesite`.  

4. After a minute, available plugins from the new repository should populate the main software installation window in Eclipse.  You must be connected to the internet.  If nothing loads, choose the new repository you just added from the `Work with:` drop-down menu.  If you still have a blank window, you may have the latest versions of the plugins installed; uncheck the `Hide items that are already installed` checkbox to verify.

5. Choose all available plugins and install the plugins.  Accept the Apache Software License.

6. After installation is finished, restart your Eclipse instance.  The IvyDE plugins should automatically start.  
