# Трафарет (худошка) для FreakRating

Мод показывает трафарет в комнате «Художка». Горячие клавиши: **Shift+Y** — панель, **Shift+T** — показать/скрыть, **Shift+H** — поставить.

## Файлы

| Файл | Куда положить |
|---|---|
| `mods/freakrating-stencil.user.js` | в папку `mods` рядом со `start.bat`, **имя менять нельзя** |

Клиент должен уметь внедрять трафарет до скриптов игры (иначе Shift+Y гасится игрой). В сборке `FreakRating-Clean` это уже сделано через `fc:stencil-source` в `main.ts` и ранний `webFrame.executeJavaScript` в `preload.ts`.

## Установка

1. Скачай `mods/freakrating-stencil.user.js`.
2. Положи в `FreakRating-Clean\mods\freakrating-stencil.user.js`.
3. Запусти `start.bat`.

Лог внедрения: `mods\_inject.log`, строка `FRStencil=true` означает, что мод активен.

Оригинал мода: https://github.com/Dm5Xia9/freakrating-pixel
