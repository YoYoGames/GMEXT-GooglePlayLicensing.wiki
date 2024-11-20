<a id="top"></a>

# **Google Play Licensing**

This is the Google Play Licensing extension.

Google Play offers a licensing service that lets you enforce licensing policies for applications that you publish on Google Play. With Google Play Licensing, your application can query Google Play at run time to obtain the licensing status for the current user, then allow or disallow further use as appropriate.

When you target the Android platform, you get the possibility to upload your game to the Google Play app store. Using Google Play then gives you the option to add Google Licencing to your project, which is a protective measure to help reduce the risk of people running your game from sources other than Google Play.

## Extension's Features

* Protect your game from unauthorised distribution.

## Guides

This section hosts the guides to get you up and running.

* [Extension Setup](extension_setup)
* [Extension Options](extension_options)

## Functions

This new version of the extension will require developers to manually make the validation of the license using a provided function and also allows them to handle the response in a way they see fit.

* [GooglePlayLicensing_CheckLicensing](home#googleplaylicensing_checklicensing)

## Constants

Constants

* [LicensingErrorReason](home#licensingerrorreason)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayLicensing_CheckLicensing

This function triggers the validation process of the license that will result in a callback event being executed when the process is finished. If the resulting [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) returns a not allowed flag with a `GooglePlayLicensingExtension_RETRY` (reason code), the developer should try to check the license again as this indicates there was a connection error.

> [!NOTE]
>
>  The asynchronous event will not be triggered if the **Manual Callback** option is disabled under [Extension Options](https://manual.yoyogames.com/The_Asset_Editors/Extensions.htm#extension_options).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayLicensing_CheckLicensing()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayLicensingExtension"`|
|allowed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user is licensed to use the app|
|reason|[LicensingErrorReason](home#licensingerrorreason)|When the user is not allowed, a constant describing the reason why|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LicensingErrorReason

The reason for the licensing error, if there was any

These constants are referenced by the following functions:

* [GooglePlayLicensing_CheckLicensing](home#googleplaylicensing_checklicensing)

<br>

|Member|Description|
|----|----|
|`GooglePlayLicensingExtension_RETRY`|There was probably a loss of connection with the service.|

<br>