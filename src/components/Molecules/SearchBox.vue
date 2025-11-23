<template>
  <div class="search-container">
    <div class="search-box">
      <input 
        type="text" 
        placeholder="Ürün, kategori ya da marka adı ile arayın" 
        class="search-input"
      />
      <button class="search-btn">
        <!-- Gratis'in ikonuna benzer koyu mor büyüteç -->
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#490e6f" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="11" cy="11" r="8"></circle>
          <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
        </svg>
      </button>
    </div>
  </div>
</template>

<style scoped>
.search-container {
  width: 100%;
  /* Bilgisayarda (Large ekran) genişlik tam 667px olacak */
  max-width: 667px; 
}

.search-box {
  display: flex;
  align-items: center;
  background-color: transparent; /* bg-transparent */
  background-color: white; /* İç rengi beyaz olsun */
  
  /* KENARLIK AYARLARI (border-2 border-gray-200) */
  border: 2px solid #E5E7EB; 
  
  /* OVAL KÖŞELER (rounded-lg) */
  border-radius: 8px; 
  
  /* GÖLGE (shadow-[0_2px_2px_0_rgba(0,0,0,0.05)]) */
  box-shadow: 0 2px 2px 0 rgba(0,0,0,0.05);
  
  /* YÜKSEKLİK: Mobilde 40px (h-[40px]) */
  height: 40px; 
  
  /* İÇ BOŞLUK: p-4 */
  padding: 0 16px;
  
  position: relative;
  transition: all 0.3s ease-in-out;
}

/* MASAÜSTÜ AYARLARI (lg: ...) */
@media (min-width: 1024px) {
  .search-box {
    /* Bilgisayarda yükseklik 55px (lg:h-[55px]) */
    height: 55px; 
  }
  .search-container {
    /* Genişliği sabitlemek için */
    width: 667px;
  }
}

.search-input {
  flex-grow: 1;
  border: none;
  outline: none;
  background: transparent;
  
  /* YAZI BOYUTU: Mobilde 16px (text-[16px]) */
  font-size: 16px;
  color: #333;
  
  height: 100%;
  width: 100%;
  font-weight: normal; /* font-normal */
}

/* TABLET VE ÜSTÜ İÇİN YAZI BOYUTU (md:text-[14px]) */
@media (min-width: 768px) {
  .search-input {
    font-size: 14px;
  }
}

.search-input::placeholder {
  color: #757575;
}

.search-btn {
  background: none;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  margin-left: 10px;
}

/* HOVER EFEKTİ (hover:border-primary-500) */
.search-box:hover {
  border-color: #851F8F; /* Gratis Canlı Mor */
}

/* ODAKLANMA EFEKTİ (focus:border-primary-850) */
.search-box:focus-within {
  border-color: #490e6f; /* Gratis Koyu Mor */
}
</style>