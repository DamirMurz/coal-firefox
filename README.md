# Coal · Уголь

A monochrome Firefox theme that fits navigation, tabs and the address bar into one row. The bookmarks bar slides over the page, and a faceted piece of coal sits at the center of each new tab.

[Download ZIP](https://github.com/DamirMurz/coal-firefox/archive/refs/heads/main.zip) · [Install](#install) · [Установка](#установка)

![Coal on a new tab with the single-row toolbar and graphite wallpaper](screenshots/new-tab.png)

## Install

Tested with Firefox **162.0.2** on Windows using horizontal tabs and the built-in **Dark** theme.

1. Open `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support` and click **Open Folder** next to **Profile Folder**.
3. Extract the ZIP and copy the [chrome](chrome) folder into that profile. If you already use custom CSS, back it up and merge the files to preserve your changes.
4. Quit Firefox completely and reopen it.

For the minimal New Tab shown above, turn off search, shortcuts, weather and recommended content in Firefox Home settings. The wallpaper is embedded in [userContent.css](chrome/userContent.css). Ordinary websites keep their own styles.

![Firefox Appearance settings with Coal applied](screenshots/settings.png)

Adjust colors and spacing in the first `:root` block of [userChrome.css](chrome/userChrome.css). Restart Firefox to see changes. To uninstall, remove the two Coal stylesheets or restore your backups and restart.

## Установка

«Уголь» объединяет навигацию, горизонтальные вкладки и адресную строку в один ряд. Панель закладок выдвигается поверх страницы. Для оформления меню выберите встроенную тему Firefox **«Тёмная»**.

1. В `about:config` включите `toolkit.legacyUserProfileCustomizations.stylesheets`, установив значение `true`.
2. В `about:support` найдите папку профиля и нажмите **«Открыть папку»**.
3. [Скачайте архив](https://github.com/DamirMurz/coal-firefox/archive/refs/heads/main.zip), распакуйте его и скопируйте папку `chrome` в папку профиля. Если у вас уже есть свои стили, сохраните резервную копию и объедините файлы вручную.
4. Полностью закройте Firefox и запустите его снова.

Чтобы новая вкладка выглядела как на скриншоте, отключите поиск, ярлыки, погоду и рекомендации в настройках домашней страницы. Фон уже встроен в `userContent.css`.

Цвета и размеры можно изменить в первом блоке `:root` файла `userChrome.css`. Чтобы удалить тему, уберите оба файла стилей или восстановите резервные копии и перезапустите Firefox.
