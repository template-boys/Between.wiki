* **Build Failing for React Native iOS, “Yogakit Module Not Found” Error**

Check Podfile iOS version vs XCode iOS version


* **Build Failing for React Native iOS, “Multiple commands produce” Error**

1. Click Your Xcode project Name on project files
1. Navigate to Build Phases tab
1. Scroll down to Copy Bundle Resources drop down to expand
1. Scroll down to Copy Pod Resources and compare the duplicates with the ones on Copy Bundle Resources
1. Delete the duplicates on Copy Bundle Resources not on Copy Pod Resources
