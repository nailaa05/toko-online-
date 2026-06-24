<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Azni Naila · Makeup Artist</title>
  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    /* Reset & dasar */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
      background: #f9f5f0;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 1.5rem;
    }

    /* Container utama: menampung login + card */
    .app-container {
      max-width: 820px;
      width: 100%;
    }

    /* ---------- HALAMAN LOGIN ---------- */
    .login-box {
      background: #ffffff;
      border-radius: 2.5rem;
      padding: 2.5rem 2rem 2.8rem;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.06);
      border: 1px solid rgba(230, 200, 180, 0.25);
      max-width: 440px;
      margin: 0 auto;
      text-align: center;
      transition: 0.3s;
    }

    .login-box .brand-icon {
      font-size: 3.8rem;
      color: #2c1810;
      background: #f2e5dc;
      width: 90px;
      height: 90px;
      line-height: 90px;
      border-radius: 60px;
      margin: 0 auto 0.8rem;
    }

    .login-box h2 {
      font-weight: 600;
      color: #2c1810;
      font-size: 1.9rem;
      letter-spacing: 1px;
      margin-bottom: 0.25rem;
    }

    .login-box .sub-login {
      color: #6b4c3a;
      margin-bottom: 1.8rem;
      font-weight: 400;
      font-size: 0.95rem;
    }

    .login-box input {
      width: 100%;
      padding: 0.9rem 1.2rem;
      margin: 0.5rem 0;
      border: 1.5px solid #e7d8ce;
      border-radius: 60px;
      font-size: 1rem;
      background: #fefcf9;
      transition: 0.2s;
      outline: none;
      font-family: inherit;
    }

    .login-box input:focus {
      border-color: #6b4c3a;
      background: #fffcf8;
      box-shadow: 0 0 0 3px rgba(107, 76, 58, 0.08);
    }

    .login-box .btn-login {
      width: 100%;
      padding: 0.9rem;
      background: #2c1810;
      color: #fef6ed;
      border: none;
      border-radius: 60px;
      font-weight: 600;
      font-size: 1.1rem;
      letter-spacing: 0.5px;
      cursor: pointer;
      transition: 0.2s;
      margin-top: 0.8rem;
      font-family: inherit;
    }

    .login-box .btn-login:hover {
      background: #4f2f1e;
      transform: scale(1.01);
    }

    .login-error {
      color: #b1553a;
      background: #fdeae5;
      padding: 0.6rem;
      border-radius: 60px;
      font-size: 0.9rem;
      margin-top: 0.7rem;
      display: none;
    }

    .login-error.show {
      display: block;
    }

    /* ---------- KARTU PROFIL (setelah login) ---------- */
    .card {
      background: #fefcf9;
      border-radius: 2.5rem;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
      padding: 2.2rem 2.5rem 2.8rem;
      border: 1px solid rgba(230, 200, 180, 0.2);
      display: none;  /* disembunyikan sampai login berhasil */
      animation: fadeIn 0.3s ease;
    }

    @keyframes fadeIn {
      0% { opacity: 0; transform: translateY(12px); }
      100% { opacity: 1; transform: translateY(0); }
    }

    .card.active {
      display: block;
    }

    /* header top */
    .header-top {
      display: flex;
      align-items: baseline;
      gap: 0.4rem;
      flex-wrap: wrap;
      margin-bottom: 0.3rem;
    }

    .brand-letters {
      font-size: 2.1rem;
      font-weight: 700;
      letter-spacing: 2px;
      color: #2c1810;
      text-transform: uppercase;
      background: #f2e5dc;
      padding: 0.1rem 0.9rem;
      border-radius: 60px;
      display: inline-block;
      line-height: 1.3;
    }

    .tagline-small {
      font-size: 1.1rem;
      font-weight: 400;
      color: #3e2a20;
      background: #f2e5dc;
      padding: 0.1rem 1rem;
      border-radius: 60px;
      display: inline-block;
      letter-spacing: 0.5px;
      margin-left: 4px;
    }

    .hero-section {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.8rem 1.2rem;
      margin-top: 0.8rem;
      margin-bottom: 1.2rem;
    }

    .avatar-frame {
      flex: 0 0 auto;
      background: #f2e5dc;
      border-radius: 40px;
      padding: 0.6rem 0.9rem;
      display: inline-flex;
      align-items: center;
      gap: 0.6rem;
    }

    .avatar-icon {
      font-size: 3.4rem;
      color: #2c1810;
      line-height: 1;
    }

    .avatar-name {
      font-size: 1.8rem;
      font-weight: 700;
      color: #2c1810;
      letter-spacing: 1px;
    }

    .title-badge {
      background: #2c1810;
      color: #fef6ed;
      font-weight: 600;
      font-size: 1rem;
      padding: 0.45rem 1.2rem;
      border-radius: 60px;
      letter-spacing: 0.5px;
      display: inline-block;
    }

    .sub-title {
      font-size: 1.1rem;
      font-weight: 500;
      color: #3a251c;
      background: #f2e5dc;
      padding: 0.3rem 1.2rem;
      border-radius: 60px;
      display: inline-block;
      margin-top: 0.2rem;
    }

    .info-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 0.9rem 1.8rem;
      background: #fcf7f2;
      padding: 1.2rem 1.6rem;
      border-radius: 60px;
      margin: 1.4rem 0 0.2rem;
      align-items: center;
      border: 1px solid #eee3da;
    }

    .info-item {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      font-size: 1rem;
      color: #2c1810;
      font-weight: 500;
    }

    .info-item i {
      font-size: 1.2rem;
      color: #6b4c3a;
      width: 1.4rem;
      text-align: center;
    }

    .info-item a {
      color: #2c1810;
      text-decoration: none;
      border-bottom: 1px dotted #c9b2a2;
    }

    .info-item a:hover {
      border-bottom: 2px solid #6b4c3a;
    }

    .academy-line {
      margin-top: 1.8rem;
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      justify-content: space-between;
      border-top: 2px dashed #e7d8ce;
      padding-top: 1.4rem;
    }

    .academy-name {
      font-size: 1.6rem;
      font-weight: 700;
      color: #2c1810;
      background: #f2e5dc;
      padding: 0.1rem 1.2rem;
      border-radius: 60px;
      display: inline-block;
    }

    .academy-sub {
      font-size: 1rem;
      font-weight: 400;
      color: #4f362a;
      background: #f2e5dc;
      padding: 0.2rem 1.2rem;
      border-radius: 60px;
      display: inline-block;
      letter-spacing: 0.5px;
    }

    .logout-area {
      margin-top: 1.2rem;
      text-align: right;
    }

    .btn-logout {
      background: transparent;
      border: 1.5px solid #dacbc1;
      color: #4f362a;
      padding: 0.3rem 1.2rem;
      border-radius: 60px;
      font-size: 0.85rem;
      font-weight: 500;
      cursor: pointer;
      transition: 0.2s;
      font-family: inherit;
    }

    .btn-logout:hover {
      background: #f2e5dc;
      border-color: #6b4c3a;
    }

    /* responsif */
    @media (max-width: 650px) {
      .card { padding: 1.5rem 1.2rem 1.8rem; }
      .brand-letters { font-size: 1.6rem; }
      .tagline-small { font-size: 0.9rem; margin-left: 0; }
      .avatar-name { font-size: 1.5rem; }
      .avatar-icon { font-size: 2.6rem; }
      .title-badge { font-size: 0.8rem; padding: 0.3rem 0.9rem; }
      .info-grid { padding: 0.9rem 1rem; gap: 0.5rem 1rem; }
      .info-item { font-size: 0.9rem; flex-wrap: wrap; }
      .academy-name { font-size: 1.3rem; }
      .academy-sub { font-size: 0.9rem; }
      .academy-line { flex-direction: column; align-items: flex-start; gap: 0.3rem; }
      .login-box { padding: 2rem 1.2rem; }
    }

    @media (max-width: 430px) {
      .brand-letters { font-size: 1.4rem; }
      .avatar-name { font-size: 1.2rem; }
      .title-badge { font-size: 0.7rem; padding: 0.2rem 0.7rem; }
      .sub-title { font-size: 0.9rem; padding: 0.2rem 1rem; }
      .info-item { font-size: 0.8rem; }
    }
  </style>
</head>
<body>
<div class="app-container">

  <!-- ====== LAYAR LOGIN ====== -->
  <div id="loginSection" class="login-box">
    <div class="brand-icon"><i class="fas fa-paint-brush"></i></div>
    <h2>Azni Naila</h2>
    <p class="sub-login"><i class="fas fa-lock" style="margin-right: 6px;"></i>Masuk ke profil</p>
    <form id="loginForm">
      <input type="email" id="loginEmail" placeholder="Email" value="azninaila9@gmail.com" required>
      <input type="password" id="loginPassword" placeholder="Password" required>
      <button type="submit" class="btn-login"><i class="fas fa-arrow-right" style="margin-right: 8px;"></i>Masuk</button>
      <div id="loginError" class="login-error">Email atau password salah. Coba lagi.</div>
    </form>
    <div style="margin-top: 1.2rem; font-size: 0.8rem; color: #b7a094;">
      <i class="fas fa-info-circle"></i> Gunakan email: azninaila9@gmail.com · password: rafaganteng
    </div>
  </div>

  <!-- ====== KARTU PROFIL (muncul setelah login) ====== -->
  <div id="profileCard" class="card">
    <!-- baris atas -->
    <div class="header-top">
      <span class="brand-letters">AZNI NAILA</span>
      <span class="tagline-small"><i class="fas fa-paint-brush" style="margin-right: 6px; opacity: 0.7;"></i>Belajaruntukjadi</span>
    </div>

    <!-- Hero -->
    <div class="hero-section">
      <div class="avatar-frame">
        <span class="avatar-icon"><i class="fas fa-user-circle"></i></span>
        <span class="avatar-name">Azni Naila</span>
      </div>
      <span class="title-badge"><i class="fas fa-star" style="margin-right: 8px;"></i>MakeUpArtistProfessional</span>
    </div>

    <!-- sub + lokasi -->
    <div style="display: flex; flex-wrap: wrap; align-items: center; gap: 0.6rem 0.8rem; margin-bottom: 0.4rem;">
      <span class="sub-title"><i class="fas fa-gem" style="margin-right: 8px; opacity: 0.7;"></i>JuleeTopperMakeUpAcademy</span>
      <span style="font-weight: 300; color: #4f362a; background: #f2e5dc; padding: 0.2rem 1rem; border-radius: 40px; font-size: 0.9rem;">
        <i class="fas fa-map-pin" style="margin-right: 6px;"></i>Jl. Libels Jaya
      </span>
    </div>

    <!-- info kontak -->
    <div class="info-grid">
      <div class="info-item">
        <i class="fas fa-phone-alt"></i>
        <a href="tel:+6285925807139">0859 2580 7139</a>
      </div>
      <div class="info-item">
        <i class="fas fa-envelope"></i>
        <a href="mailto:azninaila9@gmail.com">azninaila9@gmail.com</a>
      </div>
      <div class="info-item location-item">
        <i class="fas fa-location-dot"></i>
        <span>Jl. Libels Jaya</span>
      </div>
    </div>

    <!-- footer akademi -->
    <div class="academy-line">
      <span class="academy-name"><i class="fas fa-palette" style="margin-right: 8px; opacity: 0.7;"></i>JuleeTopper</span>
      <span class="academy-sub">MakeUp Academy</span>
      <span style="font-size: 0.8rem; color: #6b4c3a; background: #f2e5dc; padding: 0.2rem 1rem; border-radius: 40px; margin-left: 0.2rem;">
        <i class="fas fa-crown" style="margin-right: 5px;"></i>Pro
      </span>
    </div>

    <!-- logout & watermark -->
    <div class="logout-area">
      <button id="logoutBtn" class="btn-logout"><i class="fas fa-sign-out-alt" style="margin-right: 6px;"></i>Keluar</button>
    </div>
    <div style="margin-top: 0.6rem; display: flex; justify-content: flex-end; font-size: 0.7rem; letter-spacing: 1px; color: #b7a094; border-top: 1px solid #eee3da; padding-top: 0.7rem;">
      <span><i class="fas fa-heart" style="color: #b17f67; margin-right: 6px;"></i>Azni Naila · Makeup Artist</span>
    </div>
  </div>
</div>

<script>
  (function() {
    const loginSection = document.getElementById('loginSection');
    const profileCard = document.getElementById('profileCard');
    const loginForm = document.getElementById('loginForm');
    const loginError = document.getElementById('loginError');
    const logoutBtn = document.getElementById('logoutBtn');

    // Kredensial yang valid (email & password)
    const VALID_EMAIL = 'azninaila9@gmail.com';
    const VALID_PASSWORD = 'rafaganteng';

    // Cek apakah sudah login (sessionStorage)
    function checkLoginState() {
      const logged = sessionStorage.getItem('azni_logged_in');
      if (logged === 'true') {
        showProfile();
      } else {
        showLogin();
      }
    }

    function showProfile() {
      loginSection.style.display = 'none';
      profileCard.classList.add('active');
    }

    function showLogin() {
      loginSection.style.display = 'block';
      profileCard.classList.remove('active');
      loginError.classList.remove('show');
    }

    // Proses login
    loginForm.addEventListener('submit', function(e) {
      e.preventDefault();
      const email = document.getElementById('loginEmail').value.trim();
      const password = document.getElementById('loginPassword').value.trim();

      if (email === VALID_EMAIL && password === VALID_PASSWORD) {
        // simpan state
        sessionStorage.setItem('azni_logged_in', 'true');
        loginError.classList.remove('show');
        showProfile();
        // reset form (optional)
        loginForm.reset();
      } else {
        loginError.classList.add('show');
        // isi otomatis untuk memudahkan
        document.getElementById('loginEmail').value = VALID_EMAIL;
        document.getElementById('loginPassword').value = '';
        document.getElementById('loginPassword').focus();
      }
    });

    // Logout
    logoutBtn.addEventListener('click', function() {
      sessionStorage.removeItem('azni_logged_in');
      showLogin();
      // reset form ke default
      document.getElementById('loginEmail').value = VALID_EMAIL;
      document.getElementById('loginPassword').value = '';
      loginError.classList.remove('show');
    });

    // Inisialisasi state
    checkLoginState();

    // Jika user mencoba login dengan enter, sudah terhandle.
    // Tampilkan hint email di field saat halaman dimuat
    window.addEventListener('load', function() {
      if (loginSection.style.display !== 'none') {
        document.getElementById('loginEmail').value = VALID_EMAIL;
      }
    });

  })();
</script>

</body>
</html>
