<a id="top"></a>

# **In App Update**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [inappupdate_package_name](home#inappupdate_package_name)
* [inappupdate_request_info](home#inappupdate_request_info)
* [inappupdate_update_priority](home#inappupdate_update_priority)
* [inappupdate_total_bytes_to_download](home#inappupdate_total_bytes_to_download)
* [inappupdate_show](home#inappupdate_show)
* [inappupdate_is_update_type_allowed](home#inappupdate_is_update_type_allowed)
* [inappupdate_client_version_staleness_days](home#inappupdate_client_version_staleness_days)
* [inappupdate_available_version_code](home#inappupdate_available_version_code)
* [inappupdate_info_availability](home#inappupdate_info_availability)
* [inappupdate_install_status](home#inappupdate_install_status)
* [inappupdate_bytes_downloaded](home#inappupdate_bytes_downloaded)
* [inappupdate_update_availability](home#inappupdate_update_availability)
* [inappupdate_complete_flexible_update](home#inappupdate_complete_flexible_update)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AppUpdateType](home#appupdatetype)
* [UpdateAvailability](home#updateavailability)
* [UpdatePromptResult](home#updatepromptresult)
* [InstallStatus](home#installstatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_package_name

Returns the package name for the app to be updated.

<br>

**Syntax:**

> ```gml
> inappupdate_package_name()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_request_info

Requests the update availability for the current app, an intent to start an update flow, and, if applicable, the state of updates currently in progress.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> inappupdate_request_info()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"inappupdate_request_info"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_update_priority

Returns the in-app update priority for this update, as defined by the developer in the Google Play Developer API. You can define in-app update priority of a release by setting inAppUpdatePriority field under

<br>

**Syntax:**

> ```gml
> inappupdate_update_priority()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_total_bytes_to_download

Returns the total number of bytes to be downloaded for this update.

<br>

**Syntax:**

> ```gml
> inappupdate_total_bytes_to_download()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_show

Display a update popup and register a listener for install status updates.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> inappupdate_show()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered when the update flow completes (user accepts/declines)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"inappupdate_show"`|
|result|[UpdatePromptResult](home#updatepromptresult)|The result code from the update flow|

<br>

Triggered during flexible updates to report download/install progress

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"inappupdate_install_status_update"`|
|install_status|[InstallStatus](home#installstatus)|The current install status|
|bytes_downloaded|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of bytes downloaded so far|
|total_bytes_to_download|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total bytes to download for this update|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_is_update_type_allowed

Returns whether an update with the provided options is allowed.

<br>

**Syntax:**

> ```gml
> inappupdate_is_update_type_allowed(update_option)
> ```

|Argument|Type|Description|
|----|----|----|
|update_option|[AppUpdateType](home#appupdatetype)|The update type to check.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_client_version_staleness_days

If an update is available or in progress, this method returns the number of days since the Google Play Store app on the user's device has learnt about an available update.

<br>

**Syntax:**

> ```gml
> inappupdate_client_version_staleness_days()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_available_version_code

If an update is available or in progress, this method returns the version code of the update. If no updates are available, this method returns an arbitrary value.

<br>

**Syntax:**

> ```gml
> inappupdate_available_version_code()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_info_availability

<br>

**Syntax:**

> ```gml
> inappupdate_info_availability()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_install_status

Returns the progress status of the update.

<br>

**Syntax:**

> ```gml
> inappupdate_install_status()
> ```

<br>

 <br>

<br>

**Returns:**

> [InstallStatus](home#installstatus)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_bytes_downloaded

Returns the number of bytes downloaded so far.

<br>

**Syntax:**

> ```gml
> inappupdate_bytes_downloaded()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_update_availability

Returns whether an update is available for the app.

<br>

**Syntax:**

> ```gml
> inappupdate_update_availability()
> ```

<br>

 <br>

<br>

**Returns:**

> [UpdateAvailability](home#updateavailability)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_complete_flexible_update

Completes a flexible in-app update that has finished downloading and triggers the installation process. The system will automatically restart the app once installation is complete. This function should only be called after receiving confirmation that a flexible update has been successfully downloaded (install status indicates download completion). Calling this function when no update is ready will have no effect.

<br>

**Syntax:**

> ```gml
> inappupdate_complete_flexible_update()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppUpdateType

These constants are referenced by the following functions:

* [inappupdate_is_update_type_allowed](home#inappupdate_is_update_type_allowed)

<br>

|Member|Description|
|----|----|
|`InAppUpdate_FLEXIBLE`||
|`InAppUpdate_IMMEDIATE`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# UpdateAvailability

These constants are referenced by the following functions:

* [inappupdate_update_availability](home#inappupdate_update_availability)

<br>

|Member|Description|
|----|----|
|`InAppUpdate_UNKNOWN`||
|`InAppUpdate_UPDATE_NOT_AVAILABLE`||
|`InAppUpdate_UPDATE_AVAILABLE`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# UpdatePromptResult

These constants are referenced by the following functions:

* [inappupdate_show](home#inappupdate_show)

<br>

|Member|Description|
|----|----|
|`InAppUpdate_UPDATE_PROMPT_OK`||
|`InAppUpdate_UPDATE_PROMPT_FAILED`||
|`InAppUpdate_UPDATE_PROMPT_CANCELED`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# InstallStatus

These constants are referenced by the following functions:

* [inappupdate_show](home#inappupdate_show)
* [inappupdate_install_status](home#inappupdate_install_status)

<br>

|Member|Description|
|----|----|
|`InAppUpdate_DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS`||
|`InAppUpdate_PENDING`||
|`InAppUpdate_DOWNLOADING`||
|`InAppUpdate_INSTALLING`||
|`InAppUpdate_INSTALLED`||
|`InAppUpdate_FAILED`||
|`InAppUpdate_CANCELED`||
|`InAppUpdate_DOWNLOADED`||
|`InAppUpdate_UPDATE_OK`||
|`InAppUpdate_UPDATE_FAILED`||
|`InAppUpdate_UPDATE_CANCELED`||

<br>