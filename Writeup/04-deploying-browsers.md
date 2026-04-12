
# Deploying Browsers

SimpleMDM makes it easy to deploy apps to devices with its Shared Apps catalog. This configuration uses the Shared Apps provided to ensure all users with a Mac have the organization's preferred browser, Google Chrome, installed by default without having to take action. It also allows two other approved browsers to be available for download. This helps the organization restrict browser use to only those that have been vetted by the IT/Security teams. 
# Adding Browsers to App Catalog

Up next we want to automatically deploy Google Chrome to devices in our macOS dynamic group as well as provide FireFox and Brave to the user as optional downloads in SimpleMDM's App Catalog. 

To do this we first need to put the add the browsers to the App catalog by going to Apps & Media > Catalog > Add App > Shared App

![](./attachments/04-deploying-browsers.png)

This will open a list of preconfigured apps we can add to the catalog. Scroll or search through this list to find Brave, FireFox, and Google Chrome and click `Add` next to each option. Note that at the moment there are two options available for Brave depending on CPU architecture so select both.

Now if you go back to Apps & Media > Catalog you will see the chosen browsers added to the list.

![](./attachments/04-deploying-browsers-1.png)

# Assign Google Chrome as Managed

Similar to the way we assigned the hardening profiles to the dynamic group we can assign Google Chrome to auto deploy to devices in the group by going to Devices > Groups > All macOS Devices > Apps tab and looking for Google Chrome in the `Assign Apps by Name` dropdown.

![](./attachments/04-deploying-browsers-2.png)

You will see that Google Chrome is now in the list of Apps assigned but not applied to the group. Note that we have `Managed` selected as the Install Type. This means that every device in this group will have Google Chrome installed on its next checkin. 

![](./attachments/04-deploying-browsers-3.png)

Once everything looks good click `Review > Save Changes` to apply the app assignment.

# Assign Brave and FireFox to Self Serve

Next up we want to make two other browsers, Brave and FireFox, available to our macOS users for download via the SimpleMDM Self Service app. Similar to the Google Chrome step, we can do this by going to Devices > Groups > All macOS Devices > Apps tab and selecting the checkboxes for our other browsers.

Once they are selected they will show in the Group Apps page as assigned but unapplied. To make these available via Self Service we need to select the `Self Serve` option under Install Type.

![](./attachments/04-deploying-browsers-4.png)

Once that is done click `Review > Save Changes` to apply the assignment. Now our users will see these two browsers as available options in the Self Service catalog.


