# pankov-system

Обновленный сайт-визитка проекта «Косметолог и деньги» (Валерий Панков, бизнес-наставник для частных косметологов и владельцев студий).

## Что обновлено (19.12.2026)

1. Статус оператора: убраны закрытое ИП, ИНН и ОГРНИП из `index.html` и `privacy.html`, указан статус **самозанятый Валерий Панков (НПД)**.
2. График и длительность: **Пн-Чт 14:00-20:00 Уфа (12:00-18:00 МСК)** и бесплатная **30-минутная диагностика**.
3. Воронка и ссылки:
   - DIKIDI: `https://dikidi.ru/1896700`
   - Telegram-бот: `https://t.me/cosmetolog_money_bot`
   - Канал Telegram: `https://t.me/cosmetolog_money`
   - MAX-бот: `https://max.ru/se14928272_bot`
   - Канал MAX: `https://max.ru/channel_cosmetolog_money`
   - ВК-бот Senler: `https://vk.cc/d4IqT0`
   - Сообщество ВК: `https://vk.ru/cosmetolog_money`
   - Альбом кейсов ВК: `https://vk.ru/album-234869084_311039054`
   - Отзывы ВК: `https://vk.ru/topic-234869084_69357026`
4. Кейсы: заменены на 3 утвержденные карточки в папке `assets/` (`case-nadezhda.jpg`, `case-svetlana.jpg`, `case-elena.jpg`) с читаемыми HTML-подписями и ссылками на ВКонтакте.
5. Дизайн и скорость: удален тяжелый Tailwind Play CDN, встроен легкий статический CSS, исправлены контраст кнопок статей, `line-height` у H1 и добавлена компактная мобильная нижняя панель.

## Как загрузить на GitHub Pages

1. **Не удаляйте** существующую папку `images/` (там лежат `logo.png` и `valery-pankov.jpg`).
2. Загрузите с заменой в корень репозитория: `index.html`, `privacy.html`, `README.md`.
3. Загрузите папку `assets/` с тремя изображениями кейсов.
4. Нажмите **Commit changes**. Через 1-2 минуты сайт обновится на `https://valeriy888-ship-it.github.io/pankov-system/`.
