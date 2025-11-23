<template>
  <div class="signup-wrapper">
    
    <!-- Sol Üst: Anasayfa Linki -->
    <div class="top-nav">
      <a href="/" class="home-link">Anasayfa</a>
    </div>

    <div class="signup-content">
      
      <!-- ORTA KISIM: Form Alanı -->
      <div class="form-container">
        <!-- Logo -->
        <div class="logo-area">
          <img src="@/assets/gratis-logo.webp" alt="Gratis" class="signup-logo" />
        </div>

        <!-- Başlık -->
        <h3 class="signup-title">Üye Olun</h3>

        <!-- Form -->
        <div class="form-group">
          <label class="input-label">Cep No*</label>
          <input 
            type="text" 
            placeholder="0(5__ ) ___ __ __" 
            class="phone-input" 
          />
        </div>

        <!-- Devam Butonu (Pasif) -->
        <button class="submit-btn" disabled>
          DEVAM
        </button>
      </div>

      <!-- ALT KISIM: Giriş Yap Yönlendirmesi -->
      <div class="login-redirect-area">
        <p class="redirect-text">GRATIS'E ÜYE MİSİNİZ?</p>
        <button class="login-btn">
          GİRİŞ YAP
        </button>
      </div>

      <!-- FOOTER (Login sayfasındaki gibi) -->
      <div class="signup-footer">
        <p class="copyright">Copyright © 2025, Gratis A.Ş.</p>
        <div class="footer-links">
          <a href="#">Gizlilik ve Çerez</a>
          <a href="#">Kullanım Koşulları</a>
          <a href="#">Bilgi Toplumu Hizmetleri</a>
          <a href="#">Yasal Uyarı KVKK Aydınlatma Metni</a>
        </div>
        <div class="etbis-area">
          <img src="@/assets/etbis-icon.webp" alt="ETBİS" class="etbis-img" />
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
// Script
</script>

<style scoped>
/* --- GENEL YAPI --- */
.signup-wrapper {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  padding-top: 40px; 
  padding-bottom: 40px;
  background-color: white;
  font-family: Arial, Helvetica, sans-serif;
}

/* --- ÜST NAVİGASYON (ANASAYFA) --- */
.top-nav {
  width: 100%;
  max-width: 1250px;
  padding: 0 20px;
  display: flex;
  justify-content: flex-start;
  position: absolute;
  top: 40px;
  left: 50%;
  transform: translateX(-50%);
}

.home-link {
  font-size: 12px;
  color: #490E6F; /* Gratis Moru */
  font-weight: bold;
  text-decoration: none;
}

.signup-content {
  width: 100%;
  max-width: 480px;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 60px; /* Logonun biraz aşağıda durması için */
}

/* --- FORM KISMI --- */
.form-container {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 60px;
}

.logo-area {
  margin-bottom: 40px;
}

.signup-logo {
  height: 45px;
  object-fit: contain;
}

.signup-title {
  font-size: 28px;
  font-weight: 500;
  color: #A242A4; /* Başlık Rengi */
  margin-bottom: 30px;
  text-align: center;
}

.form-group {
  width: 100%;
  margin-bottom: 20px;
  text-align: left;
}

.input-label {
  display: block;
  font-size: 13px;
  font-weight: 700;
  color: #360A52;
  margin-bottom: 8px;
}

.phone-input {
  width: 100%;
  height: 50px;
  padding: 0 16px;
  border: 1px solid #E5E7EB;
  border-radius: 6px;
  font-size: 14px;
  color: #333;
  outline: none;
  transition: border-color 0.3s;
}

.phone-input:focus {
  border-color: #490E6F;
}

.phone-input::placeholder {
  color: #9CA3AF;
}

/* DEVAM BUTONU */
.submit-btn {
  width: 100%;
  height: 50px;
  background-color: #F2E4F1; /* Pasif renk */
  color: white;
  font-weight: bold;
  font-size: 14px;
  border: none;
  border-radius: 6px;
  cursor: not-allowed;
  transition: all 0.3s;
  margin-top: 10px;
}

/* --- GİRİŞ YAP ALANI --- */
.login-redirect-area {
  width: 100%;
  text-align: center;
  margin-bottom: 80px;
}

.redirect-text {
  font-size: 11px;
  font-weight: bold;
  color: #490E6F;
  margin-bottom: 15px;
  text-transform: uppercase;
}

.login-btn {
  width: 100%;
  height: 50px;
  background-color: white;
  color: #490E6F;
  font-weight: bold;
  font-size: 14px;
  border: 1px solid #E5E7EB; /* İnce gri çerçeve */
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
}

.login-btn:hover {
  border-color: #490E6F;
}

/* --- FOOTER ALANI --- */
.signup-footer {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 15px;
  border-top: 1px solid #f0f0f0;
  padding-top: 20px;
}

.copyright {
  font-size: 11px;
  color: #490E6F;
  font-weight: 500;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
}

.footer-links a {
  font-size: 11px;
  color: #490E6F;
  text-decoration: none;
  font-weight: 500;
}

.footer-links a:hover {
  text-decoration: underline;
}

.etbis-img {
  width: 80px;
  height: auto;
}

/* Mobil Uyumluluk */
@media (max-width: 768px) {
  .top-nav {
    padding: 0 16px;
    top: 20px;
  }
  
  .signup-content {
    padding: 0 16px;
  }
  
  .footer-links {
    flex-direction: column;
    gap: 5px;
  }
}
</style>