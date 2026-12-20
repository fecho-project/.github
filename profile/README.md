# Fecho

Self-hosted музыкальный плеер: библиотека, плейлисты, теги, офлайн-кеш, тексты песен, эквалайзер, поиск музыки.

> Вдохновлён плеером Kate Mobile. Спасибо его авторам за ориентир, а VK - за то, что убедили не хранить музыку в чужих облаках.

- **[fecho](https://github.com/fecho-project/fecho)** - единый `docker-compose.yml` для развёртывания.
- **[fecho-backend](https://github.com/fecho-project/fecho-backend)** - сервер (Laravel, PostgreSQL, Reverb) и веб-плеер (Vue 3). Смотрит в интернет через прокси, работает автономно.
- **[fecho-world](https://github.com/fecho-project/fecho-world)** - опциональный поиск треков во внешних источниках (FastAPI, `yt-dlp`). Приватный, доступен только бэкенду.
- **[fecho-android](https://github.com/fecho-project/fecho-android)** - Android-приложение (Kotlin Multiplatform, Compose, Media3).

![Веб-плеер](https://raw.githubusercontent.com/fecho-project/fecho-backend/main/docs/screenshots/web-music.png)
![Android-приложение](https://raw.githubusercontent.com/fecho-project/fecho-android/main/docs/screenshots/screenshots.jpg)
