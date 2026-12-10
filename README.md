# Silent Mugen Docs

Статические страницы Lumora для GitHub Pages. Архив распаковывается прямо в структуру сайта. Для загрузки через браузер достаточно HTML, CSS и PNG.

## Ручная загрузка

1. Распакуйте архив, если используете ZIP. Проверьте, что на верхнем уровне лежат `index.html`, `assets/` и `lumora/`.
2. Перед загрузкой проверьте, что Contact & Support, Privacy Policy и Terms of Use содержат ссылку `mailto:silentmugen.support@gmail.com`. Оба документа вступают в силу при первой публикации своей версии на сайте.
3. Откройте репозиторий GitHub и выберите ветку `main`. В корне нажмите **Add file → Upload files**. [Репозиторий](https://github.com/SilentMugenDocs/silentmugendocs.github.io)
4. Перетащите **содержимое** папки сайта — `index.html`, `assets/` и `lumora/`. Проверьте список путей перед коммитом, включая `lumora/privacy/index.html`, `lumora/terms/index.html` и `lumora/contact/index.html`. Этот README можно хранить локально как инструкцию. [Загрузка файлов и папок через интерфейс GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository?platform=windows)
5. Введите сообщение коммита и выберите коммит в `main`. При защищённой ветке используйте предложенный GitHub вариант с веткой и pull request. Объедините его в `main`, когда будете готовы опубликовать сайт.
6. Проверьте **Settings → Pages**. Ожидаемый источник — `main` и `/(root)`, HTTPS включён. Дождитесь успешного запуска Pages в **Actions**. [Настройка источника публикации](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
7. Откройте все пять адресов по HTTPS. Проверьте, что почтовые ссылки открывают создание письма на `silentmugen.support@gmail.com` в настроенном почтовом приложении браузера. Скопируйте адрес политики в поле Privacy Policy в кабинете магазина после того, как она станет доступна по публичной ссылке. [Требования к Privacy Policy в Chrome Web Store](https://developer.chrome.com/docs/webstore/program-policies/privacy)

- [Главная](https://silentmugendocs.github.io/)
- [Lumora](https://silentmugendocs.github.io/lumora/)
- [Privacy Policy](https://silentmugendocs.github.io/lumora/privacy/)
- [Terms of Use](https://silentmugendocs.github.io/lumora/terms/)
- [Contact & Support](https://silentmugendocs.github.io/lumora/contact/)
