<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Склад и замесы</title>
  <link rel="manifest" href="./manifest.json" />
  <meta name="theme-color" content="#1e293b" />
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-2: #273549;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --ok: #22c55e;
      --warn: #f59e0b;
      --err: #ef4444;
      --border: #334155;
      --radius: 14px;
    }
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 16px;
    }
    .container { max-width: 860px; margin: 0 auto; }
    .hidden { display: none !important; }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      margin-bottom: 14px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.25);
    }
    .subcard {
      background: #0b1220;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      margin-top: 12px;
    }
    h1, h2, h3 { margin: 0 0 12px; }
    h1 { font-size: 22px; }
    h2 { font-size: 18px; }
    h3 { font-size: 15px; color: var(--accent); }
    .muted { color: var(--muted); font-size: 13px; }
    .row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 10px; }
    .between { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
    label { display: block; font-size: 13px; color: var(--muted); margin: 10px 0 5px; }
    input, select, textarea {
      width: 100%;
      padding: 11px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #0b1220;
      color: var(--text);
      font-size: 15px;
    }
    button {
      border: none;
      border-radius: 10px;
      padding: 11px 15px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      background: var(--accent);
      color: #082f49;
    }
    button.secondary { background: var(--card-2); color: var(--text); border: 1px solid var(--border); }
    button.danger { background: rgba(239,68,68,0.18); color: #fca5a5; border: 1px solid rgba(239,68,68,0.4); }
    button:disabled { opacity: 0.55; cursor: not-allowed; }
    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 12px;
      background: var(--card-2);
      border: 1px solid var(--border);
    }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--muted); }
    .dot.ok { background: var(--ok); }
    .dot.err { background: var(--err); }
    .dot.warn { background: var(--warn); }
    .alert {
      padding: 12px 14px;
      border-radius: 10px;
      margin-top: 12px;
      margin-bottom: 12px;
      font-size: 14px;
      line-height: 1.45;
      white-space: pre-wrap;
      word-break: break-word;
    }
    .alert.err { background: rgba(239,68,68,0.18); border: 1px solid rgba(239,68,68,0.55); color: #fecaca; }
    .alert.ok { background: rgba(34,197,94,0.15); border: 1px solid rgba(34,197,94,0.45); color: #bbf7d0; }
    .alert.info { background: rgba(56,189,248,0.12); border: 1px solid rgba(56,189,248,0.35); color: #bae6fd; }
    .tabs { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 6px; margin-bottom: 12px; }
    .tab {
      background: var(--card);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 9px 14px;
      border-radius: 10px;
      white-space: nowrap;
    }
    .tab.active { background: var(--accent); color: #082f49; border-color: var(--accent); }
    .table-wrap { width: 100%; overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 14px; }
    th, td { text-align: left; padding: 10px 8px; border-bottom: 1px solid var(--border); }
    th { color: var(--muted); font-weight: 600; font-size: 12px; }
    tr.low-row {
      background: rgba(239, 68, 68, 0.22);
      color: #fecaca;
    }
    tr.low-row td {
      border-bottom-color: rgba(239, 68, 68, 0.45);
    }
    .low-qty {
      color: #f87171;
      font-weight: 700;
    }
    .badge {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 12px;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
    }
    .badge.danger {
      background: rgba(239, 68, 68, 0.28);
      color: #fecaca;
      border-color: rgba(239, 68, 68, 0.65);
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- ЭКРАН ВХОДА -->
    <div id="loginScreen" class="card">
      <div class="between">
        <div>
          <h1>Склад и замесы</h1>
          <div class="muted">Вход в систему учёта</div>
        </div>
        <div class="status-pill">
          <span id="netDot" class="dot"></span>
          <span id="netText">ожидание</span>
        </div>
      </div>

      <form id="loginForm">
        <label for="loginInput">Логин</label>
        <input id="loginInput" type="text" autocomplete="username" placeholder="Введите логин" required />

        <label for="passwordInput">Пароль</label>
        <input id="passwordInput" type="password" autocomplete="current-password" placeholder="Введите пароль" required />

        <div class="row" style="margin-top: 14px;">
          <button id="loginBtn" type="submit" style="flex:1;">Войти</button>
          <button id="diagBtn" type="button" class="secondary">Проверить связь</button>
        </div>
      </form>

      <div id="loginAlert" class="alert hidden"></div>
      <div id="diagResult" class="alert info hidden"></div>
    </div>

    <!-- РАБОЧИЙ ЭКРАН -->
    <div id="appScreen" class="hidden">
      <div class="card">
        <h2 id="welcomeTitle" style="margin:0 0 4px;">Склад и замесы</h2>
        <div id="userRoleInfo" class="muted"></div>
      </div>

      <div id="appAlert" class="alert hidden"></div>

      <div class="tabs" id="tabsBar">
        <button class="tab active" data-tab="stock">Остатки</button>
        <button class="tab" data-tab="clinic">Клиника</button>
        <button class="tab" data-tab="income">Приход</button>
        <button class="tab" data-tab="batch">Замес</button>
        <button class="tab" data-tab="shipment">Отгрузка</button>
        <button class="tab" data-tab="builder">Позиции и рецепты</button>
        <button class="tab" data-tab="history">История</button>
        <button class="tab" data-tab="settings">Настройки</button>
      </div>

      <!-- ОСТАТКИ (СКЛАД) -->
      <div id="tab-stock" class="card">
        <h2>Текущие остатки на складе</h2>
        <div id="lowStockBanner" class="alert err hidden"></div>
        <div id="stockTableWrap" class="table-wrap muted">Загрузка данных...</div>
        <h3 id="rawStockHeading" style="margin-top:18px;">Сырьё и ингредиенты</h3>
        <div id="rawStockWrap" class="table-wrap muted">Загрузка сырья...</div>
      </div>

      <!-- КЛИНИКА -->
      <div id="tab-clinic" class="card hidden">
        <h2>Учёт позиций в Клинике (в штуках)</h2>
        <div class="muted">Отмечайте поступление или точное количество штук в клинике, а также выдачу/расход.</div>

        <div class="grid-2">
          <div class="subcard">
            <h3>Поступление в клинику (шт)</h3>
            <form id="clinicIncomeForm">
              <label for="clinicInItem">Позиция</label>
              <select id="clinicInItem" required></select>

              <label for="clinicInQty">Добавить количество (шт)</label>
              <input id="clinicInQty" type="number" step="1" min="1" required />

              <label for="clinicInNote">Комментарий (например: уже было в клинике / поступление)</label>
              <input id="clinicInNote" type="text" placeholder="Откуда поступило / примечание" />

              <button type="submit" style="margin-top:12px; width:100%;">Добавить в клинику (шт)</button>
            </form>
          </div>

          <div class="subcard">
            <h3>Установить точный остаток в клинике (шт)</h3>
            <form id="clinicSetForm">
              <label for="clinicSetItem">Позиция</label>
              <select id="clinicSetItem" required></select>

              <label for="clinicSetQty">Фактически в клинике сейчас (шт)</label>
              <input id="clinicSetQty" type="number" step="1" min="0" required />

              <label for="clinicSetNote">Комментарий</label>
              <input id="clinicSetNote" type="text" placeholder="Сверка / корректировка остатка" />

              <button type="submit" class="secondary" style="margin-top:12px; width:100%;">Сохранить остаток (шт)</button>
            </form>
          </div>
        </div>

        <div class="subcard">
          <h3>Расход / выдача в клинике (шт)</h3>
          <form id="clinicOutForm">
            <label for="clinicOutItem">Позиция в клинике</label>
            <select id="clinicOutItem" required></select>

            <label for="clinicOutQty">Списать количество (шт)</label>
            <input id="clinicOutQty" type="number" step="1" min="1" required />

            <label for="clinicOutNote">Комментарий / причина</label>
            <input id="clinicOutNote" type="text" placeholder="Выдача / списание в клинике" />

            <button type="submit" class="secondary" style="margin-top:12px; width:100%;">Списать из клиники (шт)</button>
          </form>
        </div>

        <h3 style="margin-top:18px;">Сейчас в клинике (шт)</h3>
        <div id="clinicTableWrap" class="table-wrap muted">Загрузка...</div>
      </div>

      <!-- ПРИХОД НА СКЛАД -->
      <div id="tab-income" class="card hidden">
        <h2>Приход на склад</h2>
        <form id="incomeForm">
          <div id="incomeTargetWrap">
            <label for="incomeTargetType">Куда добавляем приход</label>
            <select id="incomeTargetType">
              <option value="catalog">Позиция (шт)</option>
              <option value="raw">Ингредиент / сырьё</option>
            </select>
          </div>

          <label for="incomeItem">Позиция</label>
          <select id="incomeItem" required></select>

          <label for="incomeQty">Количество (шт)</label>
          <input id="incomeQty" type="number" step="1" min="1" required />

          <label for="incomeNote">Комментарий / откуда пришло</label>
          <input id="incomeNote" type="text" placeholder="Поставщик / партия / откуда пришло" />

          <button type="submit" style="margin-top:14px; width:100%;">Провести приход</button>
        </form>
      </div>

      <!-- ЗАМЕС -->
      <div id="tab-batch" class="card hidden">
        <h2>Замес по рецепту</h2>
        <form id="batchForm">
          <label for="batchRecipe">Рецепт</label>
          <select id="batchRecipe" required></select>

          <div id="recipePreviewBox" class="subcard muted">Выберите рецепт, чтобы увидеть состав и граммовки.</div>

          <label for="batchOutputCatalog">Какую позицию пополнить на складе при замесе (необязательно)</label>
          <select id="batchOutputCatalog"></select>

          <label for="batchCount">Количество замесов / выход (шт)</label>
          <input id="batchCount" type="number" step="1" min="1" value="1" required />

          <label for="batchNote">Комментарий</label>
          <input id="batchNote" type="text" placeholder="Смена / примечание" />

          <button type="submit" style="margin-top:14px; width:100%;">Выполнить замес</button>
        </form>
      </div>

      <!-- ОТГРУЗКА СО СКЛАДА -->
      <div id="tab-shipment" class="card hidden">
        <h2>Отгрузка со склада (в штуках)</h2>
        <form id="shipmentForm">
          <label for="shipItem">Позиция на складе</label>
          <select id="shipItem" required></select>

          <label for="shipDestination">Куда отгружено</label>
          <select id="shipDestination">
            <option value="clinic">В клинику (автоматически добавится в остаток клиники)</option>
            <option value="external">Внешняя отгрузка / списание со склада</option>
          </select>

          <label for="shipQty">Количество (шт)</label>
          <input id="shipQty" type="number" step="1" min="1" required />

          <label for="shipNote">Куда именно / получатель / комментарий</label>
          <input id="shipNote" type="text" placeholder="Например: в клинику / заказ / клиент" />

          <button type="submit" style="margin-top:14px; width:100%;">Провести отгрузку (шт)</button>
        </form>
      </div>

      <!-- ПОЗИЦИИ И РЕЦЕПТЫ -->
      <div id="tab-builder" class="card hidden">
        <h2>Позиции, ингредиенты и рецепты</h2>
        <div class="muted">Добавление новых позиций (в шт), сырья, рецептов и граммовок.</div>

        <div class="grid-2">
          <div class="subcard">
            <h3>1. Новая позиция (шт)</h3>
            <form id="newCatalogForm">
              <label for="catName">Название позиции</label>
              <input id="catName" type="text" placeholder="Например: Advance" required />

              <div class="row">
                <div style="flex:1;">
                  <label for="catStock">Нач. остаток на складе (шт)</label>
                  <input id="catStock" type="number" step="1" min="0" value="0" />
                </div>
                <div style="flex:1;">
                  <label for="catMin">Мин. порог на складе (шт)</label>
                  <input id="catMin" type="number" step="1" min="0" value="0" />
                </div>
              </div>

              <button type="submit" style="margin-top:12px; width:100%;">Добавить позицию</button>
            </form>
          </div>

          <div class="subcard">
            <h3>2. Новый ингредиент / сырьё</h3>
            <form id="newRawForm">
              <label for="rawName">Название ингредиента (трава, масло, основа)</label>
              <input id="rawName" type="text" placeholder="Например: Мёд горный / Матча" required />

              <div class="row">
                <div style="flex:1;">
                  <label for="rawQty">Начальный остаток</label>
                  <input id="rawQty" type="number" step="0.01" min="0" value="0" required />
                </div>
                <div style="flex:1;">
                  <label for="rawUnit">Ед. изм.</label>
                  <select id="rawUnit">
                    <option value="gr">gr</option>
                    <option value="ml">ml</option>
                    <option value="шт">шт</option>
                  </select>
                </div>
              </div>

              <label for="rawMin">Мин. порог остатка</label>
              <input id="rawMin" type="number" step="0.01" min="0" value="0" />

              <button type="submit" style="margin-top:12px; width:100%;">Добавить ингредиент</button>
            </form>
          </div>
        </div>

        <div class="subcard">
          <h3>3. Новый рецепт</h3>
          <form id="newRecipeForm">
            <label for="recName">Название рецепта</label>
            <input id="recName" type="text" placeholder="Например: Замес Advance" required />

            <label for="recNotes">Примечание / технология</label>
            <input id="recNotes" type="text" placeholder="Кратко как делать замес" />

            <button type="submit" style="margin-top:12px;">Создать рецепт</button>
          </form>
        </div>

        <div class="subcard">
          <h3>4. Добавить ингредиент и граммовку в рецепт</h3>
          <form id="addRecipeItemForm">
            <label for="riRecipe">Выберите рецепт</label>
            <select id="riRecipe" required></select>

            <label for="riIngredient">Ингредиент со склада</label>
            <select id="riIngredient" required></select>

            <div class="row">
              <div style="flex:1;">
                <label for="riAmount">Граммовка / количество на 1 замес</label>
                <input id="riAmount" type="number" step="0.01" min="0.01" required />
              </div>
              <div style="flex:1;">
                <label for="riUnit">Ед. изм.</label>
                <select id="riUnit">
                  <option value="gr">gr</option>
                  <option value="ml">ml</option>
                  <option value="шт">шт</option>
                </select>
              </div>
            </div>

            <button type="submit" style="margin-top:12px; width:100%;">Сохранить граммовку в рецепт</button>
          </form>

          <div id="recipesListWrap" style="margin-top:14px;"></div>
        </div>
      </div>

      <!-- ИСТОРИЯ -->
      <div id="tab-history" class="card hidden">
        <h2>Последние операции</h2>
        <div id="historyWrap" class="table-wrap muted">Нет данных</div>
      </div>

      <!-- НАСТРОЙКИ -->
      <div id="tab-settings" class="card hidden">
        <h2>Настройки и аккаунт</h2>

        <div class="subcard">
          <h3>Действия с сессией</h3>
          <div class="muted" id="settingsUserSummary" style="margin-bottom:12px;"></div>
          <div class="row">
            <button id="refreshBtn" type="button" class="secondary">Обновить данные</button>
            <button id="logoutBtn" type="button" class="danger">Выйти из аккаунта</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const SUPABASE_URL = "https://gttzbijgmanuciqrlzjz.supabase.co";
    const SUPABASE_KEY = "sb_publishable_LJn5Cof_IIIZJAHHR_NHrQ_zkn_UZr3";
    const SESSION_KEY = "sklad_zamesy_session_v8";

    let currentUser = null;
    let catalogCache = [];
    let rawCache = [];
    let recipesCache = [];
    let recipeItemsCache = [];
    let hasClinicColumn = true;

    const $ = (id) => document.getElementById(id);

    function setNetStatus(state, text) {
      $("netDot").className = "dot " + (state || "");
      $("netText").textContent = text;
    }

    function showAlert(elId, type, msg) {
      const el = $(elId);
      el.className = "alert " + type;
      el.textContent = msg;
      el.classList.remove("hidden");
    }

    function hideAlert(elId) {
      $(elId).classList.add("hidden");
    }

    async function sbFetch(path, options = {}) {
      const url = SUPABASE_URL.replace(/\/+$/, "") + path;
      const headers = Object.assign({
        "apikey": SUPABASE_KEY,
        "Authorization": "Bearer " + SUPABASE_KEY,
        "Content-Type": "application/json",
        "Accept": "application/json"
      }, options.headers || {});

      const resp = await fetch(url, {
        method: options.method || "GET",
        headers,
        body: options.body ? JSON.stringify(options.body) : undefined,
        cache: "no-store"
      });

      const rawText = await resp.text();
      let data = null;
      try { data = rawText ? JSON.parse(rawText) : null; } catch (_) { data = rawText; }

      if (!resp.ok) {
        setNetStatus("warn", "БД " + resp.status);
        const detail = (data && (data.message || data.details || data.hint))
          ? [data.message, data.details, data.hint].filter(Boolean).join(" | ")
          : (typeof data === "string" ? data.slice(0, 250) : "Ошибка ответа БД");
        throw new Error(`HTTP ${resp.status}: ${detail}`);
      }

      setNetStatus("ok", "онлайн");
      return data;
    }

    async function sbRpc(fnName, params = {}) {
      return sbFetch("/rest/v1/rpc/" + fnName, {
        method: "POST",
        body: params
      });
    }

    function getUniqueCatalogItems() {
      const map = new Map();
      for (const it of catalogCache) {
        const key = String(it.product_name || "").trim().toLowerCase();
        if (!key) continue;
        const qty = Number(it.stock ?? 0);
        const cQty = Number(it.clinic_stock ?? 0);
        const min = Number(it.min_threshold ?? 0);

        if (!map.has(key)) {
          map.set(key, {
            id: it.id,
            ids: [it.id],
            product_name: String(it.product_name || "").trim(),
            stock: qty,
            clinic_stock: cQty,
            min_threshold: min
          });
        } else {
          const entry = map.get(key);
          entry.ids.push(it.id);
          entry.stock += qty;
          entry.clinic_stock += cQty;
          if (min > 0) {
            entry.min_threshold = entry.min_threshold > 0 ? Math.min(entry.min_threshold, min) : min;
          }
        }
      }
      return Array.from(map.values()).sort((a, b) => a.product_name.localeCompare(b.product_name, "ru"));
    }

    function getUniqueRawItems() {
      const map = new Map();
      for (const r of rawCache) {
        const key = String(r.name || "").trim().toLowerCase();
        if (!key) continue;
        const qty = Number(r.quantity ?? 0);
        const min = Number(r.min_threshold ?? 0);
        if (!map.has(key)) {
          map.set(key, {
            id: r.id,
            name: String(r.name || "").trim(),
            quantity: qty,
            unit: r.unit || "",
            min_threshold: min
          });
        } else {
          const entry = map.get(key);
          entry.quantity += qty;
          if (min > 0) {
            entry.min_threshold = entry.min_threshold > 0 ? Math.min(entry.min_threshold, min) : min;
          }
        }
      }
      return Array.from(map.values()).sort((a, b) => a.name.localeCompare(b.name, "ru"));
    }

    $("diagBtn").addEventListener("click", async () => {
      const box = $("diagResult");
      box.classList.remove("hidden");
      box.textContent = "Проверяю связь с базой...";
      try {
        await sbFetch("/rest/v1/catalog_items?select=id&limit=1");
        box.textContent = "Связь с Supabase есть, таблица catalog_items доступна.";
      } catch (e) {
        box.textContent = "Ошибка проверки: " + (e.message || e);
      }
    });

    $("loginForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      hideAlert("loginAlert");
      const login = $("loginInput").value.trim();
      const password = $("passwordInput").value;
      if (!login || !password) return;

      const btn = $("loginBtn");
      btn.disabled = true;
      btn.textContent = "Вход...";

      try {
        const res = await sbRpc("verify_user_login", {
          p_login: login,
          p_password: password
        });
        const row = Array.isArray(res) ? res[0] : res;
        if (!row || !row.id) {
          throw new Error("Неверный логин или пароль.");
        }

        currentUser = {
          id: row.id,
          login: row.login || login,
          role: row.role || "clinic",
          display_name: row.display_name || row.login || login
        };
        try { localStorage.setItem(SESSION_KEY, JSON.stringify(currentUser)); } catch (_) {}
        enterApp();
      } catch (err) {
        showAlert("loginAlert", "err", "Не удалось войти: " + (err.message || err));
      } finally {
        btn.disabled = false;
        btn.textContent = "Войти";
      }
    });

    // Три роли: owner (владелец), stock (кладовщик), clinic (работник/администратор клиники)
    function getRoleGroup() {
      const r = String((currentUser && currentUser.role) || "").toLowerCase();
      const l = String((currentUser && currentUser.login) || "").toLowerCase();
      if (l.includes("owner") || r.includes("owner") || r.includes("admin") || r.includes("владел")) return "owner";
      if (l.includes("clinic") || l.includes("klinik") || r.includes("clinic") || r.includes("клиник")) return "clinic";
      if (l.includes("klad") || l.includes("stock") || l.includes("sklad") || r.includes("klad") || r.includes("stock") || r.includes("кладов")) return "stock";
      return "owner";
    }

    function applyRoleTabs() {
      const group = getRoleGroup();
      // Кладовщик: только остатки, приход, отгрузка, настройки (без замесов и рецептов)
      const allowedByGroup = {
        owner: ["stock", "clinic", "income", "batch", "shipment", "builder", "history", "settings"],
        stock: ["stock", "income", "shipment", "settings"],
        clinic: ["clinic", "settings"]
      };
      const allowed = allowedByGroup[group] || allowedByGroup.owner;

      const isStockOnly = group === "stock";
      $("rawStockHeading").classList.toggle("hidden", isStockOnly);
      $("rawStockWrap").classList.toggle("hidden", isStockOnly);
      $("incomeTargetWrap").classList.toggle("hidden", isStockOnly);
      if (isStockOnly) {
        $("incomeTargetType").value = "catalog";
      }

      let firstVisible = null;
      document.querySelectorAll(".tab").forEach((btn) => {
        const t = btn.dataset.tab;
        const show = allowed.includes(t);
        btn.classList.toggle("hidden", !show);
        if (show && !firstVisible) firstVisible = t;
      });

      switchTab(firstVisible || (group === "clinic" ? "clinic" : "stock"));
    }

    function switchTab(target) {
      document.querySelectorAll(".tab").forEach((t) => {
        t.classList.toggle("active", t.dataset.tab === target);
      });
      ["stock", "clinic", "income", "batch", "shipment", "builder", "history", "settings"].forEach((name) => {
        $("tab-" + name).classList.toggle("hidden", name !== target);
      });
    }

    document.querySelectorAll(".tab").forEach((btn) => {
      btn.addEventListener("click", () => switchTab(btn.dataset.tab));
    });

    function enterApp() {
      $("loginScreen").classList.add("hidden");
      $("appScreen").classList.remove("hidden");
      const group = getRoleGroup();
      const groupLabel = group === "owner" ? "Владелец (полный доступ)"
        : group === "clinic" ? "Клиника (учёт позиций в штуках)"
        : "Кладовщик (остатки, приход и отгрузки склада)";
      $("welcomeTitle").textContent = "Склад и замесы — " + currentUser.display_name;
      $("userRoleInfo").textContent = `Логин: ${currentUser.login} • ${groupLabel}`;
      $("settingsUserSummary").textContent = `Пользователь: ${currentUser.display_name} (${currentUser.login}), роль: ${currentUser.role}`;
      applyRoleTabs();
      loadAllData();
    }

    $("logoutBtn").addEventListener("click", () => {
      currentUser = null;
      try { localStorage.removeItem(SESSION_KEY); } catch (_) {}
      $("appScreen").classList.add("hidden");
      $("loginScreen").classList.remove("hidden");
      hideAlert("loginAlert");
    });

    async function loadAllData() {
      hideAlert("appAlert");
      try {
        const [cat, raw, recs, recItems, movs] = await Promise.all([
          sbFetch("/rest/v1/catalog_items?select=*&order=product_name.asc").catch(() => []),
          sbFetch("/rest/v1/stock_items?select=*&order=name.asc").catch(() => []),
          sbFetch("/rest/v1/recipes?select=*&order=name.asc").catch(() => []),
          sbFetch("/rest/v1/recipe_items?select=*").catch(() => []),
          sbFetch("/rest/v1/stock_movements?select=*&order=created_at.desc&limit=40").catch(() => [])
        ]);

        catalogCache = Array.isArray(cat) ? cat : [];
        rawCache = Array.isArray(raw) ? raw : [];
        recipesCache = Array.isArray(recs) ? recs : [];
        recipeItemsCache = Array.isArray(recItems) ? recItems : [];

        hasClinicColumn = !(catalogCache.length > 0 && !("clinic_stock" in catalogCache[0]));

        renderStock();
        renderClinicTable();
        renderRawStock();
        renderSelects();
        renderRecipePreview();
        renderRecipesBuilderList();
        renderHistory(Array.isArray(movs) ? movs : []);
      } catch (err) {
        showAlert("appAlert", "err", "Ошибка загрузки: " + (err.message || err));
      }
    }

    function formatCount(val) {
      const num = Number(val ?? 0);
      return Number.isInteger(num) ? String(num) : num.toFixed(2);
    }

    function renderStock() {
      const wrap = $("stockTableWrap");
      const banner = $("lowStockBanner");
      const items = getUniqueCatalogItems();
      if (!items.length) {
        wrap.innerHTML = '<div class="muted">Позиций пока нет.</div>';
        banner.classList.add("hidden");
        return;
      }

      const lowItems = [];
      let html = "<table><thead><tr><th>Позиция</th><th>Количество (шт)</th><th>Где находится</th></tr></thead><tbody>";
      for (const it of items) {
        const qty = Number(it.stock ?? 0);
        const min = Number(it.min_threshold ?? 0);
        const isLow = min > 0 && qty <= min;
        if (isLow) lowItems.push(`${it.product_name} — ${formatCount(qty)} шт (порог ${formatCount(min)} шт)`);

        html += `<tr class="${isLow ? "low-row" : ""}">
          <td><b>${escapeHtml(it.product_name)}</b> ${isLow ? '<span class="badge danger">Заканчивается</span>' : ""}</td>
          <td class="${isLow ? "low-qty" : ""}"><b>${formatCount(qty)}</b> шт</td>
          <td><span class="badge">Склад</span></td>
        </tr>`;
      }
      html += "</tbody></table>";
      wrap.innerHTML = html;

      if (lowItems.length) {
        banner.classList.remove("hidden");
        banner.textContent = "Заканчиваются позиции: " + lowItems.join(", ");
      } else {
        banner.classList.add("hidden");
      }
    }

    function renderClinicTable() {
      const wrap = $("clinicTableWrap");
      if (!hasClinicColumn) {
        wrap.innerHTML = '<div class="alert info">Чтобы сохранять остаток клиники, выполните в Supabase SQL Editor команду: ALTER TABLE public.catalog_items ADD COLUMN IF NOT EXISTS clinic_stock numeric DEFAULT 0;</div>';
        return;
      }
      const items = getUniqueCatalogItems();
      const inClinic = items.filter((it) => Number(it.clinic_stock || 0) > 0);
      if (!inClinic.length) {
        wrap.innerHTML = '<div class="muted">В клинике пока 0 шт. Отметьте поступление или укажите количество выше.</div>';
        return;
      }
      let html = "<table><thead><tr><th>Позиция</th><th>Количество (шт)</th><th>Где находится</th></tr></thead><tbody>";
      for (const it of inClinic) {
        html += `<tr>
          <td><b>${escapeHtml(it.product_name)}</b></td>
          <td><b>${formatCount(it.clinic_stock)}</b> шт</td>
          <td><span class="badge">Клиника</span></td>
        </tr>`;
      }
      html += "</tbody></table>";
      wrap.innerHTML = html;
    }

    function renderRawStock() {
      const wrap = $("rawStockWrap");
      const raws = getUniqueRawItems();
      if (!raws.length) {
        wrap.innerHTML = '<div class="muted">Ингредиенты ещё не добавлены. Их можно создать во вкладке «Позиции и рецепты».</div>';
        return;
      }
      let html = "<table><thead><tr><th>Ингредиент</th><th>Остаток</th><th>Мин. порог</th></tr></thead><tbody>";
      for (const r of raws) {
        const q = Number(r.quantity ?? 0);
        const m = Number(r.min_threshold ?? 0);
        const isLow = m > 0 && q <= m;
        html += `<tr class="${isLow ? "low-row" : ""}">
          <td><b>${escapeHtml(r.name)}</b> ${isLow ? '<span class="badge danger">Заканчивается</span>' : ""}</td>
          <td class="${isLow ? "low-qty" : ""}"><b>${q.toFixed(2)}</b> ${escapeHtml(r.unit)}</td>
          <td class="muted">${m.toFixed(2)} ${escapeHtml(r.unit)}</td>
        </tr>`;
      }
      html += "</tbody></table>";
      wrap.innerHTML = html;
    }

    function populateIncomeSelect() {
      const type = getRoleGroup() === "stock" ? "catalog" : $("incomeTargetType").value;
      const raws = getUniqueRawItems();
      const items = getUniqueCatalogItems();
      if (type === "raw") {
        $("incomeItem").innerHTML = raws.length
          ? raws.map((r) => `<option value="${escapeHtml(r.id)}">${escapeHtml(r.name)} — ${Number(r.quantity ?? 0).toFixed(2)} ${escapeHtml(r.unit)}</option>`).join("")
          : '<option value="">Нет ингредиентов</option>';
      } else {
        $("incomeItem").innerHTML = items.length
          ? items.map((it) => `<option value="${escapeHtml(it.id)}">${escapeHtml(it.product_name)} — ${formatCount(it.stock)} шт</option>`).join("")
          : '<option value="">Нет позиций</option>';
      }
    }

    $("incomeTargetType").addEventListener("change", populateIncomeSelect);

    function renderSelects() {
      populateIncomeSelect();
      const items = getUniqueCatalogItems();
      const raws = getUniqueRawItems();

      const stockOptions = items.length
        ? items.map((it) => `<option value="${escapeHtml(it.id)}">${escapeHtml(it.product_name)} — склад: ${formatCount(it.stock)} шт</option>`).join("")
        : '<option value="">Нет позиций</option>';

      const clinicOptions = items.length
        ? items.map((it) => `<option value="${escapeHtml(it.id)}">${escapeHtml(it.product_name)} — в клинике: ${formatCount(it.clinic_stock)} шт</option>`).join("")
        : '<option value="">Нет позиций</option>';

      $("shipItem").innerHTML = stockOptions;
      $("clinicInItem").innerHTML = clinicOptions;
      $("clinicSetItem").innerHTML = clinicOptions;
      $("clinicOutItem").innerHTML = clinicOptions;

      $("batchRecipe").innerHTML = recipesCache.length
        ? recipesCache.map((r) => `<option value="${escapeHtml(r.id)}">${escapeHtml(r.name)}</option>`).join("")
        : '<option value="">Нет рецептов — создайте во вкладке «Позиции и рецепты»</option>';

      $("batchOutputCatalog").innerHTML = '<option value="">— Не пополнять склад автоматически —</option>' +
        items.map((it) => `<option value="${escapeHtml(it.id)}">${escapeHtml(it.product_name)}</option>`).join("");

      $("riRecipe").innerHTML = recipesCache.length
        ? recipesCache.map((r) => `<option value="${escapeHtml(r.id)}">${escapeHtml(r.name)}</option>`).join("")
        : '<option value="">Сначала создайте рецепт выше</option>';

      $("riIngredient").innerHTML = raws.length
        ? raws.map((r) => `<option value="${escapeHtml(r.id)}">${escapeHtml(r.name)} (${escapeHtml(r.unit)})</option>`).join("")
        : '<option value="">Сначала добавьте ингредиент выше</option>';
    }

    function renderRecipePreview() {
      const box = $("recipePreviewBox");
      const recId = $("batchRecipe").value;
      const mult = Math.max(0, Number($("batchCount").value) || 1);
      if (!recId) {
        box.textContent = "Выберите рецепт, чтобы увидеть состав и граммовки.";
        return;
      }
      const rec = recipesCache.find((r) => String(r.id) === String(recId));
      const lines = recipeItemsCache.filter((ri) => String(ri.recipe_id) === String(recId));
      if (!lines.length) {
        box.innerHTML = `<b>${escapeHtml(rec ? rec.name : "")}</b><div class="muted" style="margin-top:4px;">Граммовки ещё не добавлены. Добавьте их во вкладке «Позиции и рецепты».</div>`;
        return;
      }
      const itemsHtml = lines.map((ri) => {
        const ing = rawCache.find((x) => String(x.id) === String(ri.stock_item_id));
        const need = (Number(ri.amount || 0) * mult).toFixed(2);
        const avail = ing ? Number(ing.quantity || 0).toFixed(2) : "0.00";
        return `<li>${escapeHtml(ing ? ing.name : ri.stock_item_id)}: <b>${need}</b> ${escapeHtml(ri.unit || (ing && ing.unit) || "")} <span class="muted">(на складе: ${avail})</span></li>`;
      }).join("");
      box.innerHTML = `<b>Состав на ${mult} замес(а):</b><ul style="margin:6px 0 0 18px; padding:0;">${itemsHtml}</ul>`;
    }

    $("batchRecipe").addEventListener("change", renderRecipePreview);
    $("batchCount").addEventListener("input", renderRecipePreview);

    function renderRecipesBuilderList() {
      const wrap = $("recipesListWrap");
      if (!recipesCache.length) {
        wrap.innerHTML = '<div class="muted">Рецептов пока нет.</div>';
        return;
      }
      wrap.innerHTML = recipesCache.map((rec) => {
        const lines = recipeItemsCache.filter((ri) => String(ri.recipe_id) === String(rec.id));
        const ingText = lines.length
          ? lines.map((ri) => {
              const ing = rawCache.find((x) => String(x.id) === String(ri.stock_item_id));
              return `${ing ? ing.name : "ингредиент"} — ${Number(ri.amount || 0)} ${ri.unit || (ing && ing.unit) || ""}`;
            }).join(", ")
          : "ингредиенты пока не указаны";
        return `<div class="subcard" style="margin-top:8px;">
          <b>${escapeHtml(rec.name)}</b> ${rec.notes ? `<span class="muted">— ${escapeHtml(rec.notes)}</span>` : ""}
          <div class="muted" style="margin-top:4px;">Состав: ${escapeHtml(ingText)}</div>
        </div>`;
      }).join("");
    }

    function renderHistory(rows) {
      const wrap = $("historyWrap");
      if (!rows.length) {
        wrap.innerHTML = '<div class="muted">Операций пока нет.</div>';
        return;
      }
      let html = "<table><thead><tr><th>Тип</th><th>Кол-во (шт)</th><th>Кто</th><th>Комментарий</th></tr></thead><tbody>";
      for (const r of rows) {
        html += `<tr>
          <td><b>${escapeHtml(r.movement_type || "")}</b></td>
          <td>${escapeHtml(String(r.quantity ?? ""))}</td>
          <td class="muted">${escapeHtml(r.actor_login || "")}</td>
          <td>${escapeHtml(r.note || r.ingredients_used || "")}</td>
        </tr>`;
      }
      html += "</tbody></table>";
      wrap.innerHTML = html;
    }

    // Клиника: добавить поступление (шт)
    $("clinicIncomeForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const id = $("clinicInItem").value;
        const qty = Number($("clinicInQty").value);
        const note = $("clinicInNote").value.trim();
        const item = catalogCache.find((c) => String(c.id) === String(id));
        if (!item || qty <= 0) return;

        const nextClinic = Number(item.clinic_stock || 0) + qty;
        await sbFetch(`/rest/v1/catalog_items?id=eq.${encodeURIComponent(id)}`, {
          method: "PATCH",
          body: { clinic_stock: nextClinic, updated_at: new Date().toISOString() }
        });

        await sbFetch("/rest/v1/stock_movements", {
          method: "POST",
          body: {
            movement_type: "clinic_income",
            actor_login: currentUser.login,
            actor_role: currentUser.role,
            catalog_item_id: id,
            quantity: qty,
            note: note || "Поступление в клинику (шт)"
          }
        });

        $("clinicInQty").value = "";
        $("clinicInNote").value = "";
        showAlert("appAlert", "ok", `В клинику добавлено ${formatCount(qty)} шт.`);
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Ошибка прихода в клинику: " + (err.message || err));
      }
    });

    // Клиника: задать фактический остаток (шт)
    $("clinicSetForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const id = $("clinicSetItem").value;
        const nextClinic = Number($("clinicSetQty").value);
        const note = $("clinicSetNote").value.trim();
        const item = catalogCache.find((c) => String(c.id) === String(id));
        if (!item || nextClinic < 0) return;

        const prevClinic = Number(item.clinic_stock || 0);
        const diff = nextClinic - prevClinic;

        await sbFetch(`/rest/v1/catalog_items?id=eq.${encodeURIComponent(id)}`, {
          method: "PATCH",
          body: { clinic_stock: nextClinic, updated_at: new Date().toISOString() }
        });

        await sbFetch("/rest/v1/stock_movements", {
          method: "POST",
          body: {
            movement_type: "clinic_set",
            actor_login: currentUser.login,
            actor_role: currentUser.role,
            catalog_item_id: id,
            quantity: diff,
            note: note || `Установлен остаток в клинике: ${formatCount(nextClinic)} шт`
          }
        });

        $("clinicSetQty").value = "";
        $("clinicSetNote").value = "";
        showAlert("appAlert", "ok", `Остаток в клинике обновлён: ${formatCount(nextClinic)} шт.`);
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Ошибка обновления остатка клиники: " + (err.message || err));
      }
    });

    // Клиника: расход / выдача (шт)
    $("clinicOutForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const id = $("clinicOutItem").value;
        const qty = Number($("clinicOutQty").value);
        const note = $("clinicOutNote").value.trim();
        const item = catalogCache.find((c) => String(c.id) === String(id));
        if (!item || qty <= 0) return;

        const nextClinic = Math.max(0, Number(item.clinic_stock || 0) - qty);
        await sbFetch(`/rest/v1/catalog_items?id=eq.${encodeURIComponent(id)}`, {
          method: "PATCH",
          body: { clinic_stock: nextClinic, updated_at: new Date().toISOString() }
        });

        await sbFetch("/rest/v1/stock_movements", {
          method: "POST",
          body: {
            movement_type: "clinic_out",
            actor_login: currentUser.login,
            actor_role: currentUser.role,
            catalog_item_id: id,
            quantity: qty,
            note: note || "Расход в клинике (шт)"
          }
        });

        $("clinicOutQty").value = "";
        $("clinicOutNote").value = "";
        showAlert("appAlert", "ok", `Списано из клиники: ${formatCount(qty)} шт.`);
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Ошибка расхода в клинике: " + (err.message || err));
      }
    });

    // Приход на склад
    $("incomeForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const type = getRoleGroup() === "stock" ? "catalog" : $("incomeTargetType").value;
        const id = $("incomeItem").value;
        const qty = Number($("incomeQty").value);
        const note = $("incomeNote").value.trim();
        if (!id || qty <= 0) return;

        if (type === "raw") {
          const item = rawCache.find((x) => String(x.id) === String(id));
          const nextQty = Number(item.quantity || 0) + qty;
          await sbFetch(`/rest/v1/stock_items?id=eq.${encodeURIComponent(id)}`, {
            method: "PATCH",
            body: { quantity: nextQty, updated_at: new Date().toISOString() }
          });
          await sbFetch("/rest/v1/stock_movements", {
            method: "POST",
            body: {
              movement_type: "income_raw",
              actor_login: currentUser.login,
              actor_role: currentUser.role,
              quantity: qty,
              ingredients_used: `${item.name} (+${qty} ${item.unit || ""})`,
              note
            }
          });
        } else {
          const item = catalogCache.find((x) => String(x.id) === String(id));
          const nextStock = Number(item.stock || 0) + qty;
          await sbFetch(`/rest/v1/catalog_items?id=eq.${encodeURIComponent(id)}`, {
            method: "PATCH",
            body: { stock: nextStock, updated_at: new Date().toISOString() }
          });
          await sbFetch("/rest/v1/stock_movements", {
            method: "POST",
            body: {
              movement_type: "income",
              actor_login: currentUser.login,
              actor_role: currentUser.role,
              catalog_item_id: id,
              quantity: qty,
              note
            }
          });
        }

        $("incomeQty").value = "";
        $("incomeNote").value = "";
        showAlert("appAlert", "ok", `Приход на склад (${formatCount(qty)} шт) успешно проведён.`);
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Ошибка прихода: " + (err.message || err));
      }
    });

    // Замес
    $("batchForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const recId = $("batchRecipe").value;
        const mult = Number($("batchCount").value);
        const outCatId = $("batchOutputCatalog").value;
        const note = $("batchNote").value.trim();
        if (!recId || mult <= 0) return;

        const rec = recipesCache.find((r) => String(r.id) === String(recId));
        const lines = recipeItemsCache.filter((ri) => String(ri.recipe_id) === String(recId));
        const usedSummary = [];

        for (const ri of lines) {
          const ing = rawCache.find((x) => String(x.id) === String(ri.stock_item_id));
          const need = Number(ri.amount || 0) * mult;
          if (ing) {
            const nextQty = Number(ing.quantity || 0) - need;
            await sbFetch(`/rest/v1/stock_items?id=eq.${encodeURIComponent(ing.id)}`, {
              method: "PATCH",
              body: { quantity: nextQty, updated_at: new Date().toISOString() }
            });
            usedSummary.push(`${ing.name}: -${need.toFixed(2)} ${ri.unit || ing.unit || ""}`);
          }
        }

        if (outCatId) {
          const catItem = catalogCache.find((c) => String(c.id) === String(outCatId));
          if (catItem) {
            const nextStock = Number(catItem.stock || 0) + mult;
            await sbFetch(`/rest/v1/catalog_items?id=eq.${encodeURIComponent(catItem.id)}`, {
              method: "PATCH",
              body: { stock: nextStock, updated_at: new Date().toISOString() }
            });
          }
        }

        await sbFetch("/rest/v1/stock_movements", {
          method: "POST",
          body: {
            movement_type: "batch",
            actor_login: currentUser.login,
            actor_role: currentUser.role,
            catalog_item_id: outCatId || null,
            quantity: mult,
            ingredients_used: `Рецепт «${rec ? rec.name : ""}»: ${usedSummary.join("; ")}`,
            note
          }
        });

        $("batchNote").value = "";
        showAlert("appAlert", "ok", "Замес выполнен и записан в историю.");
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Ошибка замеса: " + (err.message || err));
      }
    });

    // Отгрузка со склада (в клинику с автодобавлением в клинику или внешняя)
    $("shipmentForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const id = $("shipItem").value;
        const dest = $("shipDestination").value;
        const qty = Number($("shipQty").value);
        const note = $("shipNote").value.trim();
        const item = catalogCache.find((c) => String(c.id) === String(id));
        if (!item || qty <= 0) return;

        const nextStock = Number(item.stock || 0) - qty;
        const patchBody = { stock: nextStock, updated_at: new Date().toISOString() };
        if (dest === "clinic") {
          patchBody.clinic_stock = Number(item.clinic_stock || 0) + qty;
        }

        await sbFetch(`/rest/v1/catalog_items?id=eq.${encodeURIComponent(id)}`, {
          method: "PATCH",
          body: patchBody
        });

        await sbFetch("/rest/v1/stock_movements", {
          method: "POST",
          body: {
            movement_type: dest === "clinic" ? "to_clinic" : "shipment",
            actor_login: currentUser.login,
            actor_role: currentUser.role,
            catalog_item_id: id,
            quantity: qty,
            note: note || (dest === "clinic" ? "Отгрузка со склада в клинику (шт)" : "Отгрузка со склада (шт)")
          }
        });

        $("shipQty").value = "";
        $("shipNote").value = "";
        showAlert(
          "appAlert",
          "ok",
          dest === "clinic"
            ? `Отгружено в клинику ${formatCount(qty)} шт — остаток в клинике автоматически увеличен.`
            : `Отгрузка ${formatCount(qty)} шт проведена.`
        );
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Ошибка отгрузки: " + (err.message || err));
      }
    });

    // Новая позиция в каталог
    $("newCatalogForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const product_name = $("catName").value.trim();
        const stock = Number($("catStock").value) || 0;
        const min_threshold = Number($("catMin").value) || 0;

        await sbFetch("/rest/v1/catalog_items", {
          method: "POST",
          body: {
            section: null,
            product_name,
            pack_label: null,
            pack_value: 1,
            pack_unit: "шт",
            stock,
            clinic_stock: 0,
            min_threshold,
            updated_at: new Date().toISOString()
          }
        });

        $("catName").value = "";
        $("catStock").value = "0";
        $("catMin").value = "0";
        showAlert("appAlert", "ok", `Позиция «${product_name}» добавлена.`);
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Не удалось добавить позицию: " + (err.message || err));
      }
    });

    // Новый ингредиент
    $("newRawForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const name = $("rawName").value.trim();
        const quantity = Number($("rawQty").value) || 0;
        const unit = $("rawUnit").value;
        const min_threshold = Number($("rawMin").value) || 0;

        await sbFetch("/rest/v1/stock_items", {
          method: "POST",
          body: {
            name,
            quantity,
            unit,
            min_threshold,
            updated_at: new Date().toISOString()
          }
        });

        $("rawName").value = "";
        $("rawQty").value = "0";
        $("rawMin").value = "0";
        showAlert("appAlert", "ok", `Ингредиент «${name}» добавлен на склад.`);
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Не удалось добавить ингредиент: " + (err.message || err));
      }
    });

    // Новый рецепт
    $("newRecipeForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const name = $("recName").value.trim();
        const notes = $("recNotes").value.trim() || null;

        await sbFetch("/rest/v1/recipes", {
          method: "POST",
          body: { name, notes }
        });

        $("recName").value = "";
        $("recNotes").value = "";
        showAlert("appAlert", "ok", `Рецепт «${name}» создан. Теперь добавьте к нему граммовки ниже.`);
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Не удалось создать рецепт: " + (err.message || err));
      }
    });

    // Граммовка в рецепт
    $("addRecipeItemForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const recipe_id = $("riRecipe").value;
        const stock_item_id = $("riIngredient").value;
        const amount = Number($("riAmount").value);
        const unit = $("riUnit").value;
        if (!recipe_id || !stock_item_id || amount <= 0) return;

        await sbFetch("/rest/v1/recipe_items", {
          method: "POST",
          body: { recipe_id, stock_item_id, amount, unit }
        });

        $("riAmount").value = "";
        showAlert("appAlert", "ok", "Граммовка сохранена в рецепт.");
        await loadAllData();
      } catch (err) {
        showAlert("appAlert", "err", "Не удалось сохранить граммовку: " + (err.message || err));
      }
    });

    $("refreshBtn").addEventListener("click", async () => {
      await loadAllData();
      showAlert("appAlert", "ok", "Данные обновлены.");
    });

    function escapeHtml(str) {
      return String(str ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    try {
      const saved = localStorage.getItem(SESSION_KEY);
      if (saved) {
        const parsed = JSON.parse(saved);
        if (parsed && parsed.id) {
          currentUser = parsed;
          enterApp();
        }
      }
    } catch (_) {}
  </script>
</body>
</html>
