<template>
  <div class="login-wrapper">
    <div class="login-content">
      
      <!-- ÜST KISIM: Form Alanı -->
      <div class="form-container">
        <!-- Logo Alanı -->
        <div class="logo-area">
          <img src="@/assets/gratis-logo.webp" alt="Gratis" class="login-logo" />
        </div>

        <!-- Başlık -->
        <h3 class="login-title">Giriş Yap / Üye Ol</h3>

        <!-- Alt Başlık -->
        <p class="login-desc">
          Telefon numaranızla giriş yapabilir ya da yeni bir hesap oluşturabilirsiniz.
        </p>

        <!-- Form Alanı -->
        <div class="form-group">
          <label class="input-label">Telefon Numaranız*</label>
          <input 
            type="text" 
            placeholder="0(5__ ) ___ __ __" 
            class="phone-input" 
          />
        </div>

        <!-- Yasal Metin -->
        <p class="legal-text">
          Kişisel verileriniz, Aydınlatma Metni’nde belirtilen amaç ve şartlar kapsamında işlenmektedir. 'Devam Et' butonuna tıklayarak <a href="#">Üyelik Sözleşmesi</a>'ni ve <a href="#">Aydınlatma Metni</a>'ni okuduğunuzu ve kabul ettiğinizi beyan etmiş olursunuz.
        </p>

        <!-- Buton -->
        <button class="submit-btn" disabled>
          DEVAM ET
        </button>
      </div>

      <!-- ALT KISIM: Footer Alanı (YENİ EKLENDİ) -->
      <div class="login-footer">
        <!-- Copyright -->
        <p class="copyright">Copyright © 2025, Gratis A.Ş.</p>
        
        <!-- Linkler -->
        <div class="footer-links">
          <a href="#">Gizlilik ve Çerez</a>
          <a href="#">Kullanım Koşulları</a>
          <a href="#">Bilgi Toplumu Hizmetleri</a>
          <a href="#">Yasal Uyarı KVKK Aydınlatma Metni</a>
        </div>

        <!-- ETBİS Karekod -->
        <div class="etbis-area">
          <!-- Footer'da kullandığımız ETBİS görselini burada da kullanıyoruz -->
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
.login-wrapper {
  width: 100%;
  min-height: 100vh; /* Sayfayı kaplasın */
  display: flex;
  justify-content: center;
  padding-top: 56px;
  padding-bottom: 56px;
  padding-left: 16px;
  padding-right: 16px;
  background-color: white;
  font-family: Arial, Helvetica, sans-serif;
}

.login-content {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between; /* Form üstte, footer altta kalsın */
}

/* --- FORM KISMI --- */
.form-container {
  width: 100%;
  max-width: 480px;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 80px; /* Footer ile arasına boşluk */
}

.logo-area {
  margin-bottom: 24px;
}

.login-logo {
  height: 40px;
  object-fit: contain;
}

.login-title {
  font-size: 28px;
  font-weight: 600;
  color: #A242A4;
  margin-bottom: 20px;
  text-align: center;
}

.login-desc {
  font-size: 16px;
  color: #490E6F;
  text-align: center;
  margin-bottom: 32px;
  line-height: 1.5;
}

.form-group {
  width: 100%;
  margin-bottom: 24px;
  text-align: left;
}

.input-label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: #360A52;
  margin-bottom: 8px;
}

.phone-input {
  width: 100%;
  height: 54px;
  padding: 0 16px;
  border: 2px solid #E5E7EB;
  border-radius: 8px;
  font-size: 16px;
  color: #333;
  outline: none;
  transition: border-color 0.3s;
}

.phone-input:focus {
  border-color: #490E6F;
}

.legal-text {
  font-size: 12px;
  color: #6B7280;
  text-align: center;
  line-height: 1.6;
  margin-bottom: 24px;
}

.legal-text a {
  color: #490E6F;
  font-weight: bold;
  text-decoration: underline;
}

.submit-btn {
  width: 100%;
  height: 54px;
  background-color: #F2E4F1;
  color: #490E6F;
  font-weight: bold;
  font-size: 16px;
  border: none;
  border-radius: 8px;
  cursor: not-allowed;
  transition: all 0.3s;
}

.submit-btn:not(:disabled) {
  background-color: #490E6F;
  color: white;
  cursor: pointer;
}

/* --- LOGIN FOOTER ALANI (YENİ) --- */
.login-footer {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 20px;
}

.copyright {
  font-size: 12px;
  color: #490E6F; /* Mor renk */
  font-weight: 500;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px; /* Linkler arası boşluk */
}

.footer-links a {
  font-size: 12px;
  color: #490E6F; /* Mor renk */
  text-decoration: none;
  font-weight: 500;
  transition: opacity 0.2s;
}

.footer-links a:hover {
  opacity: 0.8;
  text-decoration: underline;
}

.etbis-area {
  margin-top: 10px;
}

.etbis-img {
  width: 90px; /* Görseldeki boyuta yakın */
  height: auto;
}

/* Mobil Uyumluluk */
@media (max-width: 768px) {
  .footer-links {
    flex-direction: column; /* Mobilde alt alta */
    gap: 10px;
  }
}
</style>