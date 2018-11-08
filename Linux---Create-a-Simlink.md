## Create executable + Simlink
```
chmod +x my_file
sudo ln -s /source/my_file /usr/bin/simLinkName
```

## Create simlink to a folder
Note : The target directory must NOT exist !

You want to have the content of ~/website into /Code/html, then create ~/Code only (without creating /html).
And them create the sim link

`sudo ln -s ~/website /Code/html`