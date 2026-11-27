# Художка / трафарет

Shift+Y — панель, Shift+T — показать, Shift+H — поставить.

## Все файлы мода

| Файл в репозитории | Куда ставить |
|---|---|
| `mods/freakrating-stencil.user.js` | `FreakRating-Clean\mods\freakrating-stencil.user.js` (имя менять нельзя) |
| `client/src/main/main.ts` | исходник клиента: IPC `fc:stencil-source` |
| `client/src/preload/preload.ts` | исходник клиента: раннее внедрение до скриптов игры (иначе Shift+Y гасится игрой) |

## Простая установка

Скачай `freakrating-stencil.user.js`, положи в `mods`, запусти `start.bat`.
В чистой сборке раннее внедрение уже настроено.

Проверка: `mods\_inject.log` → `FRStencil=true`.

Оригинал: https://github.com/Dm5Xia9/freakrating-pixel
