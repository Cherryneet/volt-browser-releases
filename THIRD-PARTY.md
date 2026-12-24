# Чужие компоненты

| Компонент | Версия | Лицензия | Исходный код |
|---|---|---|---|
| Microsoft WebView2 SDK | 1.0.4402.50 | BSD-подобная, `lib/LICENSE.txt` | https://www.nuget.org/packages/Microsoft.Web.WebView2 |
| uBlock Origin Lite | 2026.1214.1444 | GPLv3, `LICENSE.txt` внутри `adblock.zip` | https://github.com/uBlockOrigin/uBOL-home |
| Tor и lyrebird (Tor Expert Bundle) | 16.0.4 | папка `licenses` внутри `tor.zip` | https://gitlab.torproject.org/tpo |
| Tor и lyrebird для Android | 16.0.4 | BSD и GPLv3 (сборка Tor), BSD (lyrebird) | https://gitlab.torproject.org/tpo |
| androidx.webkit | 1.14.0 | Apache 2.0 | https://android.googlesource.com/platform/frameworks/support |
| Шрифт Montserrat | из ветки master, декабрь 2026 | SIL OFL 1.1, `fonts/OFL.txt` | https://github.com/JulietaUla/Montserrat |

В версии для Windows uBlock Origin Lite и Tor поставляются без изменений, браузер запускает их как отдельные программы.
В версии для Android Tor тоже запускается отдельно, а списки uBlock Origin Lite (uBlock filters, EasyList, EasyPrivacy, Peter Lowe, AdGuard Mobile, RU AdList) пересобраны в `adblock.bin`; их исходные тексты лежат в репозитории uBOL-home.
Браузер Volt не связан с Tor Project, авторами uBlock Origin и производителями напитка Volt.

## Только в Volt Tenno

- Шрифты Play и Tenor Sans, лицензия SIL Open Font License 1.1, тексты лежат в папке `fonts`.
- Warframe, персонажи, рисунки и видео принадлежат Digital Extremes Ltd. Volt Tenno — бесплатная фанатская работа, она не связана с Digital Extremes и не одобрена этой компанией.
