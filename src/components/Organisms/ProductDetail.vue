<template>
  <div class="product-detail-wrapper">
    
    <div class="container page-content">
      
      <!-- BREADCRUMB (Sayfa Yolu) -->
      <nav class="breadcrumb">
        <a href="#">Anasayfa</a>
        <span class="arrow">›</span>
        <a href="#">Makyaj</a>
        <span class="arrow">›</span>
        <a href="#">Dudak Makyajı</a>
        <span class="arrow">›</span>
        <a href="#">Dudak Kalemi</a>
        <span class="arrow">›</span>
        <span class="current">Emily Dudak Kalemi</span>
      </nav>

      <!-- ÜRÜN DETAY ALANI (GRID) -->
      <div class="product-grid">
        
        <!-- SOL KOLON: Ürün Görseli -->
        <div class="gallery-column">
          <div class="gallery-wrapper">
             <!-- Küçük Resim Önizlemesi -->
             <div class="thumbnail-list">
                <div class="thumbnail-item selected">
                   <img src="@/assets/product-emily.webp" alt="Thumbnail" class="thumbnail-img" />
                </div>
                <div class="thumbnail-item">
                   <img src="@/assets/product-emily.webp" alt="Thumbnail" class="thumbnail-img" />
                </div>
             </div>

             <div class="image-container">
                <!-- Sağ Üst İkonlar -->
                <div class="top-actions">
                  <button class="icon-btn share-btn">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#490E6F" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8"></path><polyline points="16 6 12 2 8 6"></polyline><line x1="12" y1="2" x2="12" y2="15"></line></svg>
                  </button>
                  <button class="icon-btn heart-btn">
                     <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#490E6F" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
                  </button>
                </div>

                <!-- ÜRÜN RESMİ -->
                <div 
                  class="product-img-bg" 
                  :style="{ backgroundImage: `url(${productImage})` }"
                ></div>

                <!-- Sağ Alt Zoom İkonu -->
                <button class="icon-btn zoom-btn">
                   <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#490E6F" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line><line x1="11" y1="8" x2="11" y2="14"></line><line x1="8" y1="11" x2="14" y2="11"></line></svg>
                </button>
                
                <!-- GALERİ NAVİGASYONU -->
                <div class="gallery-nav">
                   <span class="page-count">1-1</span>
                   <div class="nav-arrows">
                      <button class="nav-arrow prev" disabled>‹</button>
                      <button class="nav-arrow next" disabled>›</button>
                   </div>
                </div>
             </div>
          </div>
        </div>

        <!-- SAĞ KOLON: Ürün Bilgileri -->
        <div class="details-column">
          <!-- Marka ve Favori -->
          <div class="brand-row">
            <a href="#" class="brand-link">Emily</a>
            <div class="fav-status">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="#490E6F" class="filled-heart"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
              <span>Henüz favorilenmedi</span>
            </div>
          </div>

          <!-- Ürün Başlığı -->
          <h1 class="product-title">Emily Long Lasting Lip Pencil Dudak Kalemi <br> 203</h1>

          <!-- Yıldızlar -->
          <div class="rating-row">
            <div class="stars">
              <span v-for="n in 5" :key="n" class="star">★</span>
            </div>
            <span class="rating-score">(4.8)</span>
            <span class="review-count">508 Değerlendirme</span>
            <a href="#" class="review-link">Tüm Yorumları Görüntüle</a>
          </div>

          <!-- Öne Çıkan Özellikler -->
          <div class="features-section">
            <p class="features-title">ÖNE ÇIKAN ÖZELLİKLER</p>
            <div class="badges-row">
              <div class="badge"><span class="check-icon">✓</span> Vegan</div>
              <div class="badge"><span class="check-icon">✓</span> Cruelty Free</div>
              <div class="badge"><span class="check-icon">✓</span> Parabensiz</div>
              <div class="badge"><span class="check-icon">✓</span> Suya Dayanıklı</div>
            </div>
          </div>

          <!-- Fiyat -->
          <div class="price-area">
            100,00 TL
          </div>

          <!-- Aksiyon Butonları -->
          <div class="action-buttons">
            <button class="btn btn-outline">HEMEN AL</button>
            <button class="btn btn-filled">SEPETE EKLE</button>
          </div>

          <!-- Renk Seçenekleri -->
          <div class="color-options">
             <p class="color-title">RENK SEÇENEKLERİ (15 RENK)</p>
             <div class="colors-list">
                <div class="color-circle" style="background-color: #C85A65;"></div>
                <div class="color-circle selected" style="background-color: #B57858;"></div> 
                <div class="color-circle" style="background-color: #9E2A2F;"></div>
                <div class="color-circle" style="background-color: #C21E56;"></div>
                <div class="color-circle" style="background-color: #DC143C;"></div>
                <div class="color-circle" style="background-color: #F4A494;"></div>
                <div class="color-circle" style="background-color: #802A50;"></div>
                <div class="color-circle" style="background-color: #A06855;"></div>
                <div class="color-circle" style="background-color: #965555;"></div>
                <div class="color-circle" style="background-color: #6F2920;"></div>
                <div class="color-circle" style="background-color: #8B424D;"></div>
                <div class="color-circle" style="background-color: #3E140E;"></div>
                <div class="color-circle" style="background-color: #5D2924;"></div>
             </div>
             <p class="selected-color-name">203</p>
          </div>
        </div>
      </div>
      
      <!-- TAB MENÜSÜ -->
      <section class="product-tabs">
        <div class="tab-list full-width-tabs">
            <p 
              class="tab-item" 
              :class="{ active: activeTab === 'Ürün Özellikleri' }"
              @click="activeTab = 'Ürün Özellikleri'"
            >Ürün Özellikleri</p>
            <p 
              class="tab-item" 
              :class="{ active: activeTab === 'Yorumlar' }"
              @click="activeTab = 'Yorumlar'"
            >Yorumlar</p>
            <p 
              class="tab-item" 
              :class="{ active: activeTab === 'İade Koşulları' }"
              @click="activeTab = 'İade Koşulları'"
            >İade Koşulları</p>
            <p 
              class="tab-item" 
              :class="{ active: activeTab === 'Ödeme Seçenekleri' }"
              @click="activeTab = 'Ödeme Seçenekleri'"
            >Ödeme Seçenekleri</p>
            <p 
              class="tab-item" 
              :class="{ active: activeTab === 'Tedarikçi Bilgileri' }"
              @click="activeTab = 'Tedarikçi Bilgileri'"
            >Tedarikçi Bilgileri</p>
        </div>

        <!-- TAB İÇERİK ALANI -->
        <div class="tab-content">
            
            <!-- Ürün Özellikleri İçeriği -->
            <div v-if="activeTab === 'Ürün Özellikleri'" class="features-tab-content">
                
                <!-- 1. AÇIKLAMA METNİ -->
                <p class="features-text">
                    Özel formüllü, yüksek kaliteli dudak kalemleri, zengin ve modern renk alternatifleriyle.
                </p>

                <!-- 2. BİLGİLENDİRME KUTUSU (Ünlem) -->
                <div class="disclaimer-box">
                    <div class="info-icon-wrapper">
                        <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#C88EC9" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="16" x2="12" y2="12"></line><line x1="12" y1="8" x2="12.01" y2="8"></line></svg>
                    </div>
                    <p class="disclaimer-text">
                        Ürün görselleri stüdyo ortamında, profesyonel ışıklandırma ile çekilmiştir. Bu nedenle, ekran parlaklığı, çözünürlük ve cihaz ayarlarına bağlı olarak ürünün renk ve ambalaj tonlarında farklılıklar oluşabilir. Sipariş verdiğiniz ürün ve ambalaj, görsellerdekiyle aynı renkte olmakla birlikte ton farkları yaşanması mümkündür.
                    </p>
                </div>
                
                <!-- 3. ÜRÜN ÖZELLİKLERİ TABLOSU -->
                <div class="specs-table-wrapper">
                    <div class="specs-table">
                        <div class="spec-row">
                            <div class="spec-key">Ürün Kodu</div>
                            <div class="spec-value">11001078</div>
                        </div>
                        <div class="spec-row">
                            <div class="spec-key">Ürün Barkodu</div>
                            <div class="spec-value">8691190522032</div>
                        </div>
                        <div class="spec-row">
                            <div class="spec-key">Renk Tonu</div>
                            <div class="spec-value">Turuncu</div>
                        </div>
                        <div class="spec-row">
                            <div class="spec-key">Ürün Tipi</div>
                            <div class="spec-value">Asansörsüz</div>
                        </div>
                        <div class="spec-row">
                            <div class="spec-key">Çeşit</div>
                            <div class="spec-value">Tekli</div>
                        </div>
                        <div class="spec-row">
                            <div class="spec-key">Renk Kodu</div>
                            <div class="spec-value">203</div>
                        </div>
                        <div class="spec-row">
                            <div class="spec-key">Menşei</div>
                            <div class="spec-value">Türkiye</div>
                        </div>
                    </div>
                </div>

                <!-- 4. ANAHTAR KELİMELER (Yan yana durması için flex yapısını koruyoruz) -->
                <div class="keywords-section">
                    <p class="keywords-title">ANAHTAR KELİMELER</p>
                    <div class="keyword-chips">
                        <div class="keyword-chip">Doğal Görünüm</div>
                        <div class="keyword-chip">Doğal Bitişli Dudak Kalemi</div>
                        <div class="keyword-chip">Waterproof Lip Pencil</div>
                        <div class="keyword-chip">Lipliner</div>
                    </div>
                </div>

            </div>

            <!-- Diğer Tablar İçin Boş Alanlar -->
            <div v-else class="other-tab-content">
                <p>{{ activeTab }} içeriği hazırlanıyor...</p>
            </div>

        </div>
      </section>

    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue';
import productEmily from '@/assets/product-emily.webp';

const productImage = productEmily;

// Aktif sekme durumu
const activeTab = ref('Ürün Özellikleri');
</script>

<style scoped>
/* --- GENEL YAPI --- */
.product-detail-wrapper {
  width: 100%;
  background-color: #FFFFFF;
  font-family: Arial, Helvetica, sans-serif;
  min-height: 100vh; 
}

.container {
  width: 95%;
  max-width: 1250px;
  margin: 0 auto;
}

.page-content {
  padding-bottom: 60px;
}

/* --- BREADCRUMB --- */
.breadcrumb {
  padding: 20px 0;
  font-size: 12px;
  color: #555;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}

.breadcrumb a {
  text-decoration: none;
  color: #360A52; /* Mor link */
  font-weight: normal;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

.breadcrumb .arrow {
  margin: 0 10px;
  color: #999;
  font-size: 12px;
}

.breadcrumb .current {
  color: #360A52;
  font-weight: bold;
}

/* --- GRID YAPISI --- */
.product-grid {
  display: grid;
  grid-template-columns: 1fr 1fr; /* İki eşit kolon */
  gap: 40px;
  margin-top: 10px;
}

/* --- SOL KOLON (GALERİ) --- */
.gallery-column {
  position: relative;
  display: flex;
  gap: 15px; 
}

.gallery-wrapper {
    display: flex;
    gap: 15px;
    width: 100%;
}

.thumbnail-list {
   display: flex;
   flex-direction: column;
   gap: 8px;
   width: 60px; 
   flex-shrink: 0;
}

.thumbnail-item {
   width: 100%;
   height: 60px;
   border: 1px solid #E5E7EB;
   border-radius: 4px;
   cursor: pointer;
   display: flex;
   align-items: center;
   justify-content: center;
   transition: border 0.2s;
   background-color: #fff;
}

.thumbnail-item.selected {
   border-color: #490E6F; 
}

.thumbnail-img {
   width: 80%;
   height: 80%;
   object-fit: contain;
}

.image-container {
  width: 100%;
  height: 600px; 
  border: 1px solid #E5E7EB;
  border-radius: 8px;
  position: relative;
  background-color: #fff;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden; 
}

.product-img-bg {
  width: 100%;
  height: 100%;
  background-position: center;
  background-repeat: no-repeat;
  background-size: contain; 
}

.top-actions {
  position: absolute;
  top: 20px;
  right: 35px; 
  display: flex;
  flex-direction: column;
  gap: 15px;
  z-index: 10;
}

.icon-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background-color: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.2s;
}

.icon-btn:hover {
  background-color: #f9f9f9;
}

.zoom-btn {
  position: absolute;
  bottom: 20px;
  right: 20px;
  z-index: 10;
}

.gallery-nav {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  align-items: center;
  margin-left: 32px; 
  gap: 10px;
  z-index: 10;
}

.page-count {
  color: #C88EC9; 
  font-weight: 600;
  font-size: 14px;
  padding-right: 5px;
}

.nav-arrows {
  display: flex;
  gap: 5px;
}

.nav-arrow {
  width: 36px;
  height: 36px;
  border: 1px solid #E5E7EB;
  background-color: #FCF8FB; 
  color: #490E6F;
  font-size: 18px;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.nav-arrow:hover:not(:disabled) {
  background-color: #E5E7EB;
}

.nav-arrow:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* --- SAĞ KOLON (BİLGİLER) --- */
.details-column {
  padding-top: 10px;
}

.brand-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.brand-link {
  color: #360A52;
  font-weight: bold;
  text-decoration: underline;
  font-size: 16px;
}

.fav-status {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #490E6F;
}

.product-title {
  font-size: 32px;
  color: #280051;
  font-weight: 600;
  margin: 0 0 20px 0;
  line-height: 1.3;
}

.rating-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 30px;
  font-size: 13px;
}

.stars {
  color: #FDC200;
  font-size: 18px;
  letter-spacing: 2px;
}

.rating-score { color: #737373; }
.review-count { color: #333; }

.review-link {
  color: #490E6F;
  text-decoration: underline;
  font-weight: 600;
}

.features-section {
  margin-bottom: 30px;
}

.features-title {
  font-size: 12px;
  color: #999;
  margin-bottom: 10px;
  text-transform: uppercase;
  font-weight: 600;
}

.badges-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.badge {
  border: 1px solid #E5E7EB;
  border-radius: 20px;
  padding: 8px 16px;
  font-size: 13px;
  color: #360A52;
  display: flex;
  align-items: center;
  gap: 6px;
  font-weight: 500;
}

.check-icon { color: #A242A4; font-size: 14px; }

.price-area {
  font-size: 36px;
  color: #280051;
  font-weight: 700;
  margin-bottom: 25px;
}

.action-buttons {
  display: flex;
  gap: 20px;
  margin-bottom: 40px;
}

.btn {
  flex: 1;
  height: 56px;
  border-radius: 8px;
  font-weight: bold;
  font-size: 15px;
  cursor: pointer;
  transition: all 0.2s;
  letter-spacing: 0.5px;
}

.btn-outline {
  background-color: white;
  border: 1px solid #490E6F;
  color: #490E6F;
}

.btn-outline:hover { background-color: #fdfdfd; }

.btn-filled {
  background-color: #490E6F;
  border: none;
  color: white;
}

.btn-filled:hover { background-color: #360655; }

.color-options { padding-top: 10px; }

.color-title {
  font-size: 12px;
  color: #999;
  margin-bottom: 15px;
  font-weight: 600;
  text-transform: uppercase;
}

.colors-list {
  display: flex;
  flex-wrap: nowrap; 
  overflow-x: auto;
  gap: 10px;
  margin-bottom: 15px;
  padding-bottom: 5px;
}

.color-circle {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  cursor: pointer;
  border: 2px solid transparent;
  box-sizing: border-box;
  flex-shrink: 0; 
}

.color-circle.selected { position: relative; }
.color-circle.selected::after {
  content: '';
  position: absolute;
  top: -4px;
  left: -4px;
  right: -4px;
  bottom: -4px;
  border: 1px solid #490E6F;
  border-radius: 50%;
}

.selected-color-name {
  font-size: 14px;
  color: #280051;
  font-weight: 600;
  margin-top: 5px;
}

/* --- TAB MENÜ STİLİ --- */
.product-tabs {
    margin-top: 50px;
    width: 100%;
    margin: 50px auto 0;
}

.tab-list {
    width: 95%; 
    max-width: 1250px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    border-bottom: 1px solid #E5E7EB;
}

.tab-item {
    font-size: 14px;
    font-weight: 600;
    color: #360A52;
    cursor: pointer;
    padding: 15px 20px;
    position: relative;
    white-space: nowrap;
    transition: color 0.2s;
}

.tab-item:hover {
    color: #490E6F;
}

.tab-item.active {
    color: #490E6F;
}

.tab-item.active::after {
    content: '';
    position: absolute;
    bottom: -1px; 
    left: 0;
    width: 100%;
    height: 3px;
    background-color: #C88EC9; 
}

/* --- TAB İÇERİK ALANI --- */
.tab-content {
    width: 95%;
    max-width: 1250px;
    margin: 40px auto;
}

.features-tab-content {
    display: flex;
    flex-direction: column;
    align-items: flex-start; /* Tüm içeriği sola hizala */
}

/* 1. AÇIKLAMA METNİ */
.features-text {
    font-size: 16px;
    color: #280051;
    line-height: 1.6;
    margin-bottom: 20px; 
    order: 1; 
}

/* 2. BİLGİLENDİRME KUTUSU (Ünlem) */
.disclaimer-box {
    display: flex;
    gap: 15px;
    align-items: center; 
    width: 100%; 
    margin-bottom: 40px;
    padding-top: 10px;
    order: 2; 
}

.info-icon-wrapper {
    flex-shrink: 0;
}

.disclaimer-text {
    font-size: 13px;
    color: #490E6F;
    line-height: 1.5;
    margin: 0; 
}

/* 3. ÜRÜN ÖZELLİKLERİ TABLOSU */
.specs-table-wrapper {
    width: 50%; 
    order: 3; /* Tablo 3. sırada */
    margin-bottom: 40px;
}

.specs-table {
  width: 100%; 
  border: 1px solid #E5E7EB;
  margin-bottom: 0; 
}

.spec-row {
  display: flex;
  border-bottom: 1px solid #E5E7EB;
  min-height: 45px; 
}

.spec-row:last-child {
  border-bottom: none;
}

.spec-key {
  width: 50%; 
  padding: 10px 15px;
  font-weight: 700;
  color: #360A52; 
  font-size: 14px;
  display: flex;
  align-items: center;
  justify-content: flex-start; 
  border-right: 1px solid #E5E7EB;
  background-color: #fff; 
  text-align: left;
}

.spec-value {
  width: 50%; 
  padding: 10px 15px;
  color: #A242A4; 
  font-size: 14px;
  display: flex;
  align-items: center;
  justify-content: flex-start; 
  text-align: left;
}


/* 4. ANAHTAR KELİMELER KISMI (EN ALTTA, TABLONUN ALTINDA) */
.keywords-section {
    width: 50%; 
    order: 4; /* En son sırada */
    
    display: flex;
    flex-direction: column;
    align-items: flex-start;
}

.keywords-title {
    font-size: 12px;
    color: #C88EC9; /* Açık mor başlık */
    font-weight: 700;
    margin-bottom: 15px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.keyword-chips {
    /* KRİTİK: Yan yana durmasını sağlamak için flex ayarları */
    display: flex;
    flex-wrap: nowrap; /* Alt alta inmeyi KESİNLİKLE engelle */
    gap: 10px;
    width: 100%; 
    justify-content: flex-start; /* Soldan başlasın */
    overflow-x: hidden; /* Kaydırmayı gizle */
}

.keyword-chip {
    padding: 10px 15px;
    border: 1px solid #C88EC9; 
    border-radius: 8px; 
    background-color: #fff; 
    font-size: 14px;
    font-weight: 600;
    color: #360A52; /* Koyu mor yazı */
    white-space: nowrap; /* Metnin kırılmasını engelle */
    cursor: pointer;
    transition: all 0.2s;
    
    /* Yan yana durması için zorluyoruz */
    flex-grow: 0; 
    flex-shrink: 0; 
    text-align: center;
    justify-content: center;
    display: flex;
}

.keyword-chip:hover {
    background-color: #F8F8F8;
}

.other-tab-content {
    padding: 20px;
    color: #777;
    text-align: center;
    font-style: italic;
}

/* Mobil Uyumluluk */
@media (max-width: 992px) {
  .product-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  /* Mobilde tüm alanlar tam genişlikte yer alsın */
  .specs-table-wrapper, .keywords-section {
    width: 100%; 
  }
  
  /* Mobilde anahtar kelimeler alt alta insin */
  .keyword-chips {
     flex-wrap: wrap; 
     overflow-x: hidden; 
  }
  
  .keyword-chip {
    flex-basis: auto; 
  }
}
</style>