<template>
  <header class="site-header">
    
    <!-- 1. KATMAN: ÜST BİLGİ ÇUBUĞU -->
    <div class="top-bar">
      <div class="container flex-between">
        <div class="left-text">
          81 İlde Mağazadan ÜCRETSİZ TESLİMAT Fırsatı
        </div>
        <div class="right-links">
           
          <!-- Gratis Beauty Linki -->
          <a href="#" class="brand-link beauty-link">
            <img src="@/assets/gratis-beauty-icon.png" alt="Gratis Beauty" class="beauty-icon">
            Gratis Beauty
          </a>
           
          <span class="separator">|</span>
          <a href="#" class="brand-link">Markalar</a>
          <span class="separator">|</span>
          <a href="#" class="brand-link">Kurumsal Satış</a>
        </div>
      </div>
    </div>

    <!-- 2. KATMAN: ANA HEADER ALANI -->
    <div class="main-bar">
      <div class="container main-grid">
        
        <!-- SOL: Logo -->
        <div class="logo-section">
          <Logo />
        </div>

        <!-- ORTA: Arama Kutusu -->
        <div class="search-section">
          <SearchBox />
        </div>

        <!-- SAĞ: Aksiyonlar -->
        <div class="actions-section">
          <UserAccountBox />

          <IconLink>
            <svg xmlns="http://www.w3.org/2000/svg" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
            </svg>
          </IconLink>

          <IconLink>
            <img src="@/assets/sepet-icon.png" alt="Sepetim" class="cart-icon-img" />
          </IconLink>
        </div>

      </div>
    </div>

    <!-- 3. KATMAN: MENÜ ŞERİDİ (TEK SATIR) -->
    <div class="nav-bar">
      <div class="container nav-container">
        <!-- Görseldeki gibi Baş Harfleri Büyük Yazıldı -->
        <a href="#" class="nav-link">Makyaj</a>
        <a href="#" class="nav-link">Cilt Bakım</a>
        <a href="#" class="nav-link">Saç Bakım</a>
        <a href="#" class="nav-link">Parfüm & Deodorant</a>
        <a href="#" class="nav-link">Erkek Bakım</a>
        <a href="#" class="nav-link">Kişisel Bakım</a>
        <a href="#" class="nav-link">Anne & Bebek</a>
        <a href="#" class="nav-link">Ev & Yaşam</a>
        <a href="#" class="nav-link">Moda & Aksesuar</a>
        <a href="#" class="nav-link">Süpermarket</a>
        <a href="#" class="nav-link">Elektrikli Ürünler</a>
      </div>
    </div>

  </header>
</template>

<script setup>
import Logo from '../Atoms/Logo.vue';
import IconLink from '../Atoms/IconLink.vue';
import SearchBox from '../Molecules/SearchBox.vue';
import UserAccountBox from '../Molecules/UserAccountBox.vue';
// NavMenu componentini kullanmıyoruz, direkt buraya yazdık (Atomik yapıyı bozmamak adına ilerde molecule yapılabilir ama şuan fix için buradayız)
</script>

<style scoped>
.header-wrapper {
  width: 100%;
  font-family: Arial, Helvetica, sans-serif;
}

.container {
  width: 95%; /* Kenar boşluklarını biraz azalttım ki sığsın */
  max-width: 1250px;
  margin: 0 auto;
}

/* --- 1. KATMAN (TOP BAR) --- */
.top-bar {
  background-color: #9F40AB;
  color: white;
  font-size: 11px; /* Biraz küçülttük */
  padding: 8px 0;
  font-weight: 700;
}

.flex-between {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.right-links { display: flex; align-items: center; gap: 15px; }

.brand-link { 
  color: white; 
  font-weight: bold; 
  text-decoration: none;
  display: flex;        
  align-items: center; 
  gap: 6px;            
}
.brand-link:hover { opacity: 0.9; }

.beauty-icon {
  width: 16px; 
  height: 16px; 
  object-fit: contain;
  margin-top: -2px; 
}

.separator { opacity: 0.5; }

/* --- 2. KATMAN (MAIN BAR) --- */
.main-bar {
  background-color: #6F257F; /* Görseldeki Koyu Mor */
  padding: 15px 0; 
}

.main-grid {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.logo-section { flex-shrink: 0; }

.search-section {
  flex-grow: 1;
  display: flex;
  justify-content: center; 
  max-width: 670px; 
}

.actions-section {
  display: flex;
  align-items: center;
  gap: 20px;
  flex-shrink: 0;
}

.cart-icon-img {
  width: 26px;
  height: 26px;
  object-fit: contain;
  filter: brightness(0) invert(1);
}

/* --- 3. KATMAN (NAV BAR - TEK SATIR) --- */
.nav-bar {
  background-color: white;
  border-bottom: 1px solid #eee;
  padding: 0; /* Paddingi sıfırladık, yüksekliği linklerle vereceğiz */
  height: 50px; /* Sabit yükseklik */
  display: flex;
  align-items: center;
}

.nav-container {
  display: flex;
  align-items: center;
  justify-content: space-between; /* Eşit aralıklarla yay */
  flex-wrap: nowrap; /* ASLA alt satıra inme */
  height: 100%;
  width: 100%;
  max-width: 1250px;
}

.nav-link {
  text-decoration: none;
  color: #360A52; /* GÖRSELDEKİ MOR */
  font-size: 14px; /* GÖRSELDEKİ BOYUT */
  font-weight: 700; /* Kalınlık */
  white-space: nowrap; /* Metinleri kırma */
  transition: color 0.2s;
  padding: 0 5px; /* Yanlardan hafif boşluk */
  letter-spacing: -0.2px; /* Sığması için harf aralığını çok az kıstık */
}

.nav-link:hover {
  color: #84329B; /* Hover rengi */
}

/* Mobil Uyumluluk */
@media (max-width: 1024px) {
  .nav-container {
    justify-content: flex-start;
    overflow-x: auto; /* Mobilde kaydırma */
    gap: 20px;
    padding: 0 15px;
  }
  .nav-container::-webkit-scrollbar { display: none; }
  
  .top-bar { display: none; } /* Mobilde üst barı gizle */
}
</style>