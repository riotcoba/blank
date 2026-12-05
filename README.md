<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <title>iPad Sandbox</title>
  <link rel="manifest" href="./manifest.json">
  <style>
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { margin: 0; padding: 20px; background: #121212; color: #e0e0e0; display: flex; flex-direction: column; height: 100vh; }
    h2 { margin: 0 0 10px 0; font-size: 18px; color: #fff; }
    .status { font-size: 12px; color: #4caf50; margin-bottom: 12px; }
    textarea {
      flex: 1; width: 100%; background: #1e1e1e; color: #d4d4d4;
      border: 1px solid #333; border-radius: 10px; padding: 14px;
      font-family: "SF Mono", Menlo, monospace; font-size: 14px;
      resize: none; outline: none; margin-bottom: 15px;
    }
    textarea:focus { border-color: #0a84ff; }
    .btn-group { display: flex; gap: 10px; flex-wrap: wrap; }
    button {
      flex: 1; min-width: 130px; padding: 14px; border: none; border-radius: 10px;
      font-size: 15px; font-weight: 600; cursor: pointer;
    }
    .btn-primary { background: #0a84ff; color: #fff; }
    .btn-secondary { background: #2c2c2e; color: #fff; }
    .btn-danger { background: #ff453a; color: #fff; }
    
    /* Модальное окно при повторном открытии */
    #modal-overlay {
      display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.85);
      align-items: center; justify-content: center; padding: 20px; z-index: 9999;
    }
    .modal {
      background: #1c1c1e; padding: 24px; border-radius: 16px;
      max-width: 400px; width: 100%; text-align: center; border: 1px solid #333;
    }
    .modal h3 { margin-top: 0; color: #fff; }
    .modal p { font-size: 14px; color: #aaa; margin-bottom: 20px; }
    .modal-buttons { display: flex; flex-direction: column; gap: 10px; }
  </style>
</head>
<body>

  <h2>Песочница iPadOS</h2>
  <div class="status" id="storage-status">Проверка хранилища...</div>
  
  <textarea id="code-input" placeholder="Вставьте сюда полный HTML/CSS/JS код..."></textarea>
  
  <div class="btn-group">
    <button class="btn-secondary" onclick="clearInput()">Очистить поле</button>
    <button class="btn-danger" onclick="hardResetEnvironment()">Сбросить всё</button>
    <button class="btn-primary" onclick="saveAndRun()">Сохранить и запустить</button>
  </div>

  <!-- Всплывающее окно выбора -->
  <div id="modal-overlay">
    <div class="modal">
      <h3>Найден сохраненный код</h3>
      <p>Запустить текущую версию или отредактировать/вставить новый код?</p>
      <div class="modal-buttons">
        <button class="btn-primary" id="btn-run-saved">Оставить и запустить</button>
        <button class="btn-secondary" id="btn-edit-new">Ввести / изменить код</button>
      </div>
    </div>
  </div>

  <script>
    const DB_NAME = 'SandboxDB';
    const STORE_NAME = 'codeStore';
    const CODE_KEY = 'savedAppCode';
    let cachedCode = '';

    // 1. Запрос постоянного хранилища
    async function initStoragePersistence() {
      const statusEl = document.getElementById('storage-status');
      if (navigator.storage && navigator.storage.persist) {
        const isPersisted = await navigator.storage.persist();
        statusEl.textContent = isPersisted 
          ? '● Хранилище защищено от очистки системой' 
          : '● Стандартное хранилище (добавьте на экран Домой для защиты)';
      } else {
        statusEl.textContent = '● Локальное хранилище готово';
      }
    }

    // 2. Работа с IndexedDB
    function openDB() {
      return new Promise((resolve, reject) => {
        const request = indexedDB.open(DB_NAME, 1);
        request.onupgradeneeded = (e) => {
          e.target.result.createObjectStore(STORE_NAME);
        };
        request.onsuccess = (e) => resolve(e.target.result);
        request.onerror = (e) => reject(e.target.error);
      });
    }

    async function saveCodeToDB(code) {
      const db = await openDB();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).put(code, CODE_KEY);
        tx.oncomplete = () => resolve();
        tx.onerror = (e) => reject(e.target.error);
      });
    }

    async function loadCodeFromDB() {
      const db = await openDB();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).get(CODE_KEY);
        req.onsuccess = () => resolve(req.result || '');
        req.onerror = (e) => reject(e.target.error);
      });
    }

    // 3. Полный сброс среды (абсолютно всё)
    async function hardResetEnvironment() {
      if (!confirm('ВНИМАНИЕ! Это действие удалит сохраненный код, все базы данных IndexedDB, localStorage и кэш приложения. Продолжить?')) {
        return;
      }

      try {
        // Очистка localStorage и sessionStorage
        localStorage.clear();
        sessionStorage.clear();

        // Удаление всех баз данных IndexedDB (включая сторонние, созданные запущенным кодом)
        if (indexedDB.databases) {
          const dbs = await indexedDB.databases();
          for (const db of dbs) {
            if (db.name) {
              await new Promise((resolve, reject) => {
                const req = indexedDB.deleteDatabase(db.name);
                req.onsuccess = () => resolve();
                req.onerror = () => reject();
                req.onblocked = () => resolve();
              });
            }
          }
        }

        // Очистка кэшей Service Worker
        if ('caches' in window) {
          const cacheKeys = await caches.keys();
          for (const key of cacheKeys) {
            await caches.delete(key);
          }
        }

        // Сброс Service Worker
        if ('serviceWorker' in navigator) {
          const registrations = await navigator.serviceWorker.getRegistrations();
          for (const reg of registrations) {
            await reg.unregister();
          }
        }

        alert('Среда успешно и полностью очищена!');
        window.location.reload();
      } catch (e) {
        alert('Ошибка при сбросе: ' + e.message);
      }
    }

    // 4. Запуск кода
    function executeCode(code) {
      if (!code.trim()) return alert('Поле кода пустое!');
      document.open();
      document.write(code);
      document.close();
    }

    async function saveAndRun() {
      const code = document.getElementById('code-input').value;
      if (!code.trim()) return alert('Вставьте код перед запуском!');
      await saveCodeToDB(code);
      executeCode(code);
    }

    function clearInput() {
      document.getElementById('code-input').value = '';
    }

    // 5. Инициализация при запуске
    window.addEventListener('DOMContentLoaded', async () => {
      await initStoragePersistence();

      if ('serviceWorker' in navigator) {
        navigator.serviceWorker.register('./sw.js').catch(console.error);
      }

      cachedCode = await loadCodeFromDB();
      if (cachedCode) {
        document.getElementById('code-input').value = cachedCode;
        document.getElementById('modal-overlay').style.display = 'flex';
      }
    });

    document.getElementById('btn-run-saved').addEventListener('click', () => {
      executeCode(cachedCode);
    });

    document.getElementById('btn-edit-new').addEventListener('click', () => {
      document.getElementById('modal-overlay').style.display = 'none';
    });
  </script>
</body>
</html>
