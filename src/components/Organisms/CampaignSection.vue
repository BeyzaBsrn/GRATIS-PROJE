<template>
  <section class="campaign-section-wrapper">
    <div class="container">
      
      <!-- BAŞLIK VE CHIP KISMI -->
      <div class="header-content">
        <h2 class="campaign-title">KAMPANYALAR</h2>
        
        <!-- Kampanya Filtreleri/Etiketleri -->
        <div class="campaign-chips-list">
          <div>
            <button class="chip active"><span><div class="dot-white"></div></span><span>Tüm Kampanyalar</span></button>
          </div>
          <div>
            <button class="chip"><span><div class="dot-purple"></div></span><span>%60 İndirim</span></button>
          </div>
          <div>
            <button class="chip"><span><div class="dot-purple"></div></span><span>Gratis Kartla</span></button>
          </div>
          <div>
            <button class="chip"><span><div class="dot-purple"></div></span><span>3 Al 2 Öde</span></button>
          </div>
          <div>
            <button class="chip"><span><div class="dot-purple"></div></span><span>Gel-Al</span></button>
          </div>
          <div>
            <button class="chip"><span><div class="dot-purple"></div></span><span>Online Özel</span></button>
          </div>
          <div>
            <button class="chip"><span><div class="dot-purple"></div></span><span>İkincisi 1 TL</span></button>
          </div>
        </div>
      </div>
      
      <!-- Kampanya Kartları (Yatay Kaydırmalı Slider Kapsayıcısı) -->
      <div class="campaign-slider-wrapper">
        <div class="campaign-slider" ref="sliderRef">
          
          <!-- Resimli Kartlar -->
          <div 
            v-for="campaign in campaigns" 
            :key="campaign.id" 
            class="campaign-card-link"
          >
            <div class="campaign-card">
              
              <!-- Resim Alanı -->
              <div class="image-box">
                <img :src="campaign.image" :alt="campaign.title" class="card-img" />
              </div>

              <!-- Bilgi Alanı -->
              <div class="info-box">
                <p class="campaign-sub-desc">NET %60 İndirim</p> 
                <p class="campaign-desc">{{ campaign.title }}</p>
              </div>
            </div>
          </div>
          
        </div>
        
        <!-- Yönlendirme Okları (Slider Navigasyonu) -->
        <div class="nav-container">
            <span class="page-info">{{ currentPage }}/{{ totalPages }}</span>
            <div class="nav-arrows-group">
                <button class="nav-arrow prev" @click="scrollSlider(-1)">‹</button>
                <button class="nav-arrow next" @click="scrollSlider(1)">›</button>
            </div>
        </div>

      </div>
      
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// Assets klasörüne kaydettiğin resim isimleri:
import campaign1 from '@/assets/campaign-1.webp';
import campaign2 from '@/assets/campaign-2.webp';
import campaign3 from '@/assets/campaign-3.webp';
import campaign4 from '@/assets/campaign-4.webp';
import campaign5 from '@/assets/campaign-5.webp';
import campaign6 from '@/assets/campaign-6.webp';
import campaign7 from '@/assets/campaign-7.webp';
import campaign8 from '@/assets/campaign-8.webp';


// Kampanya verileri (Toplam 8 kampanya)
const campaigns = [
  { id: 1, title: 'Gratis’e Özel Markalı Tüm Ürünlerde', image: campaign1 },
  { id: 2, title: 'Tüm Rexona, Axe ve Dove Koku Ürünlerinde', image: campaign2 },
  { id: 3, title: 'Gratis’e Özel Markalı Tüm Ürünlerde', image: campaign3 },
  { id: 4, title: 'Gratis’e Özel Markalı Tüm Ürünlerde', image: campaign4 },
  { id: 5, title: 'Daily Perfection Saç Kremi Kampanyası', image: campaign5 },
  { id: 6, title: 'Tüm Pastel Ojelerde İnanılmaz Fırsat', image: campaign6 },
  { id: 7, title: 'Mara Saç Maskaralarında Özel Fiyatlar', image: campaign7 },
  { id: 8, title: 'Gel-Al Siparişine Özel Fiyatlar', image: campaign8 },
];

const sliderRef = ref(null);
const currentPage = ref(1);
const itemsPerPage = 4;
const totalPages = Math.ceil(campaigns.length / itemsPerPage);

// --- SLIDER KAYDIRMA MANTIĞI ---

const scrollSlider = (direction) => {
  const slider = sliderRef.value;
  if (!slider) return;

  const scrollDistance = slider.offsetWidth;

  let newPage = currentPage.value + direction;

  if (newPage < 1) {
    newPage = 1; 
  } else if (newPage > totalPages) {
    newPage = totalPages;
  }

  slider.scrollTo({
    left: (newPage - 1) * scrollDistance,
    behavior: 'smooth'
  });
  
  currentPage.value = newPage;
};

onMounted(() => {
  // Bu slider mobil görünümde tam kaydırma kullanır, masaüstü görünümde kaydırma yok.
});

</script>

<style scoped>
/* --- GENEL YAPI --- */
.campaign-section-wrapper {
  width: 100%;
  padding: 40px 0;
  /* Hafif sarımsı Arka Plan */
  background: linear-gradient(to bottom, #fff 0%, #fcfbf5 100%); 
  font-family: Arial, Helvetica, sans-serif;
}

.container {
  width: 95%;
  max-width: 1250px;
  margin: 0 auto;
}

/* --- BAŞLIK ve CHIP KISMI --- */
.header-content {
  margin-bottom: 25px;
  text-align: left; 
}

.campaign-title {
  font-size: 16px; 
  font-weight: 700; 
  color: #A242A4;
  margin-bottom: 12px; 
  line-height: 22.4px; 
  text-transform: uppercase;
}

.campaign-chips-list {
  display: flex;
  overflow-x: auto;
  gap: 10px;
  padding-bottom: 20px;
}

.chip {
  background-color: transparent;
  color: #A242A4;
  font-size: 14px;
  font-weight: 600;
  padding: 8px 12px;
  border: 1px solid #E5E7EB;
  border-radius: 20px;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
  
  /* Çip içindeki ikonu ve yazıyı hizala */
  display: flex;
  align-items: center;
  gap: 5px;
}

.dot-purple {
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background-color: #490E6F;
}
.dot-white {
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background-color: white;
}

.chip.active {
  background-color: #490E6F;
  color: white;
  border-color: #490E6F;
}

/* --- SLIDER VE KARTLAR --- */
.campaign-slider-wrapper {
  position: relative;
  width: 100%;
  overflow-x: hidden; 
}

.campaign-slider {
  display: flex;
  gap: 20px;
  /* Kaydırma özelliği eklendi */
  overflow-x: scroll; 
  scroll-snap-type: x mandatory; /* Kartların tam durmasını sağlar */
  -ms-overflow-style: none;
  scrollbar-width: none;
  padding-bottom: 20px; 
}

.campaign-slider::-webkit-scrollbar {
  display: none;
}

/* Kartların genişliği ve kaydırma ayarı */
.campaign-card-link {
  flex-shrink: 0; 
  /* Masaüstünde 4 kart yan yana görünmeli, kaydırma butonları için 15px boşluk bırakıyoruz */
  width: calc(25% - 15px); 
  min-width: 260px;
  scroll-snap-align: start; /* Kaydırmayı karta hizala */
  
  text-decoration: none;
  color: inherit;
  display: block;
  transition: transform 0.3s;
}

/* Responsive genişlik ayarlamaları */
@media (max-width: 1250px) {
    .campaign-card-link {
       width: calc(33.333% - 13.333px);
    }
}
@media (max-width: 900px) {
    .campaign-card-link {
       width: calc(50% - 10px);
    }
}
@media (max-width: 640px) {
    .campaign-card-link {
        width: 100%; /* Mobilde tam genişlik */
    }
}


.campaign-card {
  background-color: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  height: 100%;
  display: flex;
  flex-direction: column;
}

.image-box {
  width: 100%;
  /* GÜNCELLEME: Oranı %56'ya düşürdüm. Bu, resmin üstten kesilmesini önlemeli */
  padding-top: 75%; 
  position: relative;
  overflow: hidden;
  margin-bottom: -1px;
}

.card-img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%; 
  object-fit: cover;
  display: block;
}

.info-box {
  padding: 15px;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.campaign-sub-desc {
  font-size: 12px;
  font-weight: 700;
  color: #C88EC9;
  margin-bottom: 5px;
  text-transform: uppercase;
  line-height: 1.2; 
}

.campaign-desc {
  font-size: 16px;
  font-weight: 700;
  color: #333;
  margin-bottom: 10px;
  line-height: 1.4;
}

/* --- NAVİGASYON (Alt Sol) --- */
.nav-container {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 15px;
    margin-top: 10px;
    padding-left: 5px;
}

.page-info {
    font-size: 14px;
    font-weight: 600;
    color: #999;
}

.nav-arrows-group {
    display: flex;
    gap: 10px;
}

.nav-arrow {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    border: 1px solid #E5E7EB;
    background-color: white;
    color: #490E6F;
    font-size: 20px;
    cursor: pointer;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
    line-height: 1;
    padding-bottom: 2px;
}

.nav-arrow:hover {
    background-color: #F8F8F8;
}
</style>