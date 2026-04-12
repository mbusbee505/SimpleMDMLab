
# Custom Profiles

SimpleMDM has built out profiles for many common tasks and settings that can be rolled out quickly to devices, but sometimes you may want something that has not been provided already. This is where you can build a custom profile for your devices to fit your needs. Custom profiles allow us to control device settings at a far more granular level than pre-built profiles do. We are able to change every key related to the payload, not just the ones exposed in pre-built profiles.

Apple provides documentation for the different payloads available for developers in the [Configuration Profile Reference](https://developer.apple.com/business/documentation/Configuration-Profile-Reference.pdf). The reference can be used to find functionality we can manipulate that is not yet built into a prebuilt profile. 

# macOS Dock Settings

One payload that caught my eye was `com.apple.dock`. We can use this payload to change and enforce different dock settings such as its orientation and items on the dock. I used the following XML to set these changes to the macOS docks in the dynamic group:

- Orientation: Bottom
- Tilesize: 48
- Show Recents: False
- Autohide: False
- Static Only: True (Hides Mac default dock apps)
- Dock Items:
	- Google Chrome
	- Zoom
	- Documents Folder
	- Downloads Folder


```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>PayloadContent</key>
    <array>
        <dict>
            <key>PayloadType</key>
            <string>com.apple.ManagedClient.preferences</string>
            <key>PayloadVersion</key>
            <integer>1</integer>
            <key>PayloadIdentifier</key>
            <string>corp.busbee.dock.payload</string>
            <key>PayloadUUID</key>
            <string>11111111-2222-3333-4444-555555555555</string>
            <key>PayloadDisplayName</key>
            <string>BusbeeCorp Dock Layout</string>
            <key>PayloadContent</key>
            <dict>
                <key>com.apple.dock</key>
                <dict>
                    <key>Set-Once</key>
                    <array>
                        <dict>
                            <key>mcx_preference_settings</key>
                            <dict>
                                <key>orientation</key>
                                <string>bottom</string>
                                <key>tilesize</key>
                                <integer>48</integer>
                                <key>show-recents</key>
                                <false/>
                                <key>autohide</key>
                                <false/>
                                <key>static-only</key>
                                <true/>
                                <key>persistent-apps</key>
                                <array>
                                    <dict>
                                        <key>tile-data</key>
                                        <dict>
                                            <key>file-data</key>
                                            <dict>
                                                <key>_CFURLString</key>
                                                <string>file:///Applications/Google%20Chrome.app/</string>
                                                <key>_CFURLStringType</key>
                                                <integer>15</integer>
                                            </dict>
                                        </dict>
                                        <key>tile-type</key>
                                        <string>file-tile</string>
                                    </dict>
                                    <dict>
                                        <key>tile-data</key>
                                        <dict>
                                            <key>file-data</key>
                                            <dict>
                                                <key>_CFURLString</key>
                                                <string>file:///Applications/zoom.us.app/</string>
                                                <key>_CFURLStringType</key>
                                                <integer>15</integer>
                                            </dict>
                                        </dict>
                                        <key>tile-type</key>
                                        <string>file-tile</string>
                                    </dict>
                                </array>
                                <key>persistent-others</key>
                                <array>
                                    <dict>
                                        <key>tile-data</key>
                                        <dict>
                                            <key>file-data</key>
                                            <dict>
                                                <key>_CFURLString</key>
                                                <string>file://~/Documents/</string>
                                                <key>_CFURLStringType</key>
                                                <integer>15</integer>
                                            </dict>
                                            <key>file-type</key>
                                            <integer>2</integer>
                                        </dict>
                                        <key>tile-type</key>
                                        <string>directory-tile</string>
                                    </dict>
                                    <dict>
                                        <key>tile-data</key>
                                        <dict>
                                            <key>file-data</key>
                                            <dict>
                                                <key>_CFURLString</key>
                                                <string>file://~/Downloads/</string>
                                                <key>_CFURLStringType</key>
                                                <integer>15</integer>
                                            </dict>
                                            <key>file-type</key>
                                            <integer>2</integer>
                                        </dict>
                                        <key>tile-type</key>
                                        <string>directory-tile</string>
                                    </dict>
                                </array>
                            </dict>
                        </dict>
                    </array>
                </dict>
            </dict>
        </dict>
    </array>
    <key>PayloadDisplayName</key>
    <string>BusbeeCorp Dock Layout</string>
    <key>PayloadIdentifier</key>
    <string>corp.busbee.dock</string>
    <key>PayloadType</key>
    <string>Configuration</string>
    <key>PayloadUUID</key>
    <string>aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee</string>
    <key>PayloadVersion</key>
    <integer>1</integer>
    <key>PayloadScope</key>
    <string>User</string>
</dict>
</plist>
```

> NOTE: This config uses the `Set-Once` flag which allows the user the ability to change the dock settings after our profile takes effect. If we wanted to disallow changes from the user we could instead use `Forced` here.


# Creating The Custom Configuration Profile

To build a new custom profile we need to navigate to `Configs > Profiles > Create Profile > Custom Configuration Profile`. I will give it the name "Dock Configuration". We also need to uncheck the box for "Deploy as a device profile instead of a user profile" since dock settings are set at the user level.

Next we need to take the XML created in the last step and save it as a file called `Dock.mobileconfig`. We can then upload this file to the Custom Configuration Profile's Mobileconfig field.

Lastly, we can unselect the Scope options for all device types besides macOS then click `Save` to save the profile.

![](./attachments/06-custom-config-profile.png)

# Assign Profile to Dynamic Group

After the custom profile saves, you can assign it to the All macOS Devices group by clicking back into the Dock Configuration profile, then going to the Groups tab and clicking `Assign Group`.

![](./attachments/06-custom-config-profile-1.png)

Choose the `All macOS Devices` group from the dropdown and click `Assign`. We can confirm this was assigned by going to `Devices > Groups > All macOS Devices > Profiles` and see our Dock Configuration profile is listed.

![](./attachments/06-custom-config-profile-2.png)


