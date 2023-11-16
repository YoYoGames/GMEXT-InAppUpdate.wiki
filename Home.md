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

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AppUpdateType](home#appupdatetype)
* [UpdateAvailability](home#updateavailability)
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

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_request_info

Requests the update availability for the current app, an intent to start an update flow, and, if applicable, the state of updates currently in progress.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> inappupdate_request_info()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"inappupdate_request_info"`|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code|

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

**Returns:**

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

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

**Returns:**

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# inappupdate_show

Display a update popup

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> inappupdate_show()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"inappupdate_show"`|
|result|[UpdateAvailability](home#updateavailability)||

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

**Returns:**

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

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

**Returns:**

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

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

**Returns:**

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)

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

**Returns:**

> N/A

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

**Returns:**

> [UpdateAvailability](home#updateavailability)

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

* [inappupdate_show](home#inappupdate_show)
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

# InstallStatus

These constants are referenced by the following functions:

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