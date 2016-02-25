In your .pch, add following lines
```objc
#import <SocialLib/SocialLib+Weixin.h>
```

In your AppDelegate,
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Override point for customization after application launch.
    return [SocialLib connectSocialPlatformWithApplication:application didFinishLaunchingWithOptions:launchOptions];
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
    [SocialLib applicationDidBecomeActie:application];
}

- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation {
    return [SocialLib handleOpenURL:application
                            openURL:url
                  sourceApplication:sourceApplication
                         annotation:annotation];
}
```

1. In Xcode right-click your .plist file and choose "Open As Source Code".
2. Copy & Paste the XML snippet into the body of your file `(<key>CFBundleURLTypes</key>
	<array>...</array>)`.
3. Replace {WEIXIN API ID} with your Weixin App ID:

	```plist
	<dict>
		<key>CFBundleURLSchemes</key>
		<array>
			<string>{WEIXIN API ID}</string>
		</array>
	</dict>
	```
	
4. Add following lines into body of your file `(<dict>...</dict>)`
5. Replace:
   - {WEIXIN API ID} with your Weixin App ID.
   - {WEIXIN API NAME} with your Weixin App name.
   
	```plist
	<key>WeixinAppID</key>
	<string>ENTER{WEIXIN API ID}</string>
	<key>WeixinAppName</key>
	<string>{WEIXIN API NAME}</string>
	```