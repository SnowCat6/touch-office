<p align="center">
  <img src="screenshots/app-icon.png" alt="Иконка Touch Office" width="128">
</p>

<h1 align="center">Touch Office для Android</h1>

<p align="center">
  <b>Ваши документы, книги и записи — на телефоне и планшете.
  Без учётной записи, без облака, без подписки: всё работает на устройстве.</b>
</p>

<p align="center">
  <a href="https://github.com/SnowCat6/touch-office/releases"><img src="https://raw.githubusercontent.com/Kunzisoft/Github-badge/main/get-it-on-github.png" alt="Скачать с GitHub" height="60"></a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/SnowCat6/touch-office"><img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Добавить в Obtainium" height="60"></a>
</p>

<p align="center">
  <img alt="Версия 0.0.1-alpha" src="https://img.shields.io/badge/version-0.0.1--alpha-brightgreen?style=flat-square">
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B%20(API%2029)-green?style=flat-square">
  <img alt="Rust и Kotlin" src="https://img.shields.io/badge/engine-Rust%20%C2%B7%20UI%20Kotlin%2FCompose-blue?style=flat-square">
  <img alt="Лицензия MIT или Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue?style=flat-square">
</p>

<p align="center">
  <a href="#почему-touch-office">Почему</a> ·
  <a href="#читалка-книг">Книги</a> ·
  <a href="#скриншоты">Скриншоты</a> ·
  <a href="SCREENSHOTS.md">Все кадры</a> ·
  <a href="#установка">Установка</a> ·
  <a href="#лицензия">Лицензия</a>
</p>

**English.** Touch Office is an Android office suite and book reader built on the
WordCraft engine: DOCX editing with the document's own layout, FB2 and EPUB books,
Read Aloud with Russian neural voices, on-device dictation and call-recording
transcription, spaces over local and network folders, and a layout that follows the
window — phone, tablet, split screen, tablet-top and picture-in-picture. No account,
no cloud, no telemetry. This branch is the public showcase: screenshots, release
notes and the signed APKs; source code is not published here.

## Почему Touch Office

**Ваш документ выглядит как документ.** Не превращаем DOCX в «редактор бумажек»:
шрифты, отступы, таблицы, колонтитулы, формулы и сноски — всё на месте, страница
рисуется так, как её сделал автор файла. И правится пальцем, без мыши.

**Книги — это полноценная читалка.** Открывает **FB2** и **EPUB** прямо из памяти
телефона: обложка, главы, оформление книги, большой текст, обе ориентации. Ничего
конвертировать и загружать не нужно — открыл файл и читаешь.

**Читает вслух.** Системный голос Android и четыре русских нейроголоса Piper.
Подсветка читаемой фразы и слова, оглавление по заголовкам, скорость от 0,5× до
2,5× и возврат с того места, где остановились, — даже после закрытия приложения.

**Понимает записи.** Находит диктофонные записи и записи звонков, распознаёт их
моделью GigaAM прямо на телефоне и кладёт расшифровку рядом с аудио. Текст остаётся
у вас, в сеть не уходит ни секунды.

**Не требует ничего лишнего.** Нет учётной записи, подписки, рекламы, аналитики и
синхронизации. Интернет нужен только чтобы скачать голос или модель распознавания.
Ваши файлы лежат там, где лежат, — в папках телефона или на вашем NAS.

**Один APK — телефон и планшет.** Раскладка подстраивается под окно: две стойки
инструментов на планшете, нижняя лента на телефоне, режим «только страница» и кадр
«картинка в картинке», когда окно стало совсем маленьким.

## Читалка книг

Touch Office читает **FB2** и **EPUB** — форматы, в которых живут домашние библиотеки
и скачанные книги. Это не просмотрщик «вложений»: книга открывается страницами или
сплошным текстом на выбор, помнит место чтения, показывает обложку и картинки
главы, листается жестом и читается вслух тем же голосом, что и документы.

<p align="center">
  <img src="screenshots/phone-book.png" alt="FB2-книга в сплошном тексте" width="240">
  <img src="screenshots/phone-landscape-book.png" alt="Книга в горизонтальной ориентации" width="420">
</p>

Поддерживаются и обычные форматы чтения: PDF открывается страницами, Markdown и
текст — как обычный документ, картинки — в просмотрщике с масштабом.

## Скриншоты

Телефон, светлая тема:

| Файлы и папки | Пространства | Редактор, вид страницы |
|---|---|---|
| ![Файлы](screenshots/phone-files.png) | ![Пространства](screenshots/phone-spaces.png) | ![Редактор](screenshots/phone-editor.png) |
| **Записи и распознавание** | **Расшифровка записи** | **Настройки речи** |
| ![Записи](screenshots/phone-audio.png) | ![Расшифровка](screenshots/phone-transcript.png) | ![Настройки речи](screenshots/phone-speech.png) |

Телефон, горизонтально:

| Файлы | Редактор | Книга |
|---|---|---|
| ![Файлы](screenshots/phone-landscape-files.png) | ![Редактор](screenshots/phone-landscape-editor.png) | ![Книга](screenshots/phone-landscape-book.png) |

Планшет и тёмная тема — на отдельной странице: **[все скриншоты приложения →](SCREENSHOTS.md)**

## Установка

Готовые сборки — на странице [Releases](https://github.com/SnowCat6/touch-office/releases).
Версия **0.0.1-alpha**, Android 10 (API 29) и новее, процессор `arm64-v8a` —
практически любой телефон и планшет с Android 10+.

| Файл | Назначение | Разрешения |
|---|---|---|
| `touch-office-0.0.1-alpha.apk` | личная установка | «Доступ ко всем файлам» и журнал звонков: источник «Записи» видит записи звонков, «Документы» и «Загрузки» открываются напрямую |
| `touch-office-0.0.1-alpha-market.apk` | для магазинов | только MediaStore и системный выбор файлов; записи диктофона импортируются через «Поделиться» |

Обе сборки подписаны одним ключом (не отладочным) и обновляют друг друга.
Контрольные суммы SHA-256:

```
e43a33a4f974ac9bf275d51ec5af0f2f132a3eba708981269038c400668a8e1b  touch-office-0.0.1-alpha.apk
b33532049ff7327df9b7282690f7163cca3d3616c31feea4f312013d787aa2e5  touch-office-0.0.1-alpha-market.apk
```

Отпечаток сертификата подписи: `4f8580eb943d95f928f8d6b994d84721848e6eadc6f89133fbccbffab9c2b639`.

Первая установка — через файловый менеджер или `adb install`. Обновление поверх прошлых
сборок этой ветки проходит обычной установкой.

## Что внутри

- **Документы.** DOCX — правка по макету документа: шрифты и начертания, стили,
  списки, отступы, таблицы, рисунки, ссылки, колонтитулы, номера страниц, формулы,
  сноски. Сохранение на место, отправка, печать, конвертация в FB2/EPUB.
- **Чтение.** FB2 и EPUB книгами, PDF страницами, Markdown и текст — документом.
- **Речь.** Чтение вслух четырьмя русскими голосами Piper или системным голосом;
  форматирование чисел, дат и сокращений для озвучки; полка «Продолжить чтение».
- **Записи.** Диктофон и звонки → текст на устройстве, расшифровка с метками
  времени рядом с аудио и как обычный документ.
- **Места.** Локальные «Документы» и «Загрузки», папка приложения, системный выбор
  папок, SMB, WebDAV, SFTP, поиск серверов в сети, приём файлов из других приложений.
- **Окно.** Телефон, планшет, сложенный экран, разделённое окно, режим стола и PiP;
  панели не двигают документ, место чтения сохраняется при повороте.

## Чего в этой ветке нет

Исходного кода, сборочных файлов, внутренней документации и планов — здесь только
витрина, лицензии и уведомления. Приложение не собирает аналитику, не требует
учётной записи и не отправляет документы в сеть, кроме ваших собственных действий
(почта, мессенджер, сетевые папки).

## Поддержать проект

Если проект полезен — поставьте звезду репозиторию. Ошибки и предложения —
в [Issues](https://github.com/SnowCat6/touch-office/issues).

## Лицензия

Код Touch Office распространяется под **MIT** или **Apache-2.0** на выбор:
[LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE). Сторонние движки, шрифты и
данные остаются под своими лицензиями — их перечень в [NOTICE](NOTICE). Название и
оформление приложения лицензией не передаются. Touch Office не связан с Microsoft;
Word — товарный знак Microsoft Corporation.
