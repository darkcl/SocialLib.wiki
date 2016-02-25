In your .pch, add following lines
```objc
#import <SocialLib/SocialLib+Twitter.h>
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
3. Replace {URL Scheme} to what you want:

	```plist
	<dict>
		<key>CFBundleURLSchemes</key>
		<array>
			<string>{URL Scheme}</string>
		</array>
	</dict>
	```
4. Add following lines into body of your file `(<dict>...</dict>)`
5. Replace:
   - {URL Scheme} with the same URL Scheme as above.
   - {Twitter Consumer Key} with your Twitter App Cosumer key - [Register Here](https://apps.twitter.com).
   - {Twitter Consumer Secret} with your Twitter App Cosumer Secret - [Register Here](https://apps.twitter.com).
   
	```plist
	<key>TwitterCallbackURL</key>
	<string>{URL Scheme}</string>
	<key>TwitterConsumerKey</key>
	<string>{Twitter Consumer Key}</string>
	<key>TwitterConsumerSecret</key>
	<string>{Twitter Consumer Secret}</string>
	```
*For Twitter application, you must have a valid callback url, otherwise the sharing will not work.*
