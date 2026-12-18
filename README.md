![INTERPLAY • Твоя музыка. Твой стиль. Твоя волна.](media/banner.png)

<p align="center">
  <img alt="Бета" src="https://img.shields.io/badge/INTERPLAY-BETA-9F81FF?style=flat-square&labelColor=11152C">
  <img alt="Платформа" src="https://img.shields.io/badge/Rust-Tauri-54DEFF?style=flat-square&labelColor=11152C">
  <a href="https://github.com/ryuuasu/interplay-releases/releases"><img alt="Всего скачиваний" src="https://img.shields.io/github/downloads/ryuuasu/interplay-releases/total?label=скачиваний&style=flat-square&color=53DDEB&labelColor=11152C"></a>
  <a href="https://github.com/ryuuasu/interplay-releases/stargazers"><img alt="Звёзды GitHub" src="https://img.shields.io/github/stars/ryuuasu/interplay-releases?label=звёзд&style=flat-square&color=F7A8FF&labelColor=11152C"></a>
</p>

**INTERPLAY** — музыкальный плеер для Windows, Android и iOS. Включи «Мою волну», открой текст песни и следи за словами в такт музыке. В динамической теме цвета интерфейса меняются вместе с обложкой трека.

## Скачать INTERPLAY

<!-- packages:start -->
| Платформа | Версия | Установка |
| :-- | :-- | :-- |
| **Windows** · x64 | 0.2.2 | [![Скачать EXE](https://img.shields.io/badge/Windows-EXE-397BEC?style=for-the-badge&labelColor=151D3B)](https://github.com/ryuuasu/interplay-releases/releases/download/v0.2.2-windows/INTERPLAY-0.2.2.exe) |
| **Android** · телефоны и планшеты | 0.2.2 | [![Скачать APK](https://img.shields.io/badge/Android-APK-189B83?style=for-the-badge&labelColor=151D3B)](https://github.com/ryuuasu/interplay-releases/releases/download/v0.2.2-android/INTERPLAY-0.2.2.apk) |
| **iPhone и iPad** · arm64 | 0.2.1 | [![Скачать IPA](https://img.shields.io/badge/iOS-IPA-9164E8?style=for-the-badge&labelColor=151D3B)](https://github.com/ryuuasu/interplay-releases/releases/download/v0.2.1-ios/INTERPLAY-0.2.1.ipa) |
<!-- packages:end -->

Уже пользуешься INTERPLAY? Открой **Настройки → О приложении → Проверить обновления**. Сохрани установленную версию до обновления, чтобы не потерять локальные плейлисты и избранное.

## Что нового в 0.2.2

**Windows и Android** · Лайки быстрее появляются в поиске, «Моей волне» и длинных плейлистах. При первом запуске каждой бета-версии плеер напоминает, где хранится медиатека, а затем показывает список изменений.

**Android** · Ограничили доступ к файлам. Теперь перед установкой следующего обновления плеер сверяет сертификат APK и проверяет, что версия новее установленной.

**iPhone и iPad** · Доступна версия 0.2.1. Инструкция по установке — в разделе [«Полезно знать»](#полезно-знать).

[Все выпуски и изменения](https://github.com/ryuuasu/interplay-releases/releases) · [Сообщить об ошибке](https://github.com/ryuuasu/interplay-releases/issues/new) · [Предложить идею](https://github.com/ryuuasu/interplay-releases/issues/new?title=Идея%20%E2%80%94%20)

![Моя волна на компьютере и выбор темы на телефоне. Демонстрационные треки.](media/screens.png)

## Слушай по-своему

| Возможность | Как пользоваться |
| :-- | :-- |
| **Моя волна** | Отмечай любимые треки сердечком. Плеер учитывает избранное и плейлисты при подборе музыки. |
| **Поиск и плейлисты** | Ищи по исполнителю или названию сразу в нескольких каталогах. Собирай подборки и добавляй свои обложки. |
| **Текст песни** | Следи за подсветкой строк и слов. Если вокал опережает текст, сдвинь подсветку вручную. Точность зависит от доступной разметки. |
| **Звук** | Выбери пресет или настрой пять полос эквалайзера. Включи нормализацию громкости и плавные переходы между треками. |
| **Оформление** | Выбирай анимированные темы со стеклянными панелями или подстраивай палитру под обложку. В режиме производительности эффектов меньше. |
| **Мини-плеер** | Переключай треки в фоне через системное управление воспроизведением. |

## Полезно знать

<details>
<summary><b>Как перенести плейлист?</b></summary>

Открой **Плейлисты → Импорт** и вставь публичную ссылку из Яндекс Музыки, VK Музыки, Spotify или SoundCloud. Если сервис не показывает треки без входа, вставь список в формате «Исполнитель — Название», по одному треку на строку. Из VK можно скопировать и строки с длительностью.

</details>

<details>
<summary><b>Как обновиться и сохранить музыку?</b></summary>

Начиная с версии 0.2.1 плеер проверяет обновления при запуске. В разделе **Настройки → О приложении** можно повторить проверку и посмотреть, что изменилось. В Windows доступна автоматическая загрузка с подтверждением установки.

**Не удаляй приложение перед обновлением.** Плейлисты, избранное и настройки хранятся на устройстве. После удаления приложения эти данные можно потерять.

</details>

<details>
<summary><b>Как установить на iPhone или iPad?</b></summary>

Скачай IPA и подпиши его через [Sideloadly](https://sideloadly.io/) или [SideStore](https://sidestore.io/). Для обновления используй прежний Apple ID и тот же идентификатор приложения. Новую версию IPA нужно установить вручную.

</details>

## Проверка APK

[Отчёт VirusTotal для Android 0.2.2](https://www.virustotal.com/gui/file/dff678e0842ca9bf2f33833e77114901f9d898d46ff9ed39ec325904a24b872f) · **0 из 66** движков отметили файл как вредоносный на момент публикации. Это не гарантирует безопасность.

Google Play Защита блокировала **0.2.1** на одном устройстве. Статус проверки **0.2.2** в Play Защите пока неизвестен. Если появится предупреждение, отмени установку и оставь защиту включённой.

<details>
<summary><b>SHA-256 · INTERPLAY-0.2.2.apk</b></summary>

```
dff678e0842ca9bf2f33833e77114901f9d898d46ff9ed39ec325904a24b872f
```

</details>

<details>
<summary><b>Архив 0.2.1 · Скриншоты VirusTotal и SHA-256</b></summary>

Проверка от 17 декабря 2026 года, 19:47 UTC. Нажми на снимок, чтобы открыть его в полном размере.

| Результаты проверки | Сведения о файле |
| :--: | :--: |
| [![VirusTotal — 0 из 59](media/vt-report.png)](media/vt-report.png) | [![VirusTotal — размер и SHA-256 файла](media/vt-details.png)](media/vt-details.png) |

**SHA-256** для `INTERPLAY-0.2.1.apk`

```
0b2b3a4d6117bcce3019a52a3e8da7b627da888865d10b3fed2e612e4734c66e
```

[Открыть актуальный отчёт VirusTotal](https://www.virustotal.com/gui/file/0b2b3a4d6117bcce3019a52a3e8da7b627da888865d10b3fed2e612e4734c66e)

</details>

## Помоги улучшить плеер

INTERPLAY в бета-тестировании. Если что-то пошло не так, [создай обращение](https://github.com/ryuuasu/interplay-releases/issues/new). Укажи модель устройства, версию системы и приложения, а также шаги, после которых появилась ошибка. Перед публикацией скриншота скрой личные данные.

Поддержать проект можно звёздочкой на GitHub или через раздел **«Поддержать»** в плеере.

---

<p align="center">INTERPLAY · 2026 · <a href="https://github.com/ryuuasu">ryuuasu</a></p>
