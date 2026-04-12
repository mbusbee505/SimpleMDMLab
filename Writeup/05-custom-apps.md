
# Custom Apps

You may need to install or make available an app that is not in the Apple Store or SimpleMDM's Shared App catalog. You may also need to tweak your app with specific settings. When this happens you may need to use the Custom App type. To showcase the power of Custom Apps we will installl the PDQ Connect Agent to show how we can provide the app with a registration token and the Zoom app to show how we can change settings of the installer with plist keys.
# PDQ Connect Agent Custom App

Next we are going to install a custom app for our macOS Devices. PDQ Connect Agent is a signed .pkg file that requires a registration token to verify the install. We do not have an active token for this app so we are going to leave a placeholder token for proof of concept.

The macOS install file for the PDQ Connect Agent can be downloaded from [this link](https://pdqcom.box.com/s/xr5e41ul9bc7kfmvk3wg1peai72rlsyl). Once downloaded go to `Apps & Media > Catalog > Add App > Custom App` and upload the install file to the Upload Custom App page.

![](./attachments/05-custom-apps.png)

After the upload completes click the `Done` button to go back to the App Catalog page. Now we need to add the registration token. The preferred way Apple intends to inject settings into managed apps is to use Managed Configuration rather than exporting it with a script.

Click into the newly created PDQConnectAgent custom app and navigate to the Managed Configuration tab. Here we need to enter the placeholder token for the installer. On the Managed Configuration tab click the green + button to add a new Key/Value pair. Once this is added, click `Save` to add the key.

![](./attachments/05-custom-apps-1.png)

Normally once an app is added we would want to assign it to a device group to give those devices access. However, since we do not have a functioning registration token for PDQ Connect Agent we will not assign it to our All macOS Devices dynamic group.

We are hardcoding the registration token here which is fine for our proof of concept, but in a production environment you would want to use a more secure secret manager to provide the token.
# Zoom Custom App

Some apps allow you to customize the installation with specific settings to enhance or restrict users of the app. These apps are typically modified using keys in a file called a plist. Zoom documents a list of its [plist keys here](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0064957) that can be used in conjunction with Managed Configuration to achieve custom settings with the install.

With our custom Zoom install we want to achieve the following behavior for our users:
- Prevent users from logging in with Facebook
- Block users from using video reactions
- Force SSO sign-in
- Disable screenshots

I found the following keys in Zoom's plist key list and added their values below.

| Behavior                | Zoom Key                   | Value Type | Value |
| ----------------------- | -------------------------- | ---------- | ----- |
| Block Facebook Sign-in  | `noFacebook`               | Boolean    | true  |
| Disable video reactions | `DisableMeetingReactions`  | Boolean    | true  |
| Force SSO Sign-in       | `EnforceSignInToJoin`      | Boolean    | true  |
| Force SSO Sign-in       | `EnforceAppSignInToSSO`    | Boolean    | true  |
| Disable Screenshots     | `DisableDesktopScreenshot` | Boolean    | true  |

First to build the Zoom custom app we will need to download the [install file from here](https://zoom.us/download?os=mac) so we can upload it to the [Custom App page](https://a.simplemdm.com/admin/apps/new_binary). 

> NOTE: I am just installing the Apple Silicon version of Zoom but you may need to also repeat these steps for the Intel version if your environment demands it.

Once the app is downloaded from Zoom and uploaded to SimpleMDM we can go to the Managed Configuration tab in the Zoom app settings in the App Catalog and add the keys in the above table. Click `Save` once complete.

![](./attachments/05-custom-apps-2.png)

These settings in place will ensure that users cannot use Facebook to log in. They will also be required to use an account to join meetings, but the account must be an SSO sign-in. This will help improve security by preventing access from users that do not have an organization login.  Users will also be restricted from using meeting reactions or taking screenshots. This will cut down on distractions and unwanted data leaks during meetings.

One important thing to keep in mind about customizing apps with plist values is that the key names are decided by the provider of the app and can change at any time. Admins will need to stay vigilant of changes in naming schemes in the plist keys and update accordingly or risk the app functionality or security measures breaking. 



