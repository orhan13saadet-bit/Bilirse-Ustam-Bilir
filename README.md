<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>UstaBul &amp; HizmetPlatform — Hizmet, Teklif ve Kontrol Merkezi</title>
  <style>
    :root {
      --primary: #16a34a;
      --primary-dark: #15803d;
      --accent: #2563eb;
      --accent-dark: #1d4ed8;
      --warm: #d97706;
      --danger: #dc2626;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --soft-green: #dcfce7;
      --soft-blue: #eff6ff;
      --soft-amber: #fef3c7;
      --soft-red: #fee2e2;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.45;
    }

    .topbar {
      background: #0f172a;
      color: #fff;
      padding: 14px 16px;
      position: sticky;
      top: 0;
      z-index: 20;
      box-shadow: 0 2px 10px rgba(0,0,0,0.12);
    }

    .topbar-inner {
      max-width: 1020px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand {
      font-size: 19px;
      font-weight: 800;
      letter-spacing: -0.3px;
    }

    .brand span { color: #4ade80; }

    .session-pill {
      display: flex;
      align-items: center;
      gap: 8px;
      background: rgba(255,255,255,0.1);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 13px;
      flex-wrap: wrap;
    }

    .wrap {
      max-width: 1020px;
      margin: 0 auto;
      padding: 16px;
    }

    .hero {
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
      color: #fff;
      border-radius: 16px;
      padding: 20px;
      margin-bottom: 16px;
    }

    .hero h1 { margin: 0 0 6px; font-size: 22px; }
    .hero p { margin: 0 0 14px; color: #cbd5e1; font-size: 14px; }

    .cat-chips { display: flex; gap: 8px; flex-wrap: wrap; }

    .chip {
      border: 1px solid rgba(255,255,255,0.2);
      background: rgba(255,255,255,0.08);
      color: #fff;
      padding: 7px 12px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }

    .chip.active {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }

    .nav-tabs {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 16px;
    }

    .nav-btn {
      padding: 10px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      font-weight: 700;
      font-size: 14px;
      cursor: pointer;
    }

    .nav-btn.active {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    .nav-btn.admin-tab.active {
      background: #7c3aed;
      border-color: #7c3aed;
      color: #fff;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px;
      margin-bottom: 16px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
    }

    .panel { display: none; }
    .panel.active { display: block; }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 12px;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 12px;
      margin-bottom: 16px;
    }

    .stat-box {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      background: #f8fafc;
    }

    .stat-num { font-size: 22px; font-weight: 800; color: var(--text); }
    .stat-lbl { font-size: 12px; color: var(--muted); font-weight: 600; }

    .field { margin-bottom: 12px; }

    label {
      display: block;
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 5px;
      color: #334155;
    }

    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 14px;
      background: #fff;
      color: var(--text);
      font-family: inherit;
    }

    textarea { min-height: 76px; resize: vertical; }

    .estimate-box {
      background: var(--soft-blue);
      border: 1px solid #bfdbfe;
      border-radius: 12px;
      padding: 14px;
      margin: 12px 0 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .estimate-price {
      font-size: 22px;
      font-weight: 800;
      color: var(--accent-dark);
    }

    .btn {
      width: 100%;
      padding: 12px 16px;
      border: none;
      border-radius: 10px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      color: #fff;
      background: var(--primary);
    }

    .btn:hover { background: var(--primary-dark); }
    .btn-blue { background: var(--accent); }
    .btn-blue:hover { background: var(--accent-dark); }
    .btn-purple { background: #7c3aed; }
    .btn-danger { background: var(--danger); }
    .btn-warm { background: var(--warm); }
    .btn-sm { width: auto; padding: 7px 11px; font-size: 12px; }
    .btn-outline {
      width: auto;
      background: #fff;
      color: var(--text);
      border: 1px solid var(--border);
      padding: 7px 11px;
      font-size: 12px;
    }

    .alert {
      margin-top: 12px;
      padding: 11px 13px;
      border-radius: 10px;
      font-size: 14px;
      display: none;
    }

    .alert.ok { display: block; background: var(--soft-green); color: #166534; }
    .alert.err { display: block; background: var(--soft-red); color: #991b1b; }

    .item-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 12px;
      background: #fcfcfd;
    }

    .badge {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      margin-right: 6px;
      margin-bottom: 6px;
    }

    .b-cat { background: var(--soft-blue); color: var(--accent-dark); }
    .b-role { background: var(--soft-green); color: #166534; }
    .b-open { background: var(--soft-amber); color: #92400e; }
    .b-ver { background: #ede9fe; color: #5b21b6; }

    .offer-box {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
    }

    .offer-row {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 10px;
      margin-bottom: 6px;
      font-size: 13px;
    }

    .actions-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-top: 10px;
    }

    .muted { color: var(--muted); font-size: 13px; }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">UstaBul <span>&amp; HizmetPlatform</span></div>
      <div class="session-pill">
        <span id="sessionLabel">Misafir Modu</span>
        <span id="adminStatusBadge" class="badge b-ver" style="display:none;margin:0;">Yönetici Aktif</span>
        <button class="btn btn-sm btn-blue" id="topAuthBtn" onclick="switchTab('auth')">Üye Girişi</button>
        <button class="btn btn-sm btn-outline" id="topLogoutBtn" style="display:none;" onclick="logout()">Çıkış</button>
      </div>
    </div>
  </header>

  <main class="wrap">
    <section class="hero">
      <h1>İhtiyacın Olan Hizmeti Seç, Tahmini Fiyat Gör, Teklif Al</h1>
      <p>Temizlik, tadilat, nakliyat, tamir, özel ders, etkinlik ve kişisel hizmetlerde talep aç veya uzman olarak teklif ver.</p>
      <div class="cat-chips" id="heroChips"></div>
    </section>

    <div class="nav-tabs">
      <button class="nav-btn active" data-tab="request" onclick="switchTab('request')">1. Hizmet Talebi Oluştur</button>
      <button class="nav-btn" data-tab="pro" onclick="switchTab('pro')">2. Uzman / Usta Paneli (<span id="openReqCount">0</span>)</button>
      <button class="nav-btn" data-tab="auth" onclick="switchTab('auth')">3. Üye Ol / Giriş Yap</button>
      <button class="nav-btn" data-tab="records" onclick="switchTab('records')">4. Üyeler &amp; Talepler (<span id="memberCountBadge">0</span>)</button>
      <button class="nav-btn admin-tab" data-tab="admin" onclick="switchTab('admin')">5. Yönetici Kontrol Paneli</button>
    </div>

    <!-- 1. TALEP OLUŞTUR -->
    <section id="panel-request" class="panel active">
      <div class="card">
        <h2 style="margin-top:0;">Hizmet Talebi ve Tahmini Maliyet</h2>
        <form id="requestForm" onsubmit="createRequest(event)">
          <div class="grid-2">
            <div class="field">
              <label for="groupSelect">Ana Kategori</label>
              <select id="groupSelect" onchange="onGroupChange()"></select>
            </div>
            <div class="field">
              <label for="serviceSelect">Hizmet Türü</label>
              <select id="serviceSelect" onchange="updateEstimate()"></select>
            </div>
          </div>

          <div class="grid-2">
            <div class="field">
              <label for="qtyInput" id="qtyLabel">Miktar (Birim)</label>
              <input id="qtyInput" type="number" min="1" step="1" value="1" oninput="updateEstimate()" required />
            </div>
            <div class="field">
              <label for="reqCity">İl / İlçe / Mahalle</label>
              <input id="reqCity" type="text" required placeholder="Örn: Balıkesir / Altıeylül" />
            </div>
          </div>

          <div class="estimate-box">
            <div>
              <div class="muted" id="unitInfo">Birim fiyat bilgisi</div>
              <div class="estimate-price" id="estimateText">Tahmini Tutar: 0 ₺</div>
            </div>
            <div class="muted">Uzmanlar bu tahmine göre teklif verir.</div>
          </div>

          <div class="grid-2">
            <div class="field">
              <label for="reqName">Adınız Soyadınız</label>
              <input id="reqName" type="text" required placeholder="Örn: Orhan Ertaş" />
            </div>
            <div class="field">
              <label for="reqPhone">Telefon Numaranız</label>
              <input id="reqPhone" type="tel" required placeholder="Örn: 0542 345 95 10" />
            </div>
          </div>

          <div class="field">
            <label for="reqNote">İş Detayı ve Zaman Tercihi</label>
            <textarea id="reqNote" placeholder="Örn: Hafta sonu uygunum, detaylı bilgi almak istiyorum..."></textarea>
          </div>

          <button class="btn" type="submit">Ücretsiz Talep Oluştur ve Yayınla</button>
        </form>
        <div id="reqAlert" class="alert"></div>
      </div>
    </section>

    <!-- 2. UZMAN / USTA PANELİ -->
    <section id="panel-pro" class="panel">
      <div class="card">
        <h2 style="margin-top:0;">Açık Müşteri Talepleri ve Teklif Ver</h2>
        <div class="grid-2">
          <div class="field">
            <label for="filterGroup">Kategoriye Göre Filtrele</label>
            <select id="filterGroup" onchange="renderProRequests()"></select>
          </div>
          <div class="field">
            <label for="filterCity">Şehir / Bölge Ara</label>
            <input id="filterCity" type="text" oninput="renderProRequests()" placeholder="Örn: Balıkesir" />
          </div>
        </div>
        <div id="proRequestsList"></div>
      </div>
    </section>

    <!-- 3. ÜYE OL / GİRİŞ YAP -->
    <section id="panel-auth" class="panel">
      <div class="grid-2">
        <div class="card">
          <h2 style="margin-top:0;">Yeni Üyelik Oluştur</h2>
          <form id="registerForm" onsubmit="handleRegister(event)">
            <div class="field">
              <label for="regName">Ad Soyad / Firma Adı</label>
              <input id="regName" type="text" required placeholder="Örn: Mehmet Demir" />
            </div>
            <div class="field">
              <label for="regPhone">Telefon Numarası</label>
              <input id="regPhone" type="tel" required placeholder="Örn: 0555 111 22 33" />
            </div>
            <div class="field">
              <label for="regRole">Hesap Türü</label>
              <select id="regRole">
                <option value="Müşteri">Müşteri (Hizmet Alan)</option>
                <option value="Uzman / Usta">Uzman / Usta (Hizmet Veren)</option>
              </select>
            </div>
            <div class="field">
              <label for="regSpecialty">Ana Uzmanlık / İlgi Alanı</label>
              <input id="regSpecialty" type="text" required placeholder="Örn: Temizlik, Boya, Nakliyat, Özel Ders" />
            </div>
            <div class="field">
              <label for="regCity">Şehir / İlçe</label>
              <input id="regCity" type="text" required placeholder="Örn: Balıkesir" />
            </div>
            <div class="field">
              <label for="regPass">Şifre</label>
              <input id="regPass" type="password" required minlength="4" placeholder="En az 4 karakter" />
            </div>
            <button class="btn" type="submit">Üye Ol</button>
          </form>
          <div id="regAlert" class="alert"></div>
        </div>

        <div class="card">
          <h2 style="margin-top:0;">Üye Girişi</h2>
          <form id="loginForm" onsubmit="handleLogin(event)">
            <div class="field">
              <label for="loginPhone">Telefon Numarası</label>
              <input id="loginPhone" type="tel" required placeholder="Kayıtlı telefon numaranız" />
            </div>
            <div class="field">
              <label for="loginPass">Şifre</label>
              <input id="loginPass" type="password" required placeholder="Şifreniz" />
            </div>
            <button class="btn btn-blue" type="submit">Giriş Yap</button>
          </form>
          <div id="loginAlert" class="alert"></div>

          <hr style="border:none;border-top:1px solid var(--border);margin:18px 0;" />
          <div class="muted" style="margin-bottom:8px;">Test etmek için örnek üyeler ve talepler yükleyebilirsin:</div>
          <button class="btn btn-outline" onclick="seedDemoData()">Örnek Verileri Yükle</button>
        </div>
      </div>
    </section>

    <!-- 4. ÜYELER & TALEPLER -->
    <section id="panel-records" class="panel">
      <div class="card">
        <h2 style="margin-top:0;">Kayıtlı Üyeler</h2>
        <div id="membersContainer"></div>
      </div>
      <div class="card">
        <h2 style="margin-top:0;">Tüm Talepler ve Teklifler</h2>
        <div id="allRequestsContainer"></div>
      </div>
    </section>

    <!-- 5. YÖNETİCİ KONTROL PANELİ -->
    <section id="panel-admin" class="panel">
      <div class="card" id="adminLoginCard">
        <h2 style="margin-top:0;">Yönetici Kontrol Paneli Girişi</h2>
        <p class="muted">Site sahibi yetkisiyle üyeleri onaylamak/silmek ve talep-teklif akışını yönetmek için yönetici şifresini gir.</p>
        <form onsubmit="handleAdminLogin(event)" class="grid-2" style="align-items:end;">
          <div class="field" style="margin-bottom:0;">
            <label for="adminPassInput">Yönetici Şifresi</label>
            <input id="adminPassInput" type="password" required placeholder="Yönetici şifresi" />
          </div>
          <button class="btn btn-purple" type="submit">Kontrol Paneline Gir</button>
        </form>
        <div id="adminAlert" class="alert"></div>
      </div>

      <div id="adminWorkspace" style="display:none;">
        <div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:12px;">
            <h2 style="margin:0;">Genel Kontrol Özeti</h2>
            <div style="display:flex;gap:8px;flex-wrap:wrap;">
              <button class="btn btn-sm btn-outline" onclick="lockAdmin()">Yönetici Oturumunu Kilitle</button>
              <button class="btn btn-sm btn-danger" onclick="clearAllStorage()">Tüm Yerel Verileri Temizle</button>
            </div>
          </div>

          <div class="stats-grid">
            <div class="stat-box">
              <div class="stat-num" id="statMembers">0</div>
              <div class="stat-lbl">Toplam Üye</div>
            </div>
            <div class="stat-box">
              <div class="stat-num" id="statVerified">0</div>
              <div class="stat-lbl">Onaylı Uzman</div>
            </div>
            <div class="stat-box">
              <div class="stat-num" id="statRequests">0</div>
              <div class="stat-lbl">Toplam Talep</div>
            </div>
            <div class="stat-box">
              <div class="stat-num" id="statOffers">0</div>
              <div class="stat-lbl">Toplam Teklif</div>
            </div>
          </div>
        </div>

        <div class="card">
          <h2 style="margin-top:0;">Üye Yönetimi (Onayla / Sil)</h2>
          <div id="adminMembersList"></div>
        </div>

        <div class="card">
          <h2 style="margin-top:0;">Talep ve Teklif Yönetimi</h2>
          <div id="adminRequestsList"></div>
        </div>
      </div>
    </section>
  </main>

  <script>
    const ADMIN_PASS = "admin123"; // İstediğin şifre ile değiştirebilirsin

    const CATEGORIES = {
      "Temizlik": [
        { name: "Ev Temizliği", unit: "Oda Sayısı", price: 1200, defaultQty: 3 },
        { name: "İnşaat / Tadilat Sonrası Temizlik", unit: "Alan (m²)", price: 55, defaultQty: 80 },
        { name: "Koltuk & Halı Yıkama", unit: "Adet / Takım", price: 950, defaultQty: 2 },
        { name: "Cam Temizliği", unit: "Adet Pencere", price: 150, defaultQty: 6 }
      ],
      "Tadilat & İnşaat": [
        { name: "Alçı Sıva", unit: "Alan (m²)", price: 100, defaultQty: 100 },
        { name: "Boya Badana", unit: "Alan (m²)", price: 110, defaultQty: 100 },
        { name: "Fayans & Seramik Döşeme", unit: "Alan (m²)", price: 240, defaultQty: 25 },
        { name: "Banyo / Mutfak Yenileme", unit: "Bölüm / Paket", price: 25000, defaultQty: 1 }
      ],
      "Nakliyat & Taşıma": [
        { name: "Evden Eve Nakliyat", unit: "Oda Sayısı", price: 4500, defaultQty: 3 },
        { name: "Parça Eşya Taşıma", unit: "Adet / Parça", price: 1400, defaultQty: 4 },
        { name: "Eşya Depolama", unit: "Ay", price: 3200, defaultQty: 1 }
      ],
      "Tamir & Usta İşleri": [
        { name: "Su Tesisatı Tamir / Montaj", unit: "İş / Nokta", price: 1100, defaultQty: 1 },
        { name: "Elektrik Tesisatı & Aydınlatma", unit: "İş / Nokta", price: 1000, defaultQty: 1 },
        { name: "Klima Montaj & Bakım", unit: "Adet Cihaz", price: 1750, defaultQty: 1 },
        { name: "Mobilya Kurulum & Marangoz", unit: "Adet Ürün", price: 850, defaultQty: 2 }
      ],
      "Özel Ders & Eğitim": [
        { name: "Matematik / Fen Özel Ders", unit: "Ders Saati", price: 750, defaultQty: 4 },
        { name: "İngilizce Özel Ders", unit: "Ders Saati", price: 700, defaultQty: 4 },
        { name: "Direksiyon Özel Ders", unit: "Ders Saati", price: 900, defaultQty: 4 }
      ],
      "Etkinlik & Organizasyon": [
        { name: "Fotoğraf & Video Çekimi", unit: "Saat", price: 2200, defaultQty: 3 },
        { name: "Doğum Günü / Davet Organizasyon", unit: "Kişi / Paket", price: 3500, defaultQty: 1 }
      ],
      "Kişisel & Evcil Hayvan": [
        { name: "Evde Saç / Makyaj Hizmeti", unit: "Kişi", price: 1500, defaultQty: 1 },
        { name: "Evcil Hayvan Bakımı / Gezdirme", unit: "Gün / Seans", price: 650, defaultQty: 3 }
      ]
    };

    const KEYS = {
      members: "hp_members_v3",
      requests: "hp_requests_v3",
      session: "hp_session_v3",
      adminAuth: "hp_admin_auth_v3"
    };

    function readList(key) {
      try { return JSON.parse(localStorage.getItem(key)) || []; }
      catch { return []; }
    }

    function writeList(key, val) {
      localStorage.setItem(key, JSON.stringify(val));
    }

    function isAdmin() {
      return sessionStorage.getItem(KEYS.adminAuth) === "1";
    }

    function cleanPhone(p) {
      return String(p || "").replace(/\D/g, "");
    }

    function esc(s) {
      return String(s || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function showAlert(id, text, ok) {
      const el = document.getElementById(id);
      el.textContent = text;
      el.className = "alert " + (ok ? "ok" : "err");
    }

    function initCategories() {
      const groups = Object.keys(CATEGORIES);
      const groupSel = document.getElementById("groupSelect");
      const filterSel = document.getElementById("filterGroup");
      const chips = document.getElementById("heroChips");

      groupSel.innerHTML = groups.map(g => `<option value="${esc(g)}">${esc(g)}</option>`).join("");
      filterSel.innerHTML = `<option value="">Tüm Kategoriler</option>` + groups.map(g => `<option value="${esc(g)}">${esc(g)}</option>`).join("");

      chips.innerHTML = groups.map((g, idx) =>
        `<button type="button" class="chip ${idx === 0 ? "active" : ""}" data-group="${esc(g)}" onclick="selectHeroCategory('${esc(g)}')">${esc(g)}</button>`
      ).join("");

      onGroupChange();
    }

    function selectHeroCategory(groupName) {
      document.getElementById("groupSelect").value = groupName;
      document.querySelectorAll("#heroChips .chip").forEach(c => {
        c.classList.toggle("active", c.dataset.group === groupName);
      });
      onGroupChange();
      switchTab("request");
    }

    function onGroupChange() {
      const groupName = document.getElementById("groupSelect").value;
      document.querySelectorAll("#heroChips .chip").forEach(c => {
        c.classList.toggle("active", c.dataset.group === groupName);
      });

      const list = CATEGORIES[groupName] || [];
      const srvSel = document.getElementById("serviceSelect");
      srvSel.innerHTML = list.map((s, i) => `<option value="${i}">${esc(s.name)}</option>`).join("");

      if (list[0]) {
        document.getElementById("qtyInput").value = list[0].defaultQty;
      }
      updateEstimate();
    }

    function getSelectedService() {
      const g = document.getElementById("groupSelect").value;
      const idx = Number(document.getElementById("serviceSelect").value || 0);
      return CATEGORIES[g]?.[idx] || { name: "Hizmet", unit: "Adet", price: 1000, defaultQty: 1 };
    }

    function updateEstimate() {
      const srv = getSelectedService();
      const qty = Math.max(1, Number(document.getElementById("qtyInput").value || 1));
      const total = qty * srv.price;

      document.getElementById("qtyLabel").textContent = `Miktar (${srv.unit})`;
      document.getElementById("unitInfo").textContent = `Birim Fiyat: ${srv.price.toLocaleString("tr-TR")} ₺ / ${srv.unit}`;
      document.getElementById("estimateText").textContent = `Tahmini Tutar: ${total.toLocaleString("tr-TR")} ₺`;
    }

    function createRequest(e) {
      e.preventDefault();
      const group = document.getElementById("groupSelect").value;
      const srv = getSelectedService();
      const qty = Math.max(1, Number(document.getElementById("qtyInput").value || 1));
      const city = document.getElementById("reqCity").value.trim();
      const name = document.getElementById("reqName").value.trim();
      const phone = document.getElementById("reqPhone").value.trim();
      const note = document.getElementById("reqNote").value.trim();

      if (cleanPhone(phone).length < 10) {
        showAlert("reqAlert", "Lütfen geçerli bir telefon numarası girin.", false);
        return;
      }

      const requests = readList(KEYS.requests);
      const newReq = {
        id: "TLP-" + Date.now().toString().slice(-6),
        group,
        service: srv.name,
        unit: srv.unit,
        qty,
        estimate: qty * srv.price,
        city,
        name,
        phone,
        note,
        status: "Teklif Bekleniyor",
        createdAt: new Date().toLocaleString("tr-TR"),
        offers: []
      };

      requests.unshift(newReq);
      writeList(KEYS.requests, requests);

      showAlert("reqAlert", `Talebiniz (${newReq.id}) oluşturuldu! Uzman paneline ve kayıtlar listesine eklendi.`, true);
      document.getElementById("reqNote").value = "";
      refreshAll();
    }

    function addOffer(reqId, formEl) {
      const proName = formEl.proName.value.trim();
      const price = Number(formEl.offerPrice.value);
      const days = formEl.offerDays.value.trim();
      const note = formEl.offerNote.value.trim();

      if (!proName || !price || price <= 0) return;

      const requests = readList(KEYS.requests);
      const target = requests.find(r => r.id === reqId);
      if (!target) return;

      target.offers.push({
        proName,
        price,
        days: days || "Belirtilmedi",
        note,
        createdAt: new Date().toLocaleString("tr-TR")
      });
      target.status = `${target.offers.length} Teklif Geldi`;

      writeList(KEYS.requests, requests);
      refreshAll();
    }

    function handleRegister(e) {
      e.preventDefault();
      const name = document.getElementById("regName").value.trim();
      const phone = document.getElementById("regPhone").value.trim();
      const role = document.getElementById("regRole").value;
      const specialty = document.getElementById("regSpecialty").value.trim();
      const city = document.getElementById("regCity").value.trim();
      const pass = document.getElementById("regPass").value;

      const norm = cleanPhone(phone);
      if (norm.length < 10) {
        showAlert("regAlert", "Lütfen geçerli bir telefon numarası girin.", false);
        return;
      }

      const members = readList(KEYS.members);
      if (members.some(m => cleanPhone(m.phone) === norm)) {
        showAlert("regAlert", "Bu telefon numarası ile zaten kayıtlı bir hesap var.", false);
        return;
      }

      const user = {
        id: Date.now(),
        name,
        phone,
        role,
        specialty,
        city,
        pass,
        verified: false,
        createdAt: new Date().toLocaleString("tr-TR")
      };

      members.unshift(user);
      writeList(KEYS.members, members);
      localStorage.setItem(KEYS.session, JSON.stringify(user));

      document.getElementById("registerForm").reset();
      showAlert("regAlert", `Üyeliğiniz oluşturuldu ve ${role} olarak giriş yapıldı.`, true);
      updateSessionUI();
      refreshAll();
    }

    function handleLogin(e) {
      e.preventDefault();
      const phone = cleanPhone(document.getElementById("loginPhone").value.trim());
      const pass = document.getElementById("loginPass").value;

      const members = readList(KEYS.members);
      const found = members.find(m => cleanPhone(m.phone) === phone && m.pass === pass);

      if (!found) {
        showAlert("loginAlert", "Telefon numarası veya şifre hatalı.", false);
        return;
      }

      localStorage.setItem(KEYS.session, JSON.stringify(found));
      showAlert("loginAlert", `Hoş geldiniz, ${found.name} (${found.role}).`, true);
      updateSessionUI();
    }

    function logout() {
      localStorage.removeItem(KEYS.session);
      updateSessionUI();
    }

    function updateSessionUI() {
      const label = document.getElementById("sessionLabel");
      const authBtn = document.getElementById("topAuthBtn");
      const logoutBtn = document.getElementById("topLogoutBtn");
      const adminBadge = document.getElementById("adminStatusBadge");

      adminBadge.style.display = isAdmin() ? "inline-block" : "none";

      try {
        const s = JSON.parse(localStorage.getItem(KEYS.session));
        if (s && s.name) {
          label.textContent = `${s.name} · ${s.role}`;
          authBtn.style.display = "none";
          logoutBtn.style.display = "inline-block";
          return;
        }
      } catch {}

      label.textContent = "Misafir Modu";
      authBtn.style.display = "inline-block";
      logoutBtn.style.display = "none";
    }

    function handleAdminLogin(e) {
      e.preventDefault();
      const pass = document.getElementById("adminPassInput").value;
      if (pass !== ADMIN_PASS) {
        showAlert("adminAlert", "Yönetici şifresi hatalı.", false);
        return;
      }
      sessionStorage.setItem(KEYS.adminAuth, "1");
      document.getElementById("adminPassInput").value = "";
      syncAdminView();
      updateSessionUI();
    }

    function lockAdmin() {
      sessionStorage.removeItem(KEYS.adminAuth);
      syncAdminView();
      updateSessionUI();
    }

    function syncAdminView() {
      const logged = isAdmin();
      document.getElementById("adminLoginCard").style.display = logged ? "none" : "block";
      document.getElementById("adminWorkspace").style.display = logged ? "block" : "none";
      if (logged) {
        renderAdminDashboard();
      }
    }

    function toggleVerifyMember(memberId) {
      if (!isAdmin()) return;
      const members = readList(KEYS.members);
      const m = members.find(x => x.id === memberId);
      if (m) m.verified = !m.verified;
      writeList(KEYS.members, members);
      refreshAll();
    }

    function deleteMember(memberId) {
      if (!isAdmin()) return;
      const members = readList(KEYS.members).filter(x => x.id !== memberId);
      writeList(KEYS.members, members);
      refreshAll();
    }

    function setRequestStatus(reqId, status) {
      if (!isAdmin()) return;
      const reqs = readList(KEYS.requests);
      const r = reqs.find(x => x.id === reqId);
      if (r) r.status = status;
      writeList(KEYS.requests, reqs);
      refreshAll();
    }

    function deleteRequest(reqId) {
      if (!isAdmin()) return;
      const reqs = readList(KEYS.requests).filter(x => x.id !== reqId);
      writeList(KEYS.requests, reqs);
      refreshAll();
    }

    function clearAllStorage() {
      if (!isAdmin()) return;
      if (!confirm("Tüm üye, talep ve teklif kayıtları silinecek. Emin misin?")) return;
      localStorage.removeItem(KEYS.members);
      localStorage.removeItem(KEYS.requests);
      localStorage.removeItem(KEYS.session);
      updateSessionUI();
      refreshAll();
    }

    function switchTab(tabName) {
      document.querySelectorAll(".nav-btn").forEach(b => b.classList.toggle("active", b.dataset.tab === tabName));
      document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
      document.getElementById("panel-" + tabName).classList.add("active");
      if (tabName === "admin") syncAdminView();
      refreshAll();
    }

    function refreshAll() {
      const reqs = readList(KEYS.requests);
      const mems = readList(KEYS.members);
      document.getElementById("openReqCount").textContent = reqs.length;
      document.getElementById("memberCountBadge").textContent = mems.length;
      renderProRequests();
      renderRecords();
      if (isAdmin()) renderAdminDashboard();
    }

    function renderProRequests() {
      const groupFilter = document.getElementById("filterGroup").value;
      const cityFilter = document.getElementById("filterCity").value.trim().toLowerCase();
      const listEl = document.getElementById("proRequestsList");

      let activeUser = null;
      try { activeUser = JSON.parse(localStorage.getItem(KEYS.session)); } catch {}

      const reqs = readList(KEYS.requests).filter(r => {
        const gOk = !groupFilter || r.group === groupFilter;
        const cOk = !cityFilter || r.city.toLowerCase().includes(cityFilter);
        return gOk && cOk;
      });

      if (!reqs.length) {
        listEl.innerHTML = `<p class="muted">Bu filtreye uygun açık talep bulunamadı.</p>`;
        return;
      }

      listEl.innerHTML = reqs.map(r => `
        <div class="item-card">
          <span class="badge b-cat">${esc(r.group)}</span>
          <span class="badge b-open">${esc(r.status)}</span>
          <div style="font-size:16px;font-weight:800;">${esc(r.service)} (${r.qty} ${esc(r.unit)}) — Tahmini ${Number(r.estimate).toLocaleString("tr-TR")} ₺</div>
          <div class="muted">Talep No: ${esc(r.id)} · Konum: ${esc(r.city)} · Müşteri: ${esc(r.name)} (${esc(r.phone)})</div>
          ${r.note ? `<div style="margin-top:6px;font-size:14px;">"${esc(r.note)}"</div>` : ""}

          <div class="offer-box">
            <strong style="font-size:13px;">Gelen Teklifler (${r.offers.length})</strong>
            ${r.offers.length ? r.offers.map(o => `
              <div class="offer-row">
                <strong>${esc(o.proName)}</strong> · <strong>${Number(o.price).toLocaleString("tr-TR")} ₺</strong> · Süre: ${esc(o.days)}
                ${o.note ? `<div class="muted">${esc(o.note)}</div>` : ""}
              </div>
            `).join("") : `<div class="muted" style="margin:4px 0 8px;">Henüz teklif verilmemiş.</div>`}

            <form onsubmit="event.preventDefault(); addOffer('${esc(r.id)}', this);" class="grid-2" style="margin-top:8px;">
              <input name="proName" type="text" required placeholder="Uzman / Usta Adı" value="${esc(activeUser?.name || "")}" />
              <input name="offerPrice" type="number" min="1" required placeholder="Teklif Tutarı (₺)" />
              <input name="offerDays" type="text" placeholder="Tahmini Süre (Örn: 1 gün / 2 saat)" />
              <input name="offerNote" type="text" placeholder="Kısa teklif notu" />
              <button class="btn btn-sm btn-blue" type="submit">Teklif Gönder</button>
            </form>
          </div>
        </div>
      `).join("");
    }

    function renderRecords() {
      const mems = readList(KEYS.members);
      const reqs = readList(KEYS.requests);
      const memEl = document.getElementById("membersContainer");
      const reqEl = document.getElementById("allRequestsContainer");

      memEl.innerHTML = mems.length ? mems.map(m => `
        <div class="item-card">
          <span class="badge b-role">${esc(m.role)}</span>
          ${m.verified ? `<span class="badge b-ver">Onaylı</span>` : ""}
          <strong>${esc(m.name)}</strong> · ${esc(m.phone)}
          <div class="muted">Uzmanlık/İlgi: ${esc(m.specialty)} · Bölge: ${esc(m.city)} · ${esc(m.createdAt)}</div>
        </div>
      `).join("") : `<p class="muted">Henüz kayıtlı üye yok.</p>`;

      reqEl.innerHTML = reqs.length ? reqs.map(r => `
        <div class="item-card">
          <span class="badge b-cat">${esc(r.group)}</span>
          <span class="badge b-open">${esc(r.status)}</span>
          <strong>${esc(r.service)}</strong> — ${Number(r.estimate).toLocaleString("tr-TR")} ₺ (${esc(r.city)})
          <div class="muted">Müşteri: ${esc(r.name)} (${esc(r.phone)}) · Teklif Sayısı: ${r.offers.length} · ${esc(r.createdAt)}</div>
        </div>
      `).join("") : `<p class="muted">Henüz talep oluşturulmamış.</p>`;
    }

    function renderAdminDashboard() {
      const mems = readList(KEYS.members);
      const reqs = readList(KEYS.requests);
      const totalOffers = reqs.reduce((acc, r) => acc + (r.offers?.length || 0), 0);
      const verifiedCount = mems.filter(m => m.verified).length;

      document.getElementById("statMembers").textContent = mems.length;
      document.getElementById("statVerified").textContent = verifiedCount;
      document.getElementById("statRequests").textContent = reqs.length;
      document.getElementById("statOffers").textContent = totalOffers;

      document.getElementById("adminMembersList").innerHTML = mems.length ? mems.map(m => `
        <div class="item-card">
          <span class="badge b-role">${esc(m.role)}</span>
          <span class="badge ${m.verified ? "b-ver" : "b-open"}">${m.verified ? "Onaylı Üye" : "Onay Bekliyor"}</span>
          <strong>${esc(m.name)}</strong> · ${esc(m.phone)} · <span class="muted">${esc(m.city)}</span>
          <div class="muted">Uzmanlık/İlgi: ${esc(m.specialty)} · Kayıt: ${esc(m.createdAt)}</div>
          <div class="actions-row">
            <button class="btn btn-sm btn-blue" onclick="toggleVerifyMember(${m.id})">${m.verified ? "Onayı Kaldır" : "Onayla"}</button>
            <button class="btn btn-sm btn-danger" onclick="deleteMember(${m.id})">Üyeyi Sil</button>
          </div>
        </div>
      `).join("") : `<p class="muted">Kayıtlı üye bulunmuyor.</p>`;

      document.getElementById("adminRequestsList").innerHTML = reqs.length ? reqs.map(r => `
        <div class="item-card">
          <span class="badge b-cat">${esc(r.group)}</span>
          <span class="badge b-open">${esc(r.status)}</span>
          <strong>${esc(r.id)} · ${esc(r.service)}</strong> — Tahmini ${Number(r.estimate).toLocaleString("tr-TR")} ₺
          <div class="muted">Müşteri: ${esc(r.name)} (${esc(r.phone)}) · Bölge: ${esc(r.city)} · Teklif: ${r.offers.length}</div>
          <div class="actions-row">
            <button class="btn btn-sm btn-outline" onclick="setRequestStatus('${esc(r.id)}', 'Onaylandı / Görüşülüyor')">Onaylandı Yap</button>
            <button class="btn btn-sm btn-outline" onclick="setRequestStatus('${esc(r.id)}', 'Tamamlandı')">Tamamlandı Yap</button>
            <button class="btn btn-sm btn-danger" onclick="deleteRequest('${esc(r.id)}')">Talebi Sil</button>
          </div>
        </div>
      `).join("") : `<p class="muted">Talep bulunmuyor.</p>`;
    }

    function seedDemoData() {
      const sampleMembers = [
        { id: 101, name: "Ayşe Kaya", phone: "0532 100 20 30", role: "Uzman / Usta", specialty: "Ev & İnşaat Sonrası Temizlik", city: "Balıkesir", pass: "1234", verified: true, createdAt: new Date().toLocaleString("tr-TR") },
        { id: 102, name: "Kerem Arslan", phone: "0533 400 50 60", role: "Uzman / Usta", specialty: "Matematik Özel Ders", city: "Balıkesir", pass: "1234", verified: false, createdAt: new Date().toLocaleString("tr-TR") }
      ];
      const sampleRequests = [
        {
          id: "TLP-1001",
          group: "Temizlik",
          service: "Ev Temizliği",
          unit: "Oda Sayısı",
          qty: 3,
          estimate: 3600,
          city: "Balıkesir / Karesi",
          name: "Zeynep Demir",
          phone: "0541 222 33 44",
          note: "Cumartesi sabah 09:00 uygun.",
          status: "Teklif Bekleniyor",
          createdAt: new Date().toLocaleString("tr-TR"),
          offers: []
        },
        {
          id: "TLP-1002",
          group: "Özel Ders & Eğitim",
          service: "Matematik / Fen Özel Ders",
          unit: "Ders Saati",
          qty: 4,
          estimate: 3000,
          city: "Balıkesir / Altıeylül",
          name: "Hakan Yılmaz",
          phone: "0505 777 88 99",
          note: "8. sınıf öğrencisi için hafta içi akşam saatleri.",
          status: "Teklif Bekleniyor",
          createdAt: new Date().toLocaleString("tr-TR"),
          offers: []
        }
      ];

      writeList(KEYS.members, sampleMembers);
      writeList(KEYS.requests, sampleRequests);
      refreshAll();
      alert("Örnek üyeler ve farklı kategorilerden talepler yüklendi.");
    }

    initCategories();
    updateSessionUI();
    refreshAll();
  </script>
</body>
</html>
