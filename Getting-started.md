# Getting started

This guide will help you incorporate AdZodiac into your iOS app. The steps are as below:

1. [Installation](#installation)
2. [Initialize AdZodiac SDK](#initialize-adzodiac-sdk)
3. [Get your ad unit identifier](#get-your-ad-unit-identifier)
4. [Congratulations](#congratulations)

You can download [AdZodiac sample app](https://github.com/IDroi/AdZodiacSDK-iOS).

## Installation[](#installation)

You need to download AdZodiac SDK framework and add it to your project.

However, we recommend the easier way to install frameworks with [CocoaPods](http://cocoapods.org) as follows:

1. Add dependencies to your `Podfile` (create if you don't have one)

Podfile:

```ruby
project 'YOUR_PROJECT_NAME.xcodeproj/'

target 'YOUR_PROJECT_NAME' do
    # ...
    pod 'AdZodiacSDK', :git => 'git@github.com:IDroi/AdZodiacSDK-iOS.git'
end
```

2. Modify your `Info.plist`

If you are using Xcode, open project settings by clicking on your project in the project navigator, and click `Info` tag. Modify the fields in `Custom iOS Target Properties`.

- Add `App Transport Security Settings/Allow Arbitary Loads` and set the value to `YES`.

Since AdZodiac SDK uses [DroiCoreSDK](https://github.com/DroiBaaS/DroiBaaS-Core-iOS), `DROI_APP_ID` must be provided.

- Add `DROI_APP_ID` and set the value to your Droi app ID if you are also using DroiCoreSDK. If you aren't, set it to `hlqvmbzhC6LuapuYJPwEVziIUxMql1MAlQDblHgI`.

## Initialize AdZodiac SDK[](#initialize-adzodiac-sdk)

In `AppDelegate.m`, add the code in the method `application:didFinishLaunchingWithOptions:`.

AppDelegate.m:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // ...
    [[AdZodiac sharedInstance] start];
}
```

## Get your ad unit identifier[](#get-your-ad-unit-identifier)

1. Login to [AdZodiac website](https://adzodiac.droi.com) (register if you don't have an account)
2. Create your app with your bundle ID. Create ad unit under this app to get the unique ad unit ID. Remember this ad unit ID for later use.

If you are using Xcode, you can find your bundle identifier in the project settings.

## Congratulations![](#congratulations)

You have incoporated AdZodiac SDK into your app. Now you can move on earning your revenue by displaying ads with our provided APIs.

* [Banner ad](./Banner%20Ad)  
* [Interstitial ad](./Interstitial%20Ad)
* [Native ad (single)](./Native%20ad%20%28single%29)
* [Native ad (table view)](./Native%20ad%20%28table%20view%29)