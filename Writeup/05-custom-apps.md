
# PDQ Connect Agent Custom App

Next we are going to install a custom app for our macOS Devices. PDQ Connect Agent is a signed .pkg file that requires a registration token to verify the install. We do not have an active token for this app so we are going to leave a placeholder token for proof of concept.

The macOS install file for the PDQ Connect Agent can be downloaded from [this link](https://pdqcom.box.com/s/xr5e41ul9bc7kfmvk3wg1peai72rlsyl). Once installed go to `Apps & Media > Catalog > Add App > Custom App` and upload the install file to the Upload Custom App page.

![](./attachments/05-custom-apps.png)

After the upload completes click the `Done` button to go back to the App Catalog page. Now we need to add the registration token. The preferred way Apple intends to inject settings into managed apps is to use Managed Configuration rather than exporting it with a script.

Click into the newly created PDQConnectAgent custom app and navigate to the Managed Configuration tab. Here we need to enter the placeholder token for the installer. On the Managed Configuration tab click the green + button to add a new Key/Value pair. Once this is added, click `Save` to add the key.

![](./attachments/05-custom-apps-1.png)

Normally once an app is added we would want to assign it to a device group to give those devices access. However, since we do not have a functioning registration token for PDQ Connect Agent we will not assign it to our All macOS Devices dynamic group.

We are hardcoding the registration token here which is fine for our proof of concept, but in a production environment you would want to use a more secure secret manager to provide the token.
# Zoom Custom App



