If something doesn't work, try these:
* Delete App manually from Simulator and install it again (mainly, but not only necessary after model changes)
* Simulator->Reset content and settings..
* Restart XCode
* Cmd+Shift+k: Clean Project
* File->Workspace Settings..->Go to the DerivedData Folder in Finder and delete all folders with xikolo-ios or used pods in their names
* Reboot your Mac
* Go to project folder in Terminal and enter `pod install`