Requirements:
* JDK > 1.7
* newest version of Android Studio
* Availability of ANDROID_HOME (LINUX!)
* -- export ANDROID_HOME=~/Android/Sdk
* -- echo "export ANDROID_HOME=~/Android/Sdk" >> ~/.bashrc 
* Android tools folder in local PATH
* -- export PATH=${PATH}:${ANDROID_HOME}/tools
* -- echo "export PATH=${PATH}:${ANDROID_HOME}/tools" >> ~/.bashrc
* Install latest version of SDK tools, platform-tools and build-tools through Android SDK manager


if all requirements are met, simply execute the following commands in the project dir:
* meteor add-platform android 
* meteor run android

dont forget to start your android virtual device before executing "meteor run android".

usefull links:
https://cordova.apache.org/docs/en/latest/guide/overview/
