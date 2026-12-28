START MAX BUSINESS CONTROL — ONLINE VERSION

Файллар:
- index.html: Supabase билан ишлайдиган веб-илова
- config.js: Supabase Project URL ва Publishable key учун созлама

1) config.js ни очинг.
2) YOUR_SUPABASE_PROJECT_URL ўрнига Supabase > Project Settings > Data API даги API URL ни қўйинг.
3) YOUR_SUPABASE_PUBLISHABLE_KEY ўрнига Supabase > API Keys даги Publishable key ни қўйинг.
4) Secret key ёки service_role key ни ҳеч қачон браузерга/ config.js га киритманг.
5) index.html ва config.js ни GitHub репозиторийнинг root қисмига юкланг (index.html ни алмаштиринг, config.js ни янги файл қилиб қўшинг).
6) Vercel GitHub'дан янги commit'ни автоматик deploy қилиши керак. Деплой ҳолатини Vercel > Deployments да текширинг.

МУҲИМ:
- Бу версия email + password орқали Supabase Auth'га киради.
- Supabase Auth > Users бўлимида эгаси учун user мавжуд бўлиши керак. Янги очиқ рўйхатдан ўтиш йўқ.
- Учала жадвалда RLS ёқилган бўлиши керак; policies authenticated user учун owner_id = auth.uid() билан чекланиши керак.
- Код қуйидаги устун номларини кутади:
  smbc_bookings: owner_id, customer, phone, event_date, price, advance, notes, status
  smbc_rent_payments: owner_id, payment_date, amount, note
  smbc_cash_transactions: owner_id, type, object_name, transaction_date, amount, category, method, note
- Агар cash_transactions жадвалида object_name/transaction_date номлари бошқача бўлса, иловада базага ёзиш хатоси чиқади. Устунларни текшириш учун SQL:
  select table_name, column_name, data_type
  from information_schema.columns
  where table_schema='public' and table_name like 'smbc_%'
  order by table_name, ordinal_position;

ЭСКИ LOCAL DEMO маълумотлари автоматик кўчирилмайди. Уларни алоҳида захира қилинг ва қўлда қайта киритинг.
Бу илова production учун охирги аудитдан ўтказилмаган; аввал тест маълумотлари билан текширинг.
