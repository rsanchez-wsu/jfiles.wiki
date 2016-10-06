Team 3's wiki.

Zach Wells  
zw3lls17 (Github)  
zw3lls (slack)  

Randy Musser 
randymusser (Github/slack)

Alex Despain  
masters1222 (GitHub / slack)

Nick Weaver  
nickwvr     (GitHub)

Erik Matthews  
matthews92 (GitHub)  
erik (slack)


File Browser Brain Shower  
==================================  
client - create / move / modify / pull  / push files from server  
server - modify / delete options?  
api - generated XML from server side and parsing XML from client side. What will this look like?  
gui - searching, file path displayed (c:\blah\blah or /home/blah/blah etc.), navigation menu  
Caching - remembering past visited destinations, folder names / XML data, etc.  
Authentification - Log in vs. checking ip
User levels / (admin,user,guest)  
File permissions  
  Deleting: 2 part delete, drag into "trash can" stays cached until manually deleted again/session closed.  
Encryption - later on  
Compression of files.  
  
  
Expanding On
#Gui  
  - Create/Open/Delete Files
  - Renaming files/Changing file extensions
  - Make Directories
  - Search for files
  - Copy/Paste/Cut
  - Forward/Back Button 
  - Multiple tabs of File explorers
  - Navigation
  - Icons: types of file
  - Views of file system
  - Undo/Redo

#Authentication  
It is a Group File System: meaning users will be able to see the same files that others can.  
  - Log in with Username and Password vs. Remembering by IP
  - If by Username: Security for wrong passwords. (Captcha/Timer)
  - Check if the user has logged in from a different IP than last session.
  - Permissions (R/W/X)
  - Session Expiring
  - Admins vs. Users (Allowing permissions)

#Caching  
  - Storing previous location in file system
  - Deleted files
  - Undo feature
  - Files locally cached to avoid calling server every time. (All the files vs. what has been viewed) NOT the contents.
  - What user has been on which files  
  - Last user to edit a file 
  - Last time the user was on
  - How long the user has been on 
  
  - XML  
  - Database

#Basic Java Gui
Will commit to github soon

//Erik Matthews
//Starter Gui workup
//September 29, 2016

package basicGui; //Change appropriately

import java.awt.GridLayout;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.JButton;
import javax.swing.JFrame;

public class Gui {

	public static void main(String[] args) {
		JFrame f = new JFrame();
		f.setSize(450, 350);
		f.setLayout(new GridLayout(2,5));
		
		for(int i = 0; i < 10; i++){
			JButton thebutton = new JButton();
			thebutton.setText("Button: " + i);
			thebutton.addActionListener(new ActionListener(){
				public void actionPerformed(ActionEvent e){
					System.out.println("You clicked a button");
				}
			});
			thebutton.setSize(10,10);
			f.add(thebutton);
		}
		f.setVisible(true);
	}
}

#Guidelines

1. Issues should have enough content for somebody outside the team to understand what will be accomplished or delivered when the issue is complete. This can be fixed by adding specifics.
2. Teams should collaborate more to others so that work doesn't get done twice and so that they can preemptively build their code around other team's designs and vice versa.
3. Milestones or issues should include where the code can be found that is associated with it, where applicable.
4. Point out dependencies inside of the issues that would prevent the issue from being finished. This is usually not a problem, but was missed once or twice.
5. If an issue is to agree upon a format or research how implementation will work, it should be reflected in the wiki when its finished.