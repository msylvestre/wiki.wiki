You need to put the environment variable in the file .bashrc

**1. Open the file**

    $ sudo nano ~/.bashrc

**2. Add the env variable you need** 

```
#Adding ENV variables
export APP_KEY=9f0fa703f25f049c1fa9xxxx98294e
export APP_SECRET=a2015ed7f6e05ba0016f90xxxx625f1c2dd693
export LOGBOOK_ENV=heroku
```

**3. Save the file**

**4. Reload the file or open a new terminal**

    $ source ~/.bashrc

*Reference*
https://doc.ubuntu-fr.org/variables_d_environnement 