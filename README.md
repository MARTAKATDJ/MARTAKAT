<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MARTAKAT • Sunucu Paneli</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

    * { box-sizing: border-box; }
    
    /* Arka Plan İskelet Ayarı */
    body {
      margin: 0; padding: 0;
      font-family: 'Poppins', sans-serif;
      background-color: #579
; /* Resim gelmezse siyah kalsın */
      background-image: url('./arka.webp'); /* Başına ./ ekleyerek aynı klasörde olduğunu netleştirdik */
      background-position: center;
      background-size: cover;
      background-repeat: no-repeat;
      background-attachment: fixed;
      height: 100vh; overflow: hidden;
      display: flex; align-items: center; justify-content: center;
      position: relative;
    }
    body::before { content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0, 0, 0, 0.5); z-index: 1; }

    #top-nav {
      position: fixed; top: 0; left: 0; width: 100%;
      background: rgba(0, 0, 0, 0.9); padding: 10px 25px; 
      display: none; justify-content: space-between; align-items: center;
      z-index: 100; border-bottom: 2px solid #10b981;
    }
    .nav-links { display: flex; gap: 25px; }
    .nav-links a { color: white; text-decoration: none; font-weight: 700; font-size: 15px; text-transform: uppercase; cursor: pointer; }

    .user-area { text-align: right; }
    #user-display { color: #10b981; font-weight: 800; font-size: 16px; display: block; }
    .logout-btn { color: #ff4d4d; font-size: 11px; font-weight: 600; cursor: pointer; text-transform: uppercase; margin-top: 2px; display: inline-block; }

    #auth-nav { position: fixed; top: 30px; right: 30px; z-index: 10; }
    .btn-oturum { background: #10b981; color: white; padding: 15px 30px; border-radius: 10px; font-weight: 700; cursor: pointer; border: none; }

    .hero { position: relative; z-index: 2; text-align: center; color: white; }
    
    /* Logo İskelet Ayarı */
    .main-logo { 
      width: 220px; 
      height: auto; 
      margin-bottom: 20px; 
      display: block; 
      margin-left: auto; 
      margin-right: auto;
    }
    
    h1 { font-size: 32px; text-transform: uppercase; }

    #copy-ip-btn {
      position: fixed; bottom: 25px; left: 25px;
      background: #f3a61f; color: black;
      padding: 15px 25px; border-radius: 10px;
      font-weight: 800; border: none; cursor: pointer;
      display: none; z-index: 300;
    }

    .panel-overlay {
      display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0, 0, 0, 0.98); overflow-y: auto; z-index: 150; padding: 80px 20px; color: white;
    }
    .panel-content { width: 100%; max-width: 600px; margin: 0 auto; position: relative; }
    .close-btn { position: absolute; top: -50px; right: 0; color: white; font-size: 40px; cursor: pointer; }
    
    .rules-box { background: #222; border-radius: 15px; padding: 30px; border-left: 5px solid #10b981; margin-top: 20px; }
    .rules-box h2 { color: #10b981; margin: 20px 0 10px 0; text-align: center; font-size: 20px; text-transform: uppercase; }
    .rules-content { color: #ccc; line-height: 1.8; font-size: 15px; text-align: center; }

    .submit-btn { width: 100%; padding: 16px; background: #10b981; border: none; border-radius: 10px; color: white; font-weight: 700; cursor: pointer; margin-top: 20px; }

    .modal-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(18, 18, 18, 0.95); display: none; align-items: center; justify-content: center; z-index: 200; }
    .container { width: 90%; max-width: 400px; background: #1a1a1e; border-radius: 20px; padding: 35px; border: 1px solid #333; text-align: center; }
    .container img { width: 120px; height: auto; margin-bottom: 20px; }
    .auth-tabs { display: flex; margin-bottom: 20px; border-bottom: 1px solid #333; }
    .auth-tab { flex: 1; padding: 10px; text-align: center; color: #888; cursor: pointer; font-weight: 700; }
    .auth-tab.active { color: #10b981; border-bottom: 2px solid #10b981; }
    input { width: 100%; padding: 15px; margin: 8px 0; background: #111; border: 1px solid #333; border-radius: 10px; color: white; outline: none; }
    input:focus { border-color: #10b981; }
    .rules-hint { color: #ff4d4d; font-size: 13px; margin: 4px 0; display: block; text-align: left; }
  </style>
</head>
<body>

  <div id="top-nav">
    <div class="nav-links">
      <a onclick="showHome()">ANA SAYFA</a>
      <a onclick="showSupport()">DESTEK</a>
    </div>
    <div class="user-area">
      <span id="user-display"></span>
      <span class="logout-btn" onclick="logout()">OTURUMU KAPAT</span>
    </div>
  </div>

  <nav id="auth-nav">
    <button class="btn-oturum" onclick="openAuth()">OTURUM AÇ</button>
  </nav>

  <div class="hero">
    <img src="./logo.webp" alt="Logo" class="main-logo" onerror="console.log('Logo dosyası bulunamadı!')">
    <h1 id="welcome-msg">SUNUCUYA HOŞ GELDİN</h1>
  </div>

  <button id="copy-ip-btn" onclick="copyIP()">IP KOPYALA</button>

  <div id="support-panel" class="panel-overlay">
    <div class="panel-content">
      <span class="close-btn" onclick="showHome()">&times;</span>
      <h2 style="margin:0">DESTEK</h2>
      <button onclick="toggleTicketInput(true)" style="background:#03a9f4; color:white; border:none; padding:10px 20px; border-radius:5px; cursor:pointer; margin-top:10px;">TALEP AÇ</button>
      <div id="ticket-input-area" style="display:none; margin-top:20px;">
        <input type="text" id="ticket-text" placeholder="Sorununuz nedir?">
        <button class="submit-btn" onclick="addTicket()">GÖNDER</button>
      </div>
      <div id="ticket-list" style="margin-top:20px;"></div>
      <div style="text-align:center; margin-top:30px;">
        <a onclick="showRules()" style="color:#10b981; cursor:pointer; font-weight:700; text-decoration: none;">KURALLARI GÖR</a>
      </div>
    </div>
  </div>

  <div id="rules-panel" class="panel-overlay">
    <div class="panel-content">
      <span class="close-btn" onclick="showSupport()">&times;</span>
      <div class="rules-box">
        <div class="rules-content">
          Küfür/hakaret yasakdır/<br>
          Kan vahşet içermek yasak/<br>
          Boşuna destek açmak yasakdır/
        </div>
        <h2>SUNUCU</h2>
        <div class="rules-content">
          Hile ve exploit kalıcı ban sebebi<br>
          Dupe 2hafta ban<br>
          Küfür/hakaret 2hafta mute<br>
          Ailevi küfür sonsuz mute<br>
          Dini küfür sonsuz mute
        </div>
        <h2>YETKİLİ</h2>
        <div class="rules-content">
          Yetkililere küfür sonsuz mute<br>
          Yetkilileri boşuna mesğul etme 1gün ban<br>
          Uygunsuz içerikler sonsuz ban
        </div>
        <button class="submit-btn" onclick="showSupport()">KABUL EDİYORUM!</button>
      </div>
    </div>
  </div>

  <div class="modal-overlay" id="authModal">
    <div class="container">
      <img src="./logo.webp" alt="Logo" onerror="this.style.display='none'">
      <div class="auth-tabs">
        <div class="auth-tab active" id="tab-reg" onclick="switchTab('reg')">KAYDOL</div>
        <div class="auth-tab" id="tab-log" onclick="switchTab('log')">GİRİŞ YAP</div>
      </div>
      <div id="reg-form">
        <input type="text" id="reg-user" placeholder="Yeni Nickin">
        <input type="password" id="reg-pass" placeholder="Yeni Şifren">
        <span class="rules-hint" id="hint-len">• En az 12 karakter</span>
        <span class="rules-hint" id="hint-spec">• Rakam ve özel (@#₺_%)</span>
        <button class="submit-btn" onclick="handleAuth('reg')">KAYIT OL</button>
      </div>
      <div id="log-form" style="display:none;">
        <input type="text" id="log-user" placeholder="Nickin">
        <input type="password" id="log-pass" placeholder="Şifren">
        <button class="submit-btn" onclick="handleAuth('log')">GİRİŞ YAP</button>
      </div>
    </div>
  </div>

  <script>
    let tickets = JSON.parse(localStorage.getItem('myTickets')) || [];

    // İskelet Kontrolü: Resimler yüklendi mi?
    window.addEventListener('load', function() {
        const testImg = new Image();
        testImg.src = "./arka.webp";
        testImg.onerror = function() {
            console.error("HATA: arka.webp dosyası bulunamadı. Lütfen dosya adının küçük harf olduğundan ve HTML ile aynı klasörde olduğundan emin ol.");
        };
    });

    function copyIP() {
      const ip = "MARTAKATDJ.aternos.me";
      const el = document.createElement('textarea');
      el.value = ip;
      document.body.appendChild(el);
      el.select();
      document.execCommand('copy');
      document.body.removeChild(el);
      alert("IP Kopyalandı!");
    }

    function logout() {
      localStorage.removeItem('martakat_user');
      location.reload();
    }

    function switchTab(t) {
      document.getElementById('reg-form').style.display = t === 'reg' ? 'block' : 'none';
      document.getElementById('log-form').style.display = t === 'log' ? 'block' : 'none';
      document.getElementById('tab-reg').classList.toggle('active', t === 'reg');
      document.getElementById('tab-log').classList.toggle('active', t === 'log');
    }

    document.getElementById('reg-pass').addEventListener('input', function(e) {
      const v = e.target.value;
      document.getElementById('hint-len').style.color = v.length >= 12 ? '#10b981' : '#ff4d4d';
      document.getElementById('hint-spec').style.color = (/[@#₺_%]/.test(v) && /\d/.test(v)) ? '#10b981' : '#ff4d4d';
    });

    function openAuth() { document.getElementById('authModal').style.display = 'flex'; }
    function closeAuth() { document.getElementById('authModal').style.display = 'none'; }

    function handleAuth(mode) {
      const u = mode === 'reg' ? document.getElementById('reg-user').value : document.getElementById('log-user').value;
      const p = mode === 'reg' ? document.getElementById('reg-pass').value : document.getElementById('log-pass').value;
      if(mode === 'reg' && (p.length < 12 || !/[@#₺_%]/.test(p) || !/\d/.test(p))) return alert("Şifre kriterlere uymuyor!");
      if(!u) return alert("Kullanıcı adı girin!");
      localStorage.setItem('martakat_user', u);
      loginSuccess(u);
    }

    function loginSuccess(n) {
      closeAuth();
      document.getElementById('auth-nav').style.display = 'none';
      document.getElementById('top-nav').style.display = 'flex';
      document.getElementById('copy-ip-btn').style.display = 'block';
      document.getElementById('user-display').innerText = n.toUpperCase();
      document.getElementById('welcome-msg').innerText = "TEKRAR HOŞ GELDİN, " + n.toUpperCase();
    }

    function showHome() { document.querySelectorAll('.panel-overlay').forEach(p => p.style.display = 'none'); }
    function showSupport() { showHome(); document.getElementById('support-panel').style.display = 'block'; renderTickets(); }
    function showRules() { showHome(); document.getElementById('rules-panel').style.display = 'block'; }
    function toggleTicketInput(s) { document.getElementById('ticket-input-area').style.display = s ? 'block' : 'none'; }

    function addTicket() {
      const t = document.getElementById('ticket-text').value;
      if(!t) return;
      tickets.push({ id: Date.now(), msg: t });
      localStorage.setItem('myTickets', JSON.stringify(tickets));
      document.getElementById('ticket-text').value = '';
      toggleTicketInput(false);
      renderTickets();
    }

    function renderTickets() {
      const list = document.getElementById('ticket-list');
      list.innerHTML = tickets.map(t => `
        <div style="background:rgba(255,255,255,0.05); padding:10px; border-radius:8px; margin-bottom:5px; display:flex; justify-content:space-between;">
          <span>${t.msg}</span>
          <button onclick="deleteTicket(${t.id})" style="background:none; border:none; color:#ff4d4d; cursor:pointer;">SİL</button>
        </div>`).join('');
    }

    function deleteTicket(id) { tickets = tickets.filter(t => t.id !== id); localStorage.setItem('myTickets', JSON.stringify(tickets)); renderTickets(); }

    window.onload = () => { if(localStorage.getItem('martakat_user')) loginSuccess(localStorage.getItem('martakat_user')); };
  </script>
</body>
</html>
