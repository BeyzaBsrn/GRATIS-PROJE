<template>
  <footer class="footer-wrapper">
    <div class="container">
      
      <!-- ÜST KISIM: Linkler Grid Yapısı -->
      <div class="footer-grid">
        
        <!-- 1. Sütun -->
        <div class="footer-col">
          <h4>Tüm Kategoriler</h4>
          <ul>
            <li><a href="#">Makyaj</a></li>
            <li><a href="#">Cilt Bakım</a></li>
            <li><a href="#">Saç Bakım</a></li>
            <li><a href="#">Parfüm & Deodorant</a></li>
            <li><a href="#">Erkek Bakım</a></li>
            <li><a href="#">Kişisel Bakım</a></li>
            <li><a href="#">Anne & Bebek</a></li>
            <li><a href="#">Ev & Yaşam</a></li>
            <li><a href="#">Moda & Aksesuar</a></li>
            <li><a href="#">Süpermarket</a></li>
            <li><a href="#">Elektrikli Ürünler</a></li>
          </ul>
        </div>

        <!-- 2. Sütun -->
        <div class="footer-col">
          <h4>Kampanyalar</h4>
          <ul>
            <li><a href="#">Yaz Kampanyaları</a></li>
            <li><a href="#">Öne Çıkanlar</a></li>
            <li><a href="#">Size Özel Kampanyalar</a></li>
          </ul>

          <h4 class="spacer-top">Öne Çıkan Markalar</h4>
          <ul>
            <li><a href="#">LYKD</a></li>
            <li><a href="#">Beaulis</a></li>
            <li><a href="#">Benri</a></li>
            <li><a href="#">Bee Beauty</a></li>
            <li><a href="#">Eklips</a></li>
            <li><a href="#">wet n wild</a></li>
          </ul>
        </div>

        <!-- 3. Sütun -->
        <div class="footer-col">
          <h4>Gratis</h4>
          <ul>
            <li><a href="#">Mağazalarımız</a></li>
            <li><a href="#">Gratis Kart</a></li>
            <li><a href="#">Ürün Kataloğu</a></li>
            <li><a href="#">Hakkımızda</a></li>
            <li><a href="#">İletişim</a></li>
            <li><a href="#">Kariyer</a></li>
            <li><a href="#">Kurumsal Satış</a></li>
            <li><a href="#">İş Birliği</a></li>
          </ul>
        </div>

        <!-- 4. Sütun -->
        <div class="footer-col">
          <h4>Yardım ve Destek</h4>
          <ul>
            <li><a href="#">Üyelik</a></li>
            <li><a href="#">Ödeme</a></li>
            <li><a href="#">Sipariş ve Teslimat Süreci</a></li>
            <li><a href="#">İade, Ürün ve Şikayet</a></li>
            <li><a href="#">Tümü</a></li>
          </ul>

          <h4 class="spacer-top">Müşteri Hizmetleri</h4>
          <p class="phone-number">0 850 210 69 00</p>
        </div>

        <!-- 5. Sütun -->
        <div class="footer-col">
          <h4>Bizi Takip Edin</h4>
          <ul class="social-list">
            <li><a href="#">Facebook</a></li>
            <li><a href="#">Instagram</a></li>
            <li><a href="#">X</a></li>
            <li><a href="#">Youtube</a></li>
            <li><a href="#">TikTok</a></li>
          </ul>

          <h4 class="spacer-top">Uygulamalarımızı İndirin</h4>
          <div class="app-buttons">
             <!-- DÜZELTME: Senin dosya isimlerine göre .webp ve -icon eklendi -->
             <a href="#" class="store-link">
               <img src="@/assets/app-store-icon.webp" alt="App Store'dan İndirin" />
             </a>
             <a href="#" class="store-link">
               <img src="@/assets/play-store-icon.webp" alt="Google Play'den Alın" />
             </a>
          </div>
        </div>

      </div>

      <!-- ORTA KISIM -->
      <div class="footer-middle-row">
         
         <!-- Sol: Gratis Logosu (Webp formatında) -->
         <div class="footer-logo-area">
            <img src="@/assets/gratis-logo.webp" alt="Gratis" class="big-footer-logo" />
         </div>

         <!-- ORTA SAĞ: KATALOG ALANI -->
         <div class="catalog-container">
            
            <!-- Balon (SVG Kodu) -->
            <div class="bubble-box">
              <svg xmlns="http://www.w3.org/2000/svg" width="191" height="108" fill="none" viewBox="0 0 191 108">
                <path fill="#490E6F" fill-rule="evenodd" d="M173.647 19.119C143.34-1.133 83.782-6.018 40.623 8.199-2.534 22.423-12.956 50.374 17.346 70.628c10.915 7.291 25.62 12.574 41.983 15.71 0 0 15.97 2.276 14.249 9.318-.801 3.248-2.845 5.961-8.795 9.506l-.137.085c-.382.205-.658.567-.658.995 0 .646.55 1.191 1.286 1.191l.44-.06.539-.097c22.893-4.277 116.936-23.735 123.938-56.619 2.987-10.72-2.247-21.983-16.544-31.537Z" clip-rule="evenodd"></path>
              </svg>
              <p class="bubble-text">Gratis Kasım Ayı Kataloğu</p>
            </div>

            <!-- Katalog Resmi -->
            <!-- NOT: 'catalog-cover.webp' isminde kaydettiğin kız görseli -->
            <a href="#" class="catalog-link">
               <img src="@/assets/catalog-cover.webp" alt="Gratis Katalog" class="catalog-img" />
            </a>
         </div>

         <!-- Sağ En Köşe: ETBİS Karekod (DÜZELTME: .webp formatı) -->
         <div class="etbis-area">
            <img src="@/assets/etbis-icon.webp" alt="ETBİS" class="etbis-img" />
         </div>

      </div>

      <!-- ALT KISIM -->
      <div class="footer-bottom">
         <ul class="bottom-links">
            <li><a href="#">Gizlilik ve Çerez</a></li>
            <li><a href="#">Kullanım Koşulları</a></li>
            <li><a href="#">Bilgi Toplumu Hizmetleri</a></li>
            <li><a href="#">Yasal Uyarı KVKK Aydınlatma Metni</a></li>
         </ul>
      </div>

    </div>
  </footer>
</template>

<style scoped>
/* --- GENEL AYARLAR --- */
.footer-wrapper {
  width: 100%;
  background-color: white;
  font-family: Arial, Helvetica, sans-serif;
  border-top: 1px solid #eee;
  padding-top: 40px;
  padding-bottom: 20px;
  color: #333;
}

.container {
  width: 95%;
  max-width: 1250px;
  margin: 0 auto;
}

/* --- GRID YAPISI --- */
.footer-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 20px;
  margin-bottom: 60px;
}

.footer-col h4 {
  font-size: 14px;
  font-weight: bold;
  color: var(--gratis-dark, #490e6f);
  margin-bottom: 15px;
}

.footer-col ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-col li {
  margin-bottom: 10px;
}

.footer-col a {
  font-size: 13px;
  color: #555;
  text-decoration: none;
  transition: color 0.2s;
}

.footer-col a:hover {
  color: var(--gratis-dark, #490e6f);
  text-decoration: underline;
}

.spacer-top { margin-top: 30px; }

.phone-number {
  font-size: 18px;
  color: var(--gratis-dark, #490e6f);
  font-weight: bold;
}

.app-buttons {
  display: flex;
  flex-direction: column;
  gap: 10px;
  align-items: flex-start;
}

.store-link img {
  height: 40px;
  width: auto;
  display: block;
}

/* --- ORTA KISIM --- */
.footer-middle-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 20px;
  padding-bottom: 40px;
  position: relative;
  min-height: 260px;
}

.big-footer-logo {
  height: 60px;
  object-fit: contain;
  align-self: flex-end;
  margin-bottom: 10px;
}

/* --- KATALOG ALANI --- */
.catalog-container {
  position: absolute;
  right: 250px; 
  bottom: 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 10;
}

/* Balon Kutusu */
.bubble-box {
  position: relative;
  width: 191px;
  height: 108px;
  margin-left: 80px;
  margin-bottom: -35px;
  z-index: 20;
}

/* Balon Yazısı */
.bubble-text {
  width: 149px;
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;
  text-align: center;
  font-size: 16px;
  line-height: 22.4px;
  color: #FFED00; /* Sarı Yazı */
  font-weight: bold;
  margin: 0;
}

.catalog-link {
  display: block;
  z-index: 10;
}

.catalog-img {
  width: 171px; 
  height: 239px;
  object-fit: cover;
  border-radius: 4px;
  transform: rotate(5deg);
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
  background-color: white;
  transition: transform 0.3s;
}

.catalog-img:hover {
  transform: rotate(0deg) scale(1.02);
}

/* --- ETBİS --- */
.etbis-area {
  margin-bottom: 10px;
  align-self: flex-end;
}

.etbis-img {
  width: 80px;
  height: auto;
  display: block;
}

/* --- ALT KISIM --- */
.footer-bottom {
  border-top: 1px solid #eee;
  padding-top: 20px;
}

.bottom-links {
  display: flex;
  list-style: none;
  gap: 30px;
  padding: 0;
  margin: 0;
}

.bottom-links a {
  font-size: 11px;
  color: #777;
  text-decoration: none;
}

/* MOBİL UYUMLULUK */
@media (max-width: 1024px) {
  .footer-grid {
    grid-template-columns: repeat(3, 1fr);
  }
  .catalog-container {
    right: 50px;
  }
}

@media (max-width: 768px) {
  .footer-grid { grid-template-columns: 1fr; text-align: center; }
  .app-buttons { align-items: center; }
  
  .footer-middle-row { 
    flex-direction: column; 
    align-items: center; 
    gap: 30px; 
    height: auto;
  }
  
  .catalog-container { 
    position: static; 
    margin: 20px 0;
    align-items: center;
  }
  
  .bubble-box {
    margin-left: 0;
  }
  
  .big-footer-logo {
    align-self: center;
  }
  
  .etbis-area {
    align-self: center;
  }
  
  .bottom-links { flex-wrap: wrap; justify-content: center; }
}
</style>