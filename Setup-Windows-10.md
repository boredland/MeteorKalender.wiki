1. Install Meteor from https://install.meteor.com/windows
2. Clone the git repository in WebStorm using the git repo URL
3. Open your cmd and type `meteor npm install`
4. Open your cmd and type `git submodule update --init --recursive`
5. Create a new run configuration for Meteor. Make sure the `meteor.bat` is selected as run executable.
Arguments: `--settings settings/settings.json` 
6. Run the configuration
8. Wait for meteor to download all the dependencies.
9. After some time, the meteor app should open in your default browser.

Current issues:

momentjs version 2.15.2 won't work on windows due to a bug.

See: https://github.com/meteor/meteor/issues/7960