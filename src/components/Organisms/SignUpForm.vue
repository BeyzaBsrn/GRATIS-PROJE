<template>
  <div class="signup-form-wrapper">
    
    <!-- YENİ EKLENEN ÜST KISIM (Anasayfa & Logo) -->
    <div class="top-header">
      <div class="header-inner">
        <!-- Sol: Anasayfa Linki -->
        <a href="/" class="home-link">Anasayfa</a>
        
        <!-- Orta: Logo -->
        <div class="logo-wrapper">
           <img src="@/assets/gratis-logo.webp" alt="Gratis" class="top-logo" />
        </div>
      </div>
    </div>

    <div class="form-content">
      
      <!-- Başlık -->
      <h3 class="form-title">Üye Bilgileri</h3>

      <!-- Form Alanları -->
      <form class="signup-form">
        
        <!-- Adınız -->
        <div class="form-group">
          <label class="input-label">Adınız*</label>
          <input 
            type="text" 
            placeholder="Adınızı giriniz" 
            class="text-input" 
          />
        </div>

        <!-- Soyadınız -->
        <div class="form-group">
          <label class="input-label">Soyadınız*</label>
          <input 
            type="text" 
            placeholder="Soyadınızı giriniz" 
            class="text-input" 
          />
        </div>

        <!-- E-Posta -->
        <div class="form-group">
          <label class="input-label">E-Posta Adresiniz*</label>
          <input 
            type="email" 
            placeholder="E-Posta adresinizi giriniz" 
            class="text-input" 
          />
        </div>

        <!-- Bilgilendirme Kutusu -->
        <div class="info-box">
          <div class="info-icon">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none">
              <circle cx="12" cy="12" r="11" stroke="#C69AD6" stroke-width="2"/>
              <path d="M12 7V7.01" stroke="#9F40AB" stroke-width="2" stroke-linecap="round"/>
              <path d="M12 11V17" stroke="#9F40AB" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </div>
          <p class="info-text">
            Siparişlerinizle ilgili bilgileri e-posta ile alabilmek için e-posta adresinizi doğrulayabilirsiniz.
          </p>
        </div>

        <!-- Telefon -->
        <div class="form-group">
          <label class="input-label">Telefon Numaranız*</label>
          <input 
            type="text" 
            placeholder="0(5__ ) ___ __ __" 
            class="text-input phone-input" 
          />
        </div>

        <!-- Doğum Tarihi -->
        <div class="form-group">
          <label class="input-label">Doğum Tarihiniz*</label>
          <input 
            type="text" 
            placeholder="GG.AA.YYYY" 
            class="text-input date-input" 
          />
        </div>

        <!-- Cinsiyet -->
        <div class="form-group">
          <label class="input-label">Cinsiyet*</label>
          <div class="radio-group">
            <label class="radio-container">
              <input type="radio" name="gender" value="kadin" checked>
              <span class="checkmark"></span>
              Kadın
            </label>
            <label class="radio-container">
              <input type="radio" name="gender" value="erkek">
              <span class="checkmark"></span>
              Erkek
            </label>
            <label class="radio-container">
              <input type="radio" name="gender" value="belirtmek-istemiyorum">
              <span class="checkmark"></span>
              Belirtmek İstemiyorum
            </label>
          </div>
        </div>

        <!-- ONAY KUTUCUKLARI -->
        <div class="checkbox-group">
          
          <!-- 1. Sözleşme -->
          <label class="checkbox-container">
            <input type="checkbox">
            <span class="checkbox-mark"></span>
            <span class="checkbox-text">
              <a href="#">Üyelik Sözleşmesi</a>'ni ve <a href="#">Aydınlatma Metni</a>'ni okudum, onaylıyorum.
            </span>
          </label>

          <!-- 2. SMS İzni -->
          <label class="checkbox-container">
            <input type="checkbox">
            <span class="checkbox-mark"></span>
            <span class="checkbox-text">
              Cep telefonu numarama SMS yoluyla ticari elektronik ileti gönderilmesine ve bu kapsamda hizmet alınan tedarikçiye aktarılmasına, telefon numaramın sosyal medya ortamlarında bana özel reklamların sunulması için sunucuları yurt dışında bulunan Facebook, Twitter ve Google firmalarına aktarılmasına açık rızam vardır.
            </span>
          </label>

          <!-- 3. E-posta İzni -->
          <label class="checkbox-container">
            <input type="checkbox">
            <span class="checkbox-mark"></span>
            <span class="checkbox-text">
              Elektronik postama ticari elektronik ileti gönderilmesine ve bu kapsamda hizmet alınan tedarikçiye eposta adresimin aktarılmasına, eposta adresimin sosyal medya ortamlarında bana özel reklamların sunulması için sunucuları yurt dışında bulunan Facebook, Twitter ve Google firmalarına aktarılmasına açık rızam vardır.
            </span>
          </label>

          <!-- 4. Arama İzni -->
          <label class="checkbox-container">
            <input type="checkbox">
            <span class="checkbox-mark"></span>
            <span class="checkbox-text">
              Cep telefonu numarama arama yoluyla ticari elektronik ileti gönderilmesine ve bu kapsamda hizmet alınan tedarikçiye telefon numaramın aktarılmasına, telefon numaramın sosyal medya ortamlarında bana özel reklamların sunulması için sunucuları yurt dışında bulunan Facebook, Twitter ve Google firmalarına aktarılmasına açık rızam vardır.
            </span>
          </label>

        </div>

        <!-- ÜYELİĞİMİ OLUŞTUR BUTONU -->
        <button class="submit-btn" disabled>
          ÜYELİĞİMİ OLUŞTUR
        </button>

      </form>

      <!-- ALT KISIM: Footer Alanı -->
      <div class="form-footer">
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
          <img src="@/assets/etbis-icon.webp" alt="ETBİS" class="etbis-img" />
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
// Form doğrulama mantığı buraya eklenebilir
</script>

<style scoped>
/* --- GENEL YAPI --- */
.signup-form-wrapper {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column; /* Alt alta dizilim */
  align-items: center;
  background-color: white;
  font-family: Arial, Helvetica, sans-serif;
  padding-bottom: 40px;
}

/* --- ÜST HEADER (ANASAYFA & LOGO) --- */
.top-header {
  width: 100%;
  padding: 20px 0;
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.header-inner {
  width: 95%;
  max-width: 1250px; /* Genel site genişliği */
  position: relative;
  display: flex;
  justify-content: center; /* Logoyu ortala */
  align-items: center;
}

.home-link {
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  font-size: 12px;
  color: #490E6F;
  font-weight: bold;
  text-decoration: none;
}

.logo-wrapper {
  /* Logo ortada kalsın */
}

.top-logo {
  height: 45px;
  object-fit: contain;
}

/* --- FORM İÇERİĞİ --- */
.form-content {
  width: 100%;
  max-width: 480px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.form-title {
  font-size: 28px;
  font-weight: 600;
  color: #A242A4;
  margin-bottom: 30px;
  text-align: center;
}

.signup-form {
  width: 100%;
  margin-bottom: 60px; 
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

.text-input {
  width: 100%;
  height: 54px;
  padding: 0 16px;
  border: 2px solid #E5E7EB;
  border-radius: 8px;
  font-size: 16px;
  color: #333;
  outline: none;
  transition: border-color 0.3s;
  background-color: transparent;
}

.text-input:focus {
  border-color: #490E6F;
}

.text-input::placeholder {
  color: #9CA3AF;
  font-weight: 400;
}

/* Info Box */
.info-box {
  width: 100%;
  background-color: white;
  border: 1px solid #EADCF3;
  border-radius: 12px;
  padding: 24px 16px;
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 24px;
}

.info-icon {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.info-text {
  font-size: 14px;
  color: #171717;
  line-height: 1.5;
  margin: 0;
  font-weight: 500;
}

/* --- RADIO BUTTONS --- */
.radio-group {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.radio-container {
  display: flex;
  align-items: center;
  position: relative;
  padding-left: 30px;
  cursor: pointer;
  font-size: 14px;
  color: #333;
  user-select: none;
}

.radio-container input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
}

.checkmark {
  position: absolute;
  top: 0;
  left: 0;
  height: 20px;
  width: 20px;
  background-color: white;
  border: 2px solid #360A52;
  border-radius: 50%;
}

.radio-container input:checked ~ .checkmark:after {
  content: "";
  position: absolute;
  display: block;
  top: 3px;
  left: 3px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #360A52;
}

/* --- CHECKBOXES --- */
.checkbox-group {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 30px;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
  position: relative;
  padding-left: 30px;
  cursor: pointer;
  font-size: 12px;
  color: #737373;
  line-height: 1.5;
  user-select: none;
}

.checkbox-container input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
}

.checkbox-mark {
  position: absolute;
  top: 2px;
  left: 0;
  height: 20px;
  width: 20px;
  background-color: white;
  border: 2px solid #360A52;
  border-radius: 4px;
}

.checkbox-container input:checked ~ .checkbox-mark:after {
  content: "";
  position: absolute;
  display: block;
  left: 6px;
  top: 2px;
  width: 6px;
  height: 10px;
  border: solid #360A52;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.checkbox-text a {
  color: #490E6F;
  text-decoration: underline;
  font-weight: 600;
}

/* --- BUTON --- */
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
  margin-top: 10px;
  text-transform: uppercase; 
}

.submit-btn:not(:disabled) {
  background-color: #490E6F;
  color: white;
  cursor: pointer;
}

/* --- FOOTER ALANI --- */
.form-footer {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 20px;
  padding-top: 20px;
}

.copyright {
  font-size: 12px;
  color: #490E6F;
  font-weight: 500;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}

.footer-links a {
  font-size: 12px;
  color: #490E6F;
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
  width: 90px;
  height: auto;
}

/* Mobil Uyumluluk */
@media (max-width: 768px) {
  .top-header {
    padding: 20px 16px;
  }

  .header-inner {
    justify-content: center;
  }

  /* Mobilde anasayfa linki logonun üzerine binmesin diye düzenleme yapılabilir,
     ama görseldeki gibi sol üstte kalması isteniyorsa absolute kalabilir. 
     Eğer sığmıyorsa: */
  /*
  .home-link {
    position: static;
    transform: none;
    margin-right: auto;
  }
  .header-inner {
    justify-content: space-between;
  }
  */

  .footer-links {
    flex-direction: column;
    gap: 10px;
  }
}
</style>