This wiki explains what data you can get, what it is, and how to get is.

Refer to [Readme](https://github.com/flutter_moum/flutter_sim_info) for installing and useage.

### [Common data](https://github.com/flutter_moum/flutter_sim_info/wiki/%EA%B3%B5%ED%86%B5-%EB%8D%B0%EC%9D%B4%ED%84%B0)
* Allows Voip
* Carrier Name
* ISO country code
* Mobile Country code
* Mobile Network code


### [Only android](https://github.com/flutter_moum/flutter_sim_info/wiki/%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C%EC%9A%A9-%EB%8D%B0%EC%9D%B4%ED%84%B0)
* Not in the current version.


### Error result
* SIM_STATE_NOT_READY
> On android: Call getSimState method and if SIM_STATE_READY is not returned, this error will be returned.  
> On iOS: Get SIM data and if return NIL, this error will be returned.
* PERMISSION_DENIED
> On android: Have not READ_PHONE_STATE permission, this error will be returned in android.
* null (string message)
> On android: An error occurs when all of the above conditions are passed but no data is available.