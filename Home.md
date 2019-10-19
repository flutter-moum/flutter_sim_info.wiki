This wiki explains what data you can get, what it is, and how to get is.

Refer to [Readme](https://github.com/flutter-moum/flutter_sim_info) for installing and useage.

### [Common data](https://github.com/flutter-moum/flutter_sim_info/wiki/Common-data)
* Allows Voip
* Carrier Name
* ISO country code
* Mobile Country code
* Mobile Network code

<br/>

### [Only android](https://github.com/flutter-moum/flutter_sim_info/wiki/Only-android)
* Not in the current version.

<br/>

### Error result
* SIM_STATE_NOT_READY
> On android: Call getSimState method and if SIM_STATE_READY is not returned, this error will be returned.  
> On iOS: Get SIM data and if return NIL, this error will be returned.
* PERMISSION_DENIED
> On android: Have not READ_PHONE_STATE permission, this error will be returned in android.
* null (string message)
> On android: An error occurs when all of the above conditions are passed but no data is available.