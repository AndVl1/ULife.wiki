Back-end code can be found [here](https://github.com/siiena25/unity-life/tree/main/unity_life_backend)

# Стэк

- Архитектура -  MVI
- [ktor](http://ktor.io/) для http запросов
- UI на Views и [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Coil](http://coil-kt.github.io/) для загрузок картинок Compose
- [Glide](https://github.com/bumptech/glide) для картинок в классическиз view
- [Navigation Components](https://developer.android.com/guide/navigation/navigation-getting-started) для навигации в фрагментах
- [Koin](https://insert-koin.io/) для иньекции зависимостей
- Получение названий мест из геолокации с помощью [Positionstack](https://positionstack.com)
- Загрузка картинок в [ImgBB](https://ru.imgbb.com)
- Загрузка apk в Telegram чаты

# Локальная сборка проекта

- Сделай fork
- Добавить в local.properties
  - `IMGBB_API_KEY = `API ключ [imgBB](https://api.imgbb.com)
  - `POSITIONSTACK_API_KEY = ` API ключ [positionstack](https://positionstack.com)
  - `maps_api_key = ` Google Maps API ключ - [Google Cloud console](https://console.cloud.google.com) (you should create and link application)
- Собирай :)


