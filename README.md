# ZiBY Apps Portfolio

Веб-сайт портфоліо мобільних додатків ZiBY. Створений на React, Vite та TypeScript. Розгортається на GitHub Pages через GitHub Actions.

## 🛠 Запуск локально

1. **Встановлення залежностей**:

   ```bash
   yarn install
   ```

2. **Запуск сервера розробки**:

   ```bash
   yarn dev
   ```

   Сайт буде доступний за адресою, яку покаже термінал (зазвичай `http://localhost:5173/`).

3. **Перевірка перед публікацією**:

   ```bash
   yarn lint
   yarn build
   ```

## 🚀 Як оновити сайт (деплой)

Деплой запускається автоматично після push у гілку `main` (workflow `.github/workflows/deploy.yml`). Також його можна запустити вручну через `workflow_dispatch` на GitHub.

Після завершення workflow зміни з'являться на сайті протягом кількох хвилин.

## 📝 Як додати новий додаток

Використай скіл `website:add-app-to-website` з маркетплейсу `zibyapps`. Ручні кроки:

1. **Логотип**: збережи зображення в `public/logos/` (для нових файлів — kebab-case, наприклад `my-new-app.png`).

2. **Дані додатку**: створи файл `src/data/apps/<kebab-case-id>.ts` за схемою `AppData` з `src/data/apps/types.ts`. Приклади — `deck-keeper.ts`, `baby-learn.ts`, `alphabet-of-time.ts`, `gamekit.ts`.

3. **Реєстрація**: додай імпорт і запис у масив `apps` у `src/data/apps.ts`.

4. **AdMob**: якщо `withAdmob: true`, додай pub ID у `public/app-ads.txt` (скрипт `sync_app_ads_txt.sh` зі скіла).

5. **Публікація**: перевір diff, зроби commit і push у `main`.

## 🌐 Мови

Сайт підтримує мови з `supportedLngs` у `src/i18n.ts`: `en`, `uk`, `de`, `es`, `fr`, `it`, `pl`. Переклади інтерфейсу лежать у `src/locales/`.
