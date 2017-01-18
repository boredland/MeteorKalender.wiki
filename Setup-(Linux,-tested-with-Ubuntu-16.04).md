1. Install Meteor
`curl https://install.meteor.com/ | sh`
2. Create a new project from VCS in WebStorm, use the URL of this Repository
3. Open the WebStorm terminal (Alt+F12 || View -> Tool Windows -> Terminal)
4. a) Paste and enter this into the terminal:
`meteor npm install`
4. b) Paste and enter this into the terminal:
`git submodule update --init --recursive`
5. Choose, if not already chosen, the "Meteor Linux" run configuration in the upper right and press the play-button. If it doesn't exist, create a new one.
Executable: `/usr/local/bin/meteor`
Arguments: `--settings settings/settings.json` 
6. A browser window of your default browser opens. Wait.
7. Wait some more.
8. Just a little more.
9. The application will be running in your browser window.