<details>
  <summary>How do I login with Google? | Google Login Fix</summary>

***

- If you're not using LSPosed you might have noticed that the Google Login button doesn't work. This is because the original signature of the application is invalidated when using LSPatch, which causes all functions related to Google Services (GMS) to not work properly.
- In order to fix that, you have to:
    1. Uninstall the patched Grindr app.
    2. Reinstall the original Grindr app (either from the Play Store or the official APK).
    3. Reboot your device (this is optional, but **HIGHLY RECOMMENDED**).
    4. Log in using your Google account.
    5. Uninstall the original Grindr app.
    6. Install the app again with GrindrPlus.
    7. Open the patched app and log in with Google **within 10 minutes**. If you wait too long, **the login will fail**.
    8. You should now be able to log in successfully using Google.

**NOTE: You'll need to repeat this process every time you want to log in with Google**.
</details>
<details>
  <summary>Maps not loading on LSPatch version? | Maps Fix</summary>

***

- For LSPatch users, the Maps functionality in Grindr won't work properly due to signature validation issues. To fix this, you'll need to set up a custom Google Maps API key.
- Here's how to set up a Google Maps API Key:
    1. Go to the Google Cloud Console at https://console.cloud.google.com/. You may need to log in with your Google account if you're not already.
    2. Select or create a new Google Cloud project to associate your API key with. If creating a new project, give it a name and ID. What you call the project is not important. Wait a few seconds for the project to be created.
    3. Make sure your new project is selected in the top dropdown menu, then open the navigation sidebar and go to "APIs & Services" > "Credentials".
    4. On the Credentials page, click "+ Create Credentials" and choose "API key" from the dropdown.
    5. Your new API key will be displayed. Click "Close" to return to the Credentials list. You should see your key listed under "API Keys".
    6. Click "Edit API key" to set up restrictions. You can give it a name, choose which websites or IP addresses can use it, and set an expiration date. For use with GrindrPlus, you should not set restrictions.
    7. Copy your API key and add it into the Grindr Plus settings for the Maps API Key.
    8. Use the install button in Grindr Plus to setup Grindr and the Maps API key.

**NOTE: You may be prompted for credit card details by Google, even though use of the Maps API is part of their 'free tier'.**
</details>
<details>
  <summary>My Grindr app suddenly stops / crashes when the module is installed!</summary> 

***

- Make sure you're using a good LSPatch/LSPosed version (official are broken on latest Android versions). Consider switching to [JingMatrix's fork](https://github.com/JingMatrix) if you haven't already.
- Check if the module supports the app version. Grindr has lots of obfuscated symbols that change in each app update and the module couldn't work (or couldn't work properly).
</details>
<details>
  <summary>I've updated to newer Android version and LSPosed/LSPatch stopped working!</summary> 

***

- The development of LSPosed/LSPatch is currently frozen and that is why, no new updates have been released to support new Android versions. Make sure you're using [JingMatrix's fork](https://github.com/JingMatrix), which works with latest updates.
</details>

<details>
  <summary>I can't see profiles, whenever I open them they're blank!</summary>

***
This most likely means you're using an AdBlocker (e.g. AdAway). Disable it or whitelist `cdn.cookielaw.org`. 

</details>
<details>
  <summary>I'm using LSPatch and I can't login with Google!</summary> 

***

As mentioned above, when using LSPatch the original signature of the application is invalidated which causes all functions related to Google Services (GMS) to not work properly.
</details>