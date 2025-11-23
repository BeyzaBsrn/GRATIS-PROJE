<template>
  <section class="bestseller-section">
    <div class="container">
      
      <!-- Dairesel Resim Alanı (Grid Yapısı - Artık kaydırmalı değil) -->
      <div class="circular-slider-wrapper">
        <div class="circular-grid">
          
          <div 
            v-for="item in circularItems" 
            :key="item.id" 
            class="circular-card-wrapper"
          >
            <div class="circular-card">
              <img :src="item.image" :alt="item.title" class="circular-img" />
            </div>
            <!-- Kart Altı Metinler -->
            <p class="card-main-title">{{ item.title }}</p>
            <p class="card-sub-title">{{ item.subtitle }}</p>
          </div>
          
        </div>
      </div>
      
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

// Senin yüklediğin dairesel görselleri import ediyoruz
import Bestseller1 from '@/assets/Bestseller-1.webp'; 
import Bestseller2 from '@/assets/Bestseller-2.webp';
import Bestseller3 from '@/assets/Bestseller-3.webp';
import Bestseller4 from '@/assets/Bestseller-4.webp';
import Bestseller5 from '@/assets/Bestseller-5.webp';
import Bestseller6 from '@/assets/Bestseller-6.webp';


const circularItems = ref([
  { id: 1, title: 'Erkek Bakım', subtitle: 'Ürünleri Burada', image: Bestseller1 },
  { id: 2, title: 'Gratis Kataloğu', subtitle: 'Kasım Ayı Kataloğu', image: Bestseller2 },
  { id: 3, title: 'Ek İndirimler', subtitle: '50 TL ve Üzerine', image: Bestseller3 },
  { id: 4, title: 'Gratis’e Özel!', subtitle: 'Sadece Gratis’te', image: Bestseller4 },
  { id: 5, title: 'Gratis Beauty', subtitle: 'Şimdi Randevu Al', image: Bestseller5 },
  { id: 6, title: 'Kore Mucizesi', subtitle: 'Cildinizi Sevin', image: Bestseller6 },
]);
</script>

<style scoped>
.bestseller-section {
  width: 100%;
  padding: 40px 0;
  background-color: white; /* Sayfa arka planı */
  font-family: Arial, Helvetica, sans-serif;
}

.container {
  width: 95%;
  max-width: 1250px;
  margin: 0 auto;
}


/* Başlıklar kaldırıldığı için bunlar display none oldu */
.section-title, .section-subtitle {
  display: none; 
}


/* --- GRID YAPISI (6 öğe yan yana) --- */
.circular-slider-wrapper {
  width: 100%;
  overflow: hidden; 
}

.circular-grid {
  display: grid;
  /* 6 eşit sütun oluşturur. Tekrar Grid'e döndük ve Auto-Fit ile esnekliği deniyoruz. */
  grid-template-columns: repeat(6, 1fr);
  gap: 30px; /* Kartlar arasındaki boşluk */
  padding-bottom: 20px;
  
  overflow-x: hidden; 
  /* KRİTİK: justify-content: space-between, grid yapısında tam yayılmayı zorlar */
  justify-content: space-between; 
}

/* Kartların Kapsayıcısı */
.circular-card-wrapper {
  /* Genişlik artık grid tarafından belirlenecek */
  text-align: center;
  cursor: pointer;
  transition: transform 0.2s;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
}

.circular-card-wrapper:hover {
  transform: translateY(-5px);
}

/* Kart (Daire) */
.circular-card {
  /* Genişliği biraz küçülterek 6 kartın sığmasına yardımcı oluyoruz */
  width: 150px; 
  height: 150px;
  border-radius: 50%;
  overflow: hidden;
  margin-bottom: 10px; 
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 0 0 1px #F2E4F1; 
  background-color: #F2E4F1; 
}

/* Resim */
.circular-img {
  width: 100%; 
  height: 100%;
  object-fit: cover; 
  border-radius: 50%;
}

/* Metinler */
.card-main-title {
  font-size: 12px;
  font-weight: bold;
  color: #490E6F; /* Koyu Mor */
  margin: 0;
  line-height: 1.3;
}

.card-sub-title {
  font-size: 12px;
  font-weight: 500;
  color: #888;
  margin: 0;
  line-height: 1.3;
}

/* Mobil Uyumluluk */
@media (max-width: 1250px) {
    /* 1250px altında, kartları daha da küçültüyoruz */
    .circular-card {
        width: 140px;
        height: 140px;
    }
}

@media (max-width: 900px) {
    /* Tablette 4 sütuna düşürelim */
    .circular-grid {
        grid-template-columns: repeat(4, 1fr);
        gap: 20px;
    }
    .circular-card {
        width: 150px;
        height: 150px;
    }
}

@media (max-width: 600px) {
    /* Mobilde 3 sütuna düşürelim */
    .circular-grid {
        grid-template-columns: repeat(3, 1fr);
        gap: 15px;
    }
    .circular-card {
        width: 100px;
        height: 100px;
    }
}
</style>