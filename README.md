# mindbody

> NodeJS Mindbody API Interface — заготовка интеграции с Mindbody API (2017).

## Статус

**Архив.** Репозиторий создан в 2017 году как каркас интеграции; исходный код в нём
не публиковался. Сохранён как историческая ссылка и место для будущей реализации.

## Что это

[Mindbody](https://www.mindbodyonline.com/) — платформа для фитнес-клубов, студий йоги
и салонов: клиенты, расписания, абонементы, оплаты. Публичное API:
`https://api.mindbodyonline.com/public/v6/` (REST, требуется `API-Key` + `SiteId`).

Типовой объём интеграции (примеры эндпоинтов public API v6 — сверять с актуальной документацией):

| Область | Эндпоинты |
|---------|-----------|
| Клиенты | `/client/clients`, `/client/addclient` |
| Расписание | `/class/classes`, `/class/classvisits` |
| Записи | `/appointment/appointments`, `/appointment/addappointment` |
| Продажи | `/sale/services`, `/sale/contracts` |

## Планы

Если интеграция будет реализована — Node.js + официальный SDK/HTTP-клиент,
авторизация через staff-логин (`/usertoken/issue`), обёртка над REST с retry и rate limit.

## Лицензия

См. [LICENSE](LICENSE).

---

Устарело и не поддерживается. Смежные проекты BROM: [network-map](https://github.com/RuslanStrogov/network-map), [windows-configs](https://github.com/RuslanStrogov/windows-configs).