Back-end code can be found [here](https://github.com/siiena25/unity-life/tree/main/unity_life_backend)

# Stack

- MVI as architecture 
- [ktor](http://ktor.io/) for http requests
- UI with Views and [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Coil](http://coil-kt.github.io/) for image viewing in Compose
- [Glide](https://github.com/bumptech/glide) for images in views
- [Navigation Components](https://developer.android.com/guide/navigation/navigation-getting-started) for navigating with fragments
- [Koin](https://insert-koin.io/) for DI
- Get places name from LatLng with [Positionstack](https://positionstack.com)
- Loading images to [ImgBB](https://ru.imgbb.com)
- Uploading apk's to Telegram chats

# Making own fork

- Fork project
- Add to local.properties
  - `IMGBB_API_KEY = `API key from [imgBB](https://api.imgbb.com)
  - `POSITIONSTACK_API_KEY = ` API key from [positionstack](https://positionstack.com)
  - `maps_api_key = ` Google Maps API key from [Google Cloud console](https://console.cloud.google.com) (you should create and link application)
- Build :)




