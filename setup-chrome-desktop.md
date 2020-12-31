Setting up the [official extension](https://chrome.google.com/webstore/detail/nextcloud-passwords/mhajlicjhgoofheldnmollgbgjheenbi) with Chrome for Desktop PCs and Laptops can be done with PassLink.

**Note:** Since Chrome does not (yet) support custom protocol handlers, only the PassLink QR code can be used. 
This means that a second device to display the QR code is needed. 
(Or a webcam that can be moved to view the screen)
If you do not have a second device or webcam, please use the [manual setup](./setup-manual).


## Step 1: Install the Extension
![Find the extension](./_files/setup/chrome-desktop-step-01-01.png)
1. Open the Passwords app in your Nextcloud
2. Click on "More"
3. Click on "Apps and Extensions"
4. Click on the "Official Chrome Client" entry.
   A new tab with the extension listing on the Google Webstore will open.
   
![Install the extension](./_files/setup/chrome-desktop-step-01-02.png)
1. Click on "Add to Chrome" to install the extension
2. Confirm the installation by clicking on "Add Extension" in the dialog

## Step 2: Link the extension to your Nextcloud account
![Initialize PassLink Connect](./_files/setup/chrome-desktop-step-02-01.png)
These steps need to be done on the second device.

1. Open the Passwords app in your Nextcloud
2. Click on "More"
3. Click on "Apps and Extensions"
4. Click on "Connect with PassLink" in the Chrome Extension entry
   
![Start PassLink in the extension](./_files/setup/chrome-desktop-step-02-02.png)
These steps need to be done on the first device.

1. Click on the extension icon in the Chrome toolbar
2. Click on the "Scan PassLink Code" option in the extension popup

![Start PassLink in the extension](./_files/setup/chrome-desktop-step-02-03.png)
A new browser window will be opened by the extension. It allows to scan a QR code with the webcam.

1. Allow the page to access the webcam
2. Scan the QR code on the second device

![Compare the codes](./_files/setup/chrome-desktop-step-02-04.png)
A new browser window will be opened by the extension. It shows a set of security codes.
The PassLink dialog on the second device will also show a set of codes

1. Check if the codes in the codes in the extension window and the PassLink dialog in the passwords app on the second device match.
2. If all codes match, click on "Looks good" in the PassLink dialog on the second device to confirm the connection

![Close the dialog](./_files/setup/chrome-desktop-step-02-05.png)
You're nearly done.

1. Click on "I'm done" in the PassLink dialog on the second device to close the dialog
2. Click on "Close the window" in the extension window on the first device to close the window


## Step 3: Check the extension
![Check the extension](./_files/setup/chrome-desktop-step-03-01.png)
It can take a little time (less than a minute) before the extension is fully synchronized with the passwords app.

1. Click on the extension icon in the browser toolbar
2. Click on the "Browse" tab in the extension popup
3. Click on the name of the account to browse folders and files fetched from the server.
   If you think you're missing something, click the "🔃"-icon to reload the server
