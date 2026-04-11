
# Device Hardening Profiles

Next we will develop profiles for our macOS devices that will automatically take effect when they join the dynamic group we created:

- Enable FileVault
- Enable Firewall
- Enforce minor updates within 10 days
- Enforce 15 minute screen lock

Navigate to the Profiles page by clicking Configs > Profiles on the left navigation bar. To create a new profile click the `Create Profile` button in the top right corner.

![](./attachments/03-hardening-profiles.png)

The Create Profile page gives you different prebuilt options broken down by OS Family. 

![](./attachments/03-device-hardening-profiles.png)

# Enable FileVault

FileVault is built-in tool on macOS that can encrypt the entire hard drive of the device that can only be unlocked by a specific key. With our FileVault profile we will enforce all macOS devices in our dynamic group to enable it by default. We will also instruct SimpleMDM to hold onto the recovery key by enabling a feature called Escrow. This is important because it allows admins to hold on to a copy of the key, creating a failsafe in the event the key is unrecoverable by the user. 

In the Create Profile screen, select the option named `FileVault`.  Use the following configuration in the menu and leave default options otherwise:

- Name: Require File Vault
- For macOS devices, deploy as a device profile instead of a user profile: Checked
- Bypasses allowed at login: Force encryption at login
- Escrow the recovery key: Checked
- Force FileVault to be enabled in Setup Assistant: Checked

![](./attachments/03-device-hardening-profiles-1.png)

Once everything is in place click the `Save` button at the bottom of the config page. Applying this profile to the macOS dynamic group will have the following effects:

- Force the device to begin using FileVault if not already
- Force the encryption at next login, disallowing the user to bypass the encryption process
- Require FileVault to be enabled during setup for any new devices going through Setup Assistant
- Shares the recovery key with SimpleMDM which makes it available for admins. 

This is a common setup for organizations that are looking to meet regulatory compliance by establishing encryption of data at rest and establishes a documented path to recovery for encrypted machines.

# Enable Firewall

Unlike Windows, macOS comes with its built-in firewall disabled. To improve the security of the device it would be prudent to enable this as a profile for our macOS devices. 

Just like the last profile we can create a new one by going back to the Config > Profiles page and clicking `Create Profile` to bring us to the Create Profile Wizard. This time look for the option called `Firewall`. Next use the following config settings to create the firewall profile:

- Name: Enable Firewall
- Enable Firewall: Yes
- Enable Stealth Mode: Yes

With these settings in place click `Save` to build the profile.

![](./attachments/03-device-hardening-profiles-2.png)

This will force the Firewall to be enabled and will additionally use Stealth Mode to disable ping requests to the device for added security. Admins also have the ability to finetune this firewall by adding additional rules to block or allow connections to specific applications.

# Force Minor Updates

Forcing devices in the fleet to install new updates is a good way to stay ahead of emergent threats that get patched by Apple. By allowing a deferral period of 10 days we allow time for Apple to discover and fix bugs in the updates without forcing all users to experience them at the same time, while still getting everything updated in a reasonable amount of time.

To build the profile go to Configs > Profiles > Create Profile > Managed Software Updates and enter the following settings then click `Save` at the bottom of the page.

- Name: Force Minor Updates (10 Day Deferral)
- Version: Latest Minor Version
- Enforce By: Relative Date
- Days After Public Release: 10

![](./attachments/03-device-hardening-profiles-3.png)

This configuration will require devices in the macOS Dynamic Group to install every minor system update within 10 days of the update's release. 

# 15 Minute Screen Lock

Users can sometimes build the bad habit of leaving their devices unlocked when they walk away from their desks. This can represent a security risk, as anyone with access to the room can walk up and begin using the device. We can prevent this at scale by creating a profile that locks the device after 15 minutes of inactivity.

To build this profile go to Configs > Profiles > Create Profile > Passcode Policy and enter the following configuration:

- Name: 15 Minute Screen Lock
- Maximum auto-lock time: 15 minutes
- Maximum grace period before lock: None

![](./attachments/03-device-hardening-profiles-4.png)

Since this profile works for multiple OS Family types you can also uncheck the Scope options at the bottom of the page for iOS and iPadOS so this profile strictly runs for macOS.

![](./attachments/03-device-hardening-profiles-5.png)

Saving this profile will force devices in the group to auto-lock after 15 minutes of idle time and require a password immediately (no grace period).

# Assign Profiles to macOS Dyanmic Group

Now that our profiles are built, go back to our dynamic group by going to Devices > Groups > All macOS Devices >Profiles tab. There will be a dropdown box called `Assign Profiles by Name`. Click into this box and select all of our hardening profiles.

![](./attachments/03-device-hardening-profiles-6.png)

Once all of the profiles are checked, click the `Review` button in the top right corner which will pop out a Review & Save blade on the right side of the screen. Click `Save Changes` to assign the profiles to the dynamic group.

![](./attachments/03-device-hardening-profiles-7.png)

With these in place we now have the profiles ready to apply whenever a new macOS device gets put into our macOS Dynamic Group.

