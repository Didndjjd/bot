<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Foxi Gift</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background-color: #0b0d12;
      color: #f3f4f6;
      display: flex;
      justify-content: center;
      min-height: 100vh;
      overflow-x: hidden;
    }

    .app {
      width: 100%;
      max-width: 480px;
      min-height: 100vh;
      background: linear-gradient(180deg, #131722 0%, #0b0d12 100%);
      padding-bottom: 84px;
      position: relative;
      box-shadow: 0 0 40px rgba(0, 0, 0, 0.7);
    }

    /* Header */
    .header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 16px;
      background: rgba(19, 23, 34, 0.9);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.06);
      position: sticky;
      top: 0;
      z-index: 20;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 800;
      font-size: 18px;
      letter-spacing: 0.3px;
    }

    .brand span {
      background: linear-gradient(90deg, #ff7a18, #ffb347);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .db-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #ef4444;
      display: inline-block;
    }
    .db-dot.online { background: #22c55e; box-shadow: 0 0 8px #22c55e; }

    .balance-box {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #1c2233;
      padding: 6px 10px 6px 12px;
      border-radius: 999px;
      border: 1px solid rgba(255, 179, 71, 0.3);
      font-weight: 700;
      font-size: 14px;
    }

    .topup-btn {
      background: linear-gradient(135deg, #ff7a18, #ff4b2b);
      border: none;
      color: #fff;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Screens */
    .screen {
      display: none;
      padding: 16px;
      animation: fadeIn 0.2s ease;
    }
    .screen.active { display: block; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .card {
      background: #161b28;
      border: 1px solid rgba(255, 255, 255, 0.07);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 14px;
    }

    .card-title {
      font-size: 16px;
      font-weight: 700;
      margin-bottom: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* Roulette */
    .roulette-wrap {
      position: relative;
      width: 100%;
      height: 112px;
      overflow: hidden;
      background: #0e121b;
      border-radius: 14px;
      border: 1px solid rgba(255, 122, 24, 0.35);
      margin: 12px 0 16px;
    }

    .roulette-pointer {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 50%;
      width: 3px;
      background: #ff7a18;
      transform: translateX(-50%);
      z-index: 5;
      box-shadow: 0 0 12px #ff7a18;
    }

    .roulette-track {
      display: flex;
      align-items: center;
      height: 100%;
      will-change: transform;
    }

    .slot-item {
      flex: 0 0 90px;
      height: 90px;
      margin: 0 5px;
      border-radius: 12px;
      background: #1a2132;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      border-bottom: 3px solid #3b82f6;
      user-select: none;
    }

    .slot-item .emoji { font-size: 32px; line-height: 1; }
    .slot-item .price { font-size: 11px; color: #fbbf24; margin-top: 6px; font-weight: 700; }

    .rarity-common { border-bottom-color: #94a3b8; }
    .rarity-rare { border-bottom-color: #3b82f6; }
    .rarity-epic { border-bottom-color: #a855f7; }
    .rarity-legendary { border-bottom-color: #f59e0b; background: linear-gradient(180deg, #2b2113, #1a2132); }

    /* Buttons & Inputs */
    .btn {
      width: 100%;
      padding: 13px;
      border-radius: 12px;
      border: none;
      font-weight: 700;
      font-size: 15px;
      cursor: pointer;
      color: #fff;
      background: linear-gradient(135deg, #ff7a18, #ff4b2b);
      transition: transform 0.1s, opacity 0.2s;
    }
    .btn:active { transform: scale(0.98); }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }
    .btn-secondary { background: #242c40; color: #e5e7eb; }
    .btn-green { background: linear-gradient(135deg, #16a34a, #22c55e); }
    .btn-sm { padding: 8px 12px; font-size: 13px; width: auto; }

    .input-row {
      display: flex;
      gap: 8px;
      margin-top: 8px;
    }

    input[type="text"], input[type="number"] {
      width: 100%;
      background: #0e121b;
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 10px;
      padding: 11px 12px;
      color: #fff;
      font-size: 14px;
      outline: none;
    }
    input:focus { border-color: #ff7a18; }

    /* Grids & Lists */
    .drops-grid, .grid-items {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-top: 10px;
    }

    .item-card {
      background: #1c2233;
      border-radius: 12px;
      padding: 10px 8px;
      text-align: center;
      border: 1px solid rgba(255, 255, 255, 0.06);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
    }

    .item-card.locked {
      opacity: 0.45;
      filter: grayscale(1);
    }

    .item-card .emoji { font-size: 30px; }
    .item-card .name { font-size: 12px; font-weight: 600; }
    .item-card .meta { font-size: 11px; color: #fbbf24; font-weight: 700; }

    .inv-actions {
      display: flex;
      gap: 4px;
      width: 100%;
      margin-top: 6px;
    }
    .inv-actions button {
      flex: 1;
      padding: 6px 4px;
      font-size: 11px;
      border-radius: 8px;
      border: none;
      font-weight: 700;
      cursor: pointer;
      color: #fff;
    }
    .sell-btn { background: #334155; }
    .withdraw-btn { background: #ff7a18; }

    .list-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 12px;
      background: #1c2233;
      border-radius: 12px;
      margin-bottom: 8px;
      font-size: 14px;
    }

    .rank-num {
      width: 26px;
      font-weight: 800;
      color: #fbbf24;
    }

    /* Bottom Nav */
    .nav {
      position: fixed;
      bottom: 0;
      width: 100%;
      max-width: 480px;
      background: rgba(19, 23, 34, 0.96);
      backdrop-filter: blur(12px);
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      display: flex;
      justify-content: space-around;
      padding: 8px 4px 12px;
      z-index: 30;
    }

    .nav-btn {
      background: none;
      border: none;
      color: #94a3b8;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      font-size: 11px;
      font-weight: 600;
      cursor: pointer;
      flex: 1;
    }
    .nav-btn .ico { font-size: 20px; }
    .nav-btn.active { color: #ff7a18; }

    /* Modal */
    .modal-bg {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.75);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 50;
    }
    .modal-bg.open { display: flex; }
    .modal {
      background: #161b28;
      border: 1px solid rgba(255, 122, 24, 0.4);
      border-radius: 18px;
      padding: 20px;
      width: 100%;
      max-width: 360px;
      text-align: center;
    }
    .modal h3 { margin-bottom: 10px; }
    .modal p { font-size: 14px; color: #cbd5e1; margin-bottom: 16px; line-height: 1.45; }

    .toast {
      position: fixed;
      top: 70px;
      left: 50%;
      transform: translateX(-50%);
      background: #1e293b;
      color: #fff;
      padding: 10px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      border: 1px solid rgba(255, 122, 24, 0.5);
      z-index: 60;
      display: none;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <div class="brand">
        🦊 <span>Foxi Gift</span>
        <span id="dbStatus" class="db-dot" title="Статус базы Supabase"></span>
      </div>
      <div class="balance-box">
        <span>⭐ <span id="balanceVal">0</span></span>
        <button class="topup-btn" onclick="openTopupModal()">+</button>
      </div>
    </div>

    <!-- КЕЙСЫ -->
    <div id="screen-cases" class="screen active">
      <div class="card">
        <div class="card-title">
          <span>🎁 Кейс «Окупной»</span>
          <span style="color:#fbbf24;">100 ⭐</span>
        </div>

        <div class="roulette-wrap" id="rouletteWrap">
          <div class="roulette-pointer"></div>
          <div class="roulette-track" id="rouletteTrack"></div>
        </div>

        <button class="btn" id="spinBtn" onclick="spinCase()">Открыть за 100 ⭐</button>
      </div>

      <div class="card">
        <div class="card-title">Что может выпасть</div>
        <div class="drops-grid" id="dropsPreview"></div>
      </div>

      <div class="card">
        <div class="card-title">🎟 Промокод</div>
        <div class="input-row">
          <input type="text" id="promoInput" placeholder="Введите промокод (например #новое)">
          <button class="btn btn-sm" onclick="applyPromo()">ОК</button>
        </div>
      </div>
    </div>

    <!-- ИНВЕНТАРЬ -->
    <div id="screen-inventory" class="screen">
      <div class="card">
        <div class="card-title">
          <span>🎒 Инвентарь</span>
          <span id="invCount" style="color:#94a3b8;font-size:13px;">0 шт.</span>
        </div>
        <div class="grid-items" id="inventoryGrid"></div>
      </div>
    </div>

    <!-- КОЛЛЕКЦИЯ -->
    <div id="screen-collection" class="screen">
      <div class="card">
        <div class="card-title">
          <span>🏆 Коллекция</span>
          <span id="colProgress" style="color:#fbbf24;font-size:13px;">0 / 5</span>
        </div>
        <p style="font-size:13px;color:#94a3b8;margin-bottom:8px;">
          Предметы открываются после первого выпадения из кейса.
        </p>
        <div class="grid-items" id="collectionGrid"></div>
      </div>
    </div>

    <!-- РЕЙТИНГ -->
    <div id="screen-rating" class="screen">
      <div class="card">
        <div class="card-title">
          <span>🔥 Топ игроков</span>
          <button class="btn btn-secondary btn-sm" onclick="loadLeaderboard()">Обновить</button>
        </div>
        <div id="leaderboardList">Загрузка рейтинга...</div>
      </div>
    </div>

    <!-- РЕФЕРАЛЫ -->
    <div id="screen-ref" class="screen">
      <div class="card">
        <div class="card-title">👥 Приглашай друзей</div>
        <p style="font-size:14px;color:#cbd5e1;line-height:1.5;margin-bottom:12px;">
          За каждого приглашённого друга ты получаешь <strong style="color:#fbbf24;">+30 ⭐</strong> на баланс.
        </p>
        <div class="list-row">
          <span>Приглашено друзей</span>
          <strong id="refCount">0</strong>
        </div>
        <input type="text" id="refLinkInput" readonly style="margin-bottom:10px;">
        <button class="btn" onclick="copyRefLink()">Скопировать ссылку</button>
      </div>

      <div class="card" id="adminCard" style="display:none;">
        <div class="card-title">🛠 Админ-панель</div>
        <input type="text" id="admTargetId" placeholder="Telegram ID игрока" style="margin-bottom:8px;">
        <input type="number" id="admAmount" placeholder="Количество звёзд" style="margin-bottom:8px;">
        <div style="display:flex;gap:8px;">
          <button class="btn btn-green" onclick="adminGiveUser()">Выдать игроку</button>
          <button class="btn" onclick="adminGiveAll()">Раздать ВСЕМ</button>
        </div>
      </div>
    </div>

    <!-- НИЖНЯЯ НАВИГАЦИЯ -->
    <div class="nav">
      <button class="nav-btn active" onclick="switchTab('cases', this)"><span class="ico">🎁</span>Кейсы</button>
      <button class="nav-btn" onclick="switchTab('inventory', this)"><span class="ico">🎒</span>Инвентарь</button>
      <button class="nav-btn" onclick="switchTab('collection', this)"><span class="ico">🏆</span>Коллекция</button>
      <button class="nav-btn" onclick="switchTab('rating', this)"><span class="ico">📊</span>Рейтинг</button>
      <button class="nav-btn" onclick="switchTab('ref', this)"><span class="ico">👥</span>Друзья</button>
    </div>
  </div>

  <!-- МОДАЛКА ПОПОЛНЕНИЯ -->
  <div class="modal-bg" id="topupModal" onclick="closeModal('topupModal')">
    <div class="modal" onclick="event.stopPropagation()">
      <h3>⭐ Пополнение звёзд</h3>
      <p>
        Чтобы пополнить баланс, напиши администратору <strong>@Nedimareal</strong> в Telegram и укажи свой ID:<br><br>
        <code id="userIdDisplay" style="background:#0e121b;padding:4px 8px;border-radius:6px;color:#fbbf24;"></code>
      </p>
      <button class="btn" style="margin-bottom:8px;" onclick="openAdminChat()">Написать @Nedimareal</button>
      <button class="btn btn-secondary" onclick="closeModal('topupModal')">Закрыть</button>
    </div>
  </div>

  <!-- МОДАЛКА ВЫИГРЫША -->
  <div class="modal-bg" id="winModal" onclick="closeModal('winModal')">
    <div class="modal" onclick="event.stopPropagation()">
      <div id="winEmoji" style="font-size:64px;margin-bottom:8px;">🎁</div>
      <h3 id="winTitle">Поздравляем!</h3>
      <p id="winDesc"></p>
      <button class="btn" onclick="closeModal('winModal')">Забрать в инвентарь</button>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    // ==========================================
    // НАСТРОЙКИ SUPABASE И АДМИНА (ВСТАВЬ СВОИ)
    // ==========================================
    const SUPABASE_URL = "https://YOUR_PROJECT_ID.supabase.co";
    const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
    const ADMIN_USERNAME = "Nedimareal";
    const BOT_USERNAME = "gift_freeeee_bot";
    // Впиши сюда свой Telegram ID (числом), чтобы видеть админ-панель во вкладке "Друзья"
    const ADMIN_IDS = [123456789];

    // ==========================================
    // ПРЕДМЕТЫ И ШАНСЫ (КЕЙС «ОКУПНОЙ»)
    // ==========================================
    const CASE_PRICE = 100;
    const ITEMS = [
      { id: "heart",     name: "Сердце",        emoji: "❤️", price: 50,  weight: 80, rarity: "common" },
      { id: "rose",      name: "Роза",          emoji: "🌹", price: 85,  weight: 34, rarity: "rare" },
      { id: "diamond",   name: "Алмаз",         emoji: "💎", price: 150, weight: 23, rarity: "epic" },
      { id: "bear",      name: "Жёлтый мишка",  emoji: "🧸", price: 220, weight: 17, rarity: "epic" },
      { id: "cigarette", name: "Сигара",        emoji: "🚬", price: 500, weight: 4,  rarity: "legendary" }
    ];

    const PROMOS = {
      "#новое": 150
    };

    // ==========================================
    // ИНИЦИАЛИЗАЦИЯ
    // ==========================================
    const tg = window.Telegram?.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
    }

    const dbReady = SUPABASE_URL.startsWith("https://") && !SUPABASE_URL.includes("YOUR_PROJECT_ID");
    const sb = dbReady ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;

    let user = {
      id: "",
      username: "Игрок",
      stars: 200,
      inventory: [],
      collection: [],
      referrals: 0,
      used_promos: []
    };

    let isSpinning = false;

    function showToast(text) {
      const el = document.getElementById("toast");
      el.textContent = text;
      el.style.display = "block";
      clearTimeout(el._t);
      el._t = setTimeout(() => { el.style.display = "none"; }, 2500);
    }

    function getTelegramUser() {
      if (tg?.initDataUnsafe?.user) {
        const u = tg.initDataUnsafe.user;
        return {
          id: String(u.id),
          username: u.username ? "@" + u.username : (u.first_name || "Игрок")
        };
      }
      let guestId = localStorage.getItem("foxi_guest_id");
      if (!guestId) {
        guestId = "guest_" + Math.floor(100000 + Math.random() * 900000);
        localStorage.setItem("foxi_guest_id", guestId);
      }
      return { id: guestId, username: "Гость #" + guestId.slice(-4) };
    }

    async function initUser() {
      const tgUser = getTelegramUser();
      user.id = tgUser.id;
      user.username = tgUser.username;

      if (sb) {
        try {
          const { data, error } = await sb
            .from("foxigift_users")
            .select("*")
            .eq("id", user.id)
            .maybeSingle();

          if (!error) {
            document.getElementById("dbStatus").classList.add("online");
            if (data) {
              user = {
                ...user,
                ...data,
                inventory: data.inventory || [],
                collection: data.collection || [],
                used_promos: data.used_promos || []
              };
            } else {
              await handleReferralStart();
              await saveUser();
            }
          }
        } catch (e) {
          console.error("Supabase init error:", e);
        }
      } else {
        const saved = localStorage.getItem("foxi_state_" + user.id);
        if (saved) user = { ...user, ...JSON.parse(saved) };
      }

      if (ADMIN_IDS.includes(Number(user.id)) || user.id.startsWith("guest_")) {
        document.getElementById("adminCard").style.display = "block";
      }

      renderAll();
      initRouletteTrack();
      loadLeaderboard();
    }

    async function handleReferralStart() {
      const startParam = tg?.initDataUnsafe?.start_param || new URLSearchParams(location.search).get("ref");
      if (!startParam || startParam === user.id || !sb) return;
      const { data: inviter } = await sb.from("foxigift_users").select("*").eq("id", startParam).maybeSingle();
      if (inviter) {
        await sb.from("foxigift_users").update({
          stars: (inviter.stars || 0) + 30,
          referrals: (inviter.referrals || 0) + 1
        }).eq("id", startParam);
      }
    }

    async function saveUser() {
      localStorage.setItem("foxi_state_" + user.id, JSON.stringify(user));
      if (!sb) return;
      await sb.from("foxigift_users").upsert({
        id: user.id,
        username: user.username,
        stars: user.stars,
        inventory: user.inventory,
        collection: user.collection,
        referrals: user.referrals,
        used_promos: user.used_promos,
        updated_at: new Date().toISOString()
      });
    }

    // ==========================================
    // РУЛЕТКА И КЕЙС
    // ==========================================
    function pickWeightedItem() {
      const total = ITEMS.reduce((s, i) => s + i.weight, 0);
      let r = Math.random() * total;
      for (const item of ITEMS) {
        r -= item.weight;
        if (r <= 0) return item;
      }
      return ITEMS[0];
    }

    function createSlotHTML(item) {
      return `
        <div class="slot-item rarity-${item.rarity}">
          <div class="emoji">${item.emoji}</div>
          <div class="price">${item.price} ⭐</div>
        </div>
      `;
    }

    function initRouletteTrack() {
      const track = document.getElementById("rouletteTrack");
      let html = "";
      for (let i = 0; i < 20; i++) {
        html += createSlotHTML(ITEMS[i % ITEMS.length]);
      }
      track.innerHTML = html;
      track.style.transition = "none";
      track.style.transform = "translateX(0px)";
    }

    async function spinCase() {
      if (isSpinning) return;
      if (user.stars < CASE_PRICE) {
        showToast("Недостаточно звёзд! Нажми + для пополнения");
        return;
      }

      isSpinning = true;
      document.getElementById("spinBtn").disabled = true;
      user.stars -= CASE_PRICE;
      renderHeader();

      const winner = pickWeightedItem();
      const winIndex = 36;
      const track = document.getElementById("rouletteTrack");
      const wrapWidth = document.getElementById("rouletteWrap").offsetWidth;

      let html = "";
      for (let i = 0; i < 45; i++) {
        const it = i === winIndex ? winner : pickWeightedItem();
        html += createSlotHTML(it);
      }

      track.style.transition = "none";
      track.style.transform = "translateX(0px)";
      track.innerHTML = html;

      // Принудительный reflow перед анимацией
      track.offsetHeight;

      const slotWidth = 100; // 90px + 5px*2 margin
      const jitter = Math.floor(Math.random() * 44) - 22;
      const targetX = -(winIndex * slotWidth + 50 - wrapWidth / 2 + jitter);

      track.style.transition = "transform 4.2s cubic-bezier(0.12, 0.85, 0.18, 1)";
      track.style.transform = `translateX(${targetX}px)`;

      setTimeout(async () => {
        user.inventory.unshift({
          uid: Date.now() + "_" + Math.random().toString(36).slice(2, 6),
          itemId: winner.id
        });
        if (!user.collection.includes(winner.id)) {
          user.collection.push(winner.id);
        }
        await saveUser();
        renderAll();

        document.getElementById("winEmoji").textContent = winner.emoji;
        document.getElementById("winTitle").textContent = winner.name;
        document.getElementById("winDesc").textContent = `Стоимость: ${winner.price} ⭐. Предмет добавлен в инвентарь.`;
        document.getElementById("winModal").classList.add("open");

        isSpinning = false;
        document.getElementById("spinBtn").disabled = false;
      }, 4350);
    }

    // ==========================================
    // ИНВЕНТАРЬ, ПРОМО, РЕЙТИНГ
    // ==========================================
    async function sellItem(uid) {
      const idx = user.inventory.findIndex(x => x.uid === uid);
      if (idx === -1) return;
      const item = ITEMS.find(i => i.id === user.inventory[idx].itemId);
      user.inventory.splice(idx, 1);
      user.stars += item ? item.price : 0;
      await saveUser();
      renderAll();
      showToast(`Продано за +${item.price} ⭐`);
    }

    async function withdrawItem(uid) {
      const idx = user.inventory.findIndex(x => x.uid === uid);
      if (idx === -1) return;
      const item = ITEMS.find(i => i.id === user.inventory[idx].itemId);
      user.inventory.splice(idx, 1);
      await saveUser();

      if (sb) {
        await sb.from("foxigift_withdrawals").insert({
          user_id: user.id,
          username: user.username,
          item_name: item.name,
          item_price: item.price
        });
      }

      renderAll();
      const text = encodeURIComponent(`Привет! Хочу вывести подарок: ${item.emoji} ${item.name} (Мой ID: ${user.id})`);
      const url = `https://t.me/${ADMIN_USERNAME}?text=${text}`;
      if (tg?.openTelegramLink) tg.openTelegramLink(url);
      else window.open(url, "_blank");
    }

    async function applyPromo() {
      const input = document.getElementById("promoInput");
      const code = input.value.trim().toLowerCase();
      if (!code) return;
      if (!PROMOS[code]) {
        showToast("Промокод не найден");
        return;
      }
      if (user.used_promos.includes(code)) {
        showToast("Ты уже использовал этот промокод");
        return;
      }
      user.used_promos.push(code);
      user.stars += PROMOS[code];
      input.value = "";
      await saveUser();
      renderAll();
      showToast(`Промокод активирован: +${PROMOS[code]} ⭐`);
    }

    async function loadLeaderboard() {
      const box = document.getElementById("leaderboardList");
      if (!sb) {
        box.innerHTML = `<div class="list-row"><span class="rank-num">#1</span><span>${user.username}</span><strong>${user.stars} ⭐</strong></div>
          <p style="font-size:12px;color:#94a3b8;margin-top:8px;">Подключи Supabase URL и Key в коде, чтобы видеть общий рейтинг всех игроков.</p>`;
        return;
      }
      const { data, error } = await sb
        .from("foxigift_users")
        .select("username, stars")
        .order("stars", { ascending: false })
        .limit(20);

      if (error || !data) {
        box.innerHTML = "Ошибка загрузки рейтинга";
        return;
      }
      box.innerHTML = data.map((row, i) => `
        <div class="list-row">
          <div style="display:flex;align-items:center;gap:6px;">
            <span class="rank-num">#${i + 1}</span>
            <span>${row.username || "Игрок"}</span>
          </div>
          <strong style="color:#fbbf24;">${row.stars} ⭐</strong>
        </div>
      `).join("") || "Пока нет игроков";
    }

    // ==========================================
    // АДМИН-ФУНКЦИИ
    // ==========================================
    async function adminGiveUser() {
      const targetId = document.getElementById("admTargetId").value.trim();
      const amount = Number(document.getElementById("admAmount").value);
      if (!targetId || !amount) return showToast("Укажи ID и сумму");

      if (targetId === user.id) {
        user.stars += amount;
        await saveUser();
        renderAll();
        return showToast(`Начислено +${amount} ⭐`);
      }

      if (!sb) return showToast("Нужен подключённый Supabase");
      const { data } = await sb.from("foxigift_users").select("stars").eq("id", targetId).maybeSingle();
      if (!data) return showToast("Игрок не найден");
      await sb.from("foxigift_users").update({ stars: (data.stars || 0) + amount }).eq("id", targetId);
      showToast(`Выдано ${amount} ⭐ игроку ${targetId}`);
    }

    async function adminGiveAll() {
      const amount = Number(document.getElementById("admAmount").value);
      if (!amount) return showToast("Укажи сумму звёзд");
      if (!sb) {
        user.stars += amount;
        await saveUser();
        renderAll();
        return showToast(`Начислено +${amount} ⭐ (локально)`);
      }
      const { data } = await sb.from("foxigift_users").select("id, stars");
      if (!data) return;
      for (const row of data) {
        await sb.from("foxigift_users").update({ stars: (row.stars || 0) + amount }).eq("id", row.id);
      }
      user.stars += amount;
      renderAll();
      showToast(`Раздано по +${amount} ⭐ всем (${data.length} игр.)`);
    }

    // ==========================================
    // РЕНДЕР И НАВИГАЦИЯ
    // ==========================================
    function renderHeader() {
      document.getElementById("balanceVal").textContent = user.stars;
      document.getElementById("userIdDisplay").textContent = user.id;
    }

    function renderAll() {
      renderHeader();

      // Превью дропов
      document.getElementById("dropsPreview").innerHTML = ITEMS.map(i => `
        <div class="item-card rarity-${i.rarity}">
          <div class="emoji">${i.emoji}</div>
          <div class="name">${i.name}</div>
          <div class="meta">${i.price} ⭐</div>
        </div>
      `).join("");

      // Инвентарь
      document.getElementById("invCount").textContent = `${user.inventory.length} шт.`;
      const invGrid = document.getElementById("inventoryGrid");
      if (!user.inventory.length) {
        invGrid.innerHTML = `<p style="grid-column:1/-1;color:#94a3b8;font-size:13px;text-align:center;padding:20px 0;">Инвентарь пуст. Открой кейс!</p>`;
      } else {
        invGrid.innerHTML = user.inventory.map(entry => {
          const item = ITEMS.find(i => i.id === entry.itemId);
          if (!item) return "";
          return `
            <div class="item-card">
              <div class="emoji">${item.emoji}</div>
              <div class="name">${item.name}</div>
              <div class="meta">${item.price} ⭐</div>
              <div class="inv-actions">
                <button class="sell-btn" onclick="sellItem('${entry.uid}')">Продать</button>
                <button class="withdraw-btn" onclick="withdrawItem('${entry.uid}')">Вывести</button>
              </div>
            </div>
          `;
        }).join("");
      }

      // Коллекция
      document.getElementById("colProgress").textContent = `${user.collection.length} / ${ITEMS.length}`;
      document.getElementById("collectionGrid").innerHTML = ITEMS.map(item => {
        const unlocked = user.collection.includes(item.id);
        return `
          <div class="item-card ${unlocked ? "" : "locked"}">
            <div class="emoji">${unlocked ? item.emoji : "❓"}</div>
            <div class="name">${unlocked ? item.name : "Скрыто"}</div>
            <div class="meta">${unlocked ? item.price + " ⭐" : "???"}</div>
          </div>
        `;
      }).join("");

      // Рефералы
      document.getElementById("refCount").textContent = user.referrals || 0;
      document.getElementById("refLinkInput").value = `https://t.me/${BOT_USERNAME}?start=${user.id}`;
    }

    function switchTab(name, btn) {
      document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
      document.getElementById("screen-" + name).classList.add("active");
      document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      if (name === "rating") loadLeaderboard();
    }

    function openTopupModal() {
      document.getElementById("topupModal").classList.add("open");
    }
    function closeModal(id) {
      document.getElementById(id).classList.remove("open");
    }
    function openAdminChat() {
      const url = `https://t.me/${ADMIN_USERNAME}`;
      if (tg?.openTelegramLink) tg.openTelegramLink(url);
      else window.open(url, "_blank");
    }
    function copyRefLink() {
      const input = document.getElementById("refLinkInput");
      navigator.clipboard?.writeText(input.value);
      showToast("Ссылка скопирована!");
    }

    initUser();
  </script>
</body>
</html>
