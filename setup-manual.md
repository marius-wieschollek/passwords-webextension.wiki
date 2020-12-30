Setting up the [official extension](https://addons.mozilla.org/de/firefox/addon/nextcloud-passwords?src=external-guide) with Firefox for Desktop PCs and Laptops can be done easily with the PassLink.

## Step 1: Install the Extension
![Install the extension](./_files/setup/manual-step-01-01.png)
1. Open the Passwords app in your Nextcloud
2. Click on "More"
3. Click on "Apps and Extensions"
4. Choose the extension for your browser and click on the entry.
    A new page with the extension listing will open.
    Install it. Details can be found in the related setup guide.
   
## Step 2: Create a new app password
![Create a token](./_files/setup/manual-step-02-01.png)
1. Open the settings of your Nextcloud account
2. Click on "Security" to open the security section
3. Enter a name for the extension into the "App name" input field
4. Click on "Create new app password" to create a new token.

![Copy the token](./_files/setup/manual-step-02-02.png)
1. Copy the token to your cliboard by clicking the "📋"-icon
2. Close the form by clicking on "Done"

## Step 3: Set up a new account in the extension
![Open the settings](./_files/setup/manual-step-03-01.png)
1. Click the extension icon in the browser toolbar.
2. Click the last option in the first run wizard.
    If the first run wizard is not available, open the tools tab and click on "Open Extension Settings"

![Open the account form](./_files/setup/manual-step-03-02.png)
The extension settings are opened with the accounts tab selected by default.

1. Click on the "There are no accounts yet" text.
    If you already have accounts, click on the user icon on the right to add one

![Fill in the account data](./_files/setup/manual-step-03-03.png)
1. Enter a name for the new account in the name field
2. Enter the base url of the Nextcloud. 
   If the Nextcloud is installed in a subdirectory, the complete path needs to be included.
   If you're not sure what the correct url is, just copy the url from the passwords app and paste it here.
   In that case do step 4 first since you still have the app password in your clipboard.
3. Enter your nextcloud login username into the user field
4. Paste the app password created in step 2 into the token field
5. Click on the "💾"-icon to save the new account

If the account now appears in the account list and you get a green notification, you're done.

## Step 4: Check the extension
![Check the extension](./_files/setup/firefox-desktop-step-03-01.png)
It can take a little time (less than a minute) before the extension is fully synchronized with the passwords app.

1. Click on the extension icon in the browser toolbar
2. Click on the "Browse" tab in the extension popup
3. Click on the name of the account to browse folders and files fetched from the server.
   If you think you're missing something, click the "🔃"-icon to reload the server