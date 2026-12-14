# Firebase: журнал из дома

Firebase нужен, чтобы ученики открывали журнал со своих устройств, когда компьютер учителя выключен. Данные хранятся в Firestore, а сайт остаётся статическим.

Конфиг проекта `dnevnik-chinese` уже вставлен в `js/firebase-config.js`. Осталось включить в консоли Firebase три вещи: **Authentication → Anonymous**, **Firestore Database** и правила доступа. Пока это не сделано, сайт автоматически работает через `server.py` (по http) или `localStorage` (по `file://`).

## Что включить сейчас

1. [console.firebase.google.com](https://console.firebase.google.com) → проект **dnevnik-chinese**.
2. **Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save**.
3. **Build → Firestore Database → Create database → Production mode → регион `europe-west3` (или ближайший) → Enable**.
4. **Firestore Database → Rules** → вставить правила из шага 5 → **Publish**.
5. Перезагрузить журнал. В консоли браузера `ZHSync.mode` должен стать `firebase`.

---

## 1. Создайте проект

1. Откройте [console.firebase.google.com](https://console.firebase.google.com) и войдите в Google-аккаунт.
2. **Add project** → название, например `bamboo-journal` → можно отключить Google Analytics → **Create project**.

## 2. Включите Firestore

1. Слева **Build → Firestore Database** → **Create database**.
2. Режим **Production mode** → регион, ближайший к вам (например, `europe-west3`) → **Enable**.

## 3. Включите анонимный вход

1. **Build → Authentication** → **Get started**.
2. Вкладка **Sign-in method** → **Anonymous** → **Enable** → **Save**.

Анонимный вход не показывает ученикам экран логина Google: Firebase просто выдаёт каждому браузеру технический идентификатор.

## 4. Конфиг приложения

Для проекта `dnevnik-chinese` конфиг уже лежит в `js/firebase-config.js`:

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "dnevnik-chinese.firebaseapp.com",
  projectId: "dnevnik-chinese",
  storageBucket: "dnevnik-chinese.firebasestorage.app",
  messagingSenderId: "310828083691",
  appId: "1:310828083691:web:f618c1a7a619f86d7811ae",
  useAuth: true,
};
```

Если понадобится другой проект: шестерёнка → **Project settings → General → Your apps → Web (`</>`)** → скопировать `firebaseConfig` и заменить значения в файле. Ключи Firebase не секретны: доступ защищают правила Firestore, а не сам конфиг.

Если в конфиге есть `databaseURL` — это Realtime Database, проекту она не нужна: журнал использует Firestore. Вставлять `databaseURL` не обязательно.

## 5. Опубликуйте правила

**Firestore Database → Rules** → замените текст на:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /bamboo_state/{entry} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Нажмите **Publish**.

Если решили работать без анонимного входа (`useAuth: false`), правила должны быть публичными:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /bamboo_state/{entry} {
      allow read, write: if true;
    }
  }
}
```

Публичные правила проще, но любой, кто узнает адрес проекта, сможет прочитать или изменить журнал. Для детских данных лучше оставить `useAuth: true`.

**Важно про пароли.** В демо-версии `js/boot.js` синхронизирует в Firestore все ключи `localStorage`, включая `credentials` (пароль учителя и изменённые пароли учеников). Любой, кто получит доступ к проекту, сможет прочитать эти документы. Это демонстрационная защита, а не настоящая авторизация: для реального журнала нужны серверная проверка ролей и хеширование паролей. Пока журнал используется как учебный, не храните в нём чужие настоящие пароли.

## 6. Откройте сайт

Локально:

```
python3 server.py
```

и зайдите на `http://127.0.0.1:8000/`. `localhost` уже разрешён в Firebase.

Чтобы открыть журнал из дома, сайт нужно выложить в интернет. Самый простой способ без Node.js:

1. Откройте [app.netlify.com/drop](https://app.netlify.com/drop).
2. Удалите `data/state.json` (если он есть) — на статическом хостинге этот файл стал бы доступен по прямой ссылке. Папку `data` можно оставить пустой.
3. Перетащите папку проекта на Netlify Drop.
4. Получите адрес вида `https://bamboo-abc123.netlify.app`.
5. В Firebase: **Authentication → Settings → Authorized domains → Add domain** → вставьте домен Netlify.
6. Этой ссылкой пользуются ученики.

Подойдёт и GitHub Pages, и любой другой статический хостинг.

## 7. Первый запуск

Откройте журнал в том браузере, где уже есть актуальные данные. Если Firestore пуст, `js/boot.js` один раз загрузит туда содержимое `localStorage`: задания, сдачи, комментарии, доступы. Дальше данные будут общими.

---

## Как это устроено

- Коллекция `bamboo_state`: один документ на каждый ключ журнала (`customHomework`, `submissions`, `comments`, `credentials`, `chat:s1` и т. д.).
- В документе поля `value` (сами данные) и `updatedAt` (время записи).
- `js/boot.js` при загрузке читает коллекцию, кладёт данные в `localStorage` и дальше слушает `onSnapshot` — изменения приходят в реальном времени, без перезагрузки.
- Сессия входа ученика остаётся только в его браузере и в Firebase не попадает.

## Бесплатный тариф

Тарифа Spark хватает с запасом: 50 000 чтений и 20 000 записей в день, 1 ГиБ хранилища. Для одного кружка это много.

## Если что-то не работает

| Сообщение | Что сделать |
|---|---|
| `Firebase: нет доступа к Firestore` | Опубликуйте правила из шага 5 и включите Anonymous вход. |
| `Firebase: включите анонимный вход` | Authentication → Sign-in method → Anonymous → Enable. |
| `auth/configuration-not-found` | Authentication ещё не включён: Build → Authentication → Get started → Anonymous → Enable. |
| `Firebase: создайте базу Firestore` | Build → Firestore Database → Create database (Production mode). |
| `Firebase: добавьте домен сайта` | Authentication → Settings → Authorized domains → добавьте домен. |
| `Firebase не ответил за 12 с` | Проверьте интернет; если сеть медленная, перезагрузите страницу. |
| Данные не появились | Откройте журнал в браузере, где есть актуальные данные, — он загрузит их в Firebase. |

Пароли по-прежнему лежат в `js/data.js` и видны в исходниках. Это демонстрационный доступ; для настоящей защиты нужны серверная проверка и хеширование.
