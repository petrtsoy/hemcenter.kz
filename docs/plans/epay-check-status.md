# Halyk epay: check-status и paymentType

Разбор 20.11.2026. epay добавляет в ответ check-status поле `transaction.paymentType` (String:
ApplePay, CardID, HalykId, PAN, QR, Credit, LOAN, INSTALLMENT и др.). Бой перенесен с 14.12 на 10.12.2026
(письмо epay); код к этому готов, см. ниже.

Правки не обязательны: `checkPaymentStatus()` (`user/plugins/online-order-fs/online-order-fs.php`)
возвращает JSON как есть, `apiPaymentConfirm()` читает только `resultCode` ('100') и
`transaction.statusName` (CHARGE/AUTH); лишние поля проходят мимо.

- [ ] (по желанию) Сохранять `paymentType` и блок `transaction` в `$row['payment']` при подтверждении
      через API-фоллбэк (сейчас там только `payment_status` и `payment_api_check`, а у колбэка весь
      запрос лежит в `payment.raw`). Нужно для разбора споров: LOAN/INSTALLMENT по возвратам ведут
      себя не как карта. 3–4 строки.
- [x] Боевой оверрайд `user/config/plugins/online-order-fs.yaml` на сервере (09.12.2026).
      16.08.2026 в 12:32 файл переписали без секции `payment` (старый остался как
      `online-order-fs.yaml.bak`), и плагин взял тестовые дефолты из своего yaml: по `api.log` с
      19.08 по 06.12 все запросы шли в `test-epay-oauth.epayment.kz`, реальные оплаты не проходили.
      Блок `payment` возвращен из `.bak`, `status_url` заменен на боевой
      `https://epay-api.homebank.kz/check-status/payment/transaction` (раньше был тестовым и на бою).
      Копия до правки – `online-order-fs.yaml.20261209`.
- [x] Сверка с МИС (09.12.2026). После 19.08 в `hc_schedule_planning` одна заявка с сайта: ID 192080,
      прием 30.11 15:00, врач 233, weborder 179580116873456 (подана 27.11 22:42, денег не было).
      Все 14 вызовов `saveorder` от 06.12 МИС отклонила с 422 (нет ctype, doctor или time), записей
      не создано, в `website.log` пусто: `fail()` ошибки валидации не пишет.
- [x] 422 от 06.12 разобраны: атака через Tor (выходные узлы 185.220.101.x, 109.70.100.x,
      192.42.116.x и др., около 1200 запросов к `/api/onlineorder`; 07.12 – хвост). Перебор
      эндпоинтов, path traversal, webshell- и XSS-пробы, 15 поддельных колбэков `code=ok`.
      Колбэк не проверял оплату, поэтому плагин ставил `paid=1` и слал заказ в МИС; МИС отбила
      только из-за пустых врача и времени. Следы – черновики в `orders/` (`WEBSHELL_TEST_12345`
      и т.п.) и access-лог Apache.
- [x] Исправлено и выкачено 09.12.2026 (c39a839): оплата подтверждается только через check-status
      (resultCode 100, AUTH/CHARGE, тот же invoiceID и сумма), цена – из МИС (`checktype`), номер
      заказа – только серверный (15 цифр), неполный черновик не сохраняется, initpayment и отмена –
      только для своей сессии, `paymentType` сохраняется.
- [x] Лог плагина (94fdc36): `curl()` писал заголовки (Bearer, ключ HR API) и полные тела ответов
      МИС и epay, включая `checkiin` с данными пациентов, 560 МБ. Теперь одна строка: метод, адрес
      с маской ИИН, статус, длина; ротация на 20 МБ. Старый лог на сервере (`api.log.1`) и
      локальная копия переписаны без тел и заголовков.
- [ ] МИС: отказ от дублей по `schp_weborder` и логирование 422 в `saveorder` – отдельная задача
      в репо mis.
- [ ] Боевые настройки оплаты живут только на сервере в git-отслеживаемом файле; при выкате их
      легко затереть снова. Подумать о переносе в `user/env/hemcenter.kz/config/plugins/`.
