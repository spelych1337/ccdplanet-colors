# CCDPlanet Auto Color Archive

Архив цветов кузова автомобилей с HEX-кодами.

**Автор:** SPELYCH

## Что это

Самодостаточное веб-приложение для просмотра цветов кузова машин (марка → модель → цвета с HEX, перламутр, тип покрытия и т.д.).

Данные встроены прямо в HTML — ничего дополнительно загружать не нужно.

## Быстрый старт

1. Скачай оригинальный архив `ccdplanet_colors.zip` (или файлы из него).
2. Переименуй `ccdplanet_colors.html` → `index.html`
3. Залей оба файла (`index.html` и `ccdplanet_colors.csv`) в этот репозиторий через **Add file → Upload files** на GitHub.

После этого включи **GitHub Pages**:
- Settings → Pages → Source: Deploy from a branch → Branch: `main` / root → Save

Сайт появится по адресу:
**https://spelych1337.github.io/ccdplanet-colors/**

## Telegram Mini App

1. Создай бота у [@BotFather](https://t.me/BotFather)
2. Команда `/newapp` или в настройках бота → Bot Settings → Menu Button / Web App
3. Укажи URL: `https://spelych1337.github.io/ccdplanet-colors/`
4. Добавь кнопку в меню бота или команду, которая открывает Web App.

Готово — пользователи смогут открывать архив цветов прямо внутри Telegram.

## Структура

| Файл | Описание |
|------|----------|
| `index.html` | Полностью рабочее приложение |
| `ccdplanet_colors.csv` | Исходные данные (для обновлений) |

## Примечание

HEX-коды приблизительные. Использовать с пониманием этого.

---

Сделано для удобного использования в Telegram Mini App.
