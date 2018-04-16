### Application installation
- Install the app folder in /opt
- Manually download an app with `wget` Example below is Sublime 3
 - `$ wget http://c758482.r82.cf2.rackcdn.com/sublime-text_build-3047_i386.deb`
- Create a shortcut for desktop:
 - `$ sudo subl /usr/share/applications/sublime.desktop`
 - Put the [[following content]] in it
- Mark a file a executable: `chmod a+x chromedriver`

### How to create a symlink for a new app?
- Pre-requisite: Sublime is in /opt/SublimeText
 - Or move it with `$ sudo mv SublimeText2 /opt/`
- The executable is "sublime_text"
- Execute the following command to create the simlink: 
 - `$ sudo ls -n /opt/SublimeText2/sublime_text /usr/bin/subl`
- Then now you can call "subl" from anywhere
- To remove a symlink: `$ rm subl`