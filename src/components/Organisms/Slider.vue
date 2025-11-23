<template>
  <section class="slider-section">
    <div class="container">
      
      <!-- GRID YAPISI (3 PARÇALI) -->
      <div class="grid-wrapper">
        
        <!-- 1. SOL KOLON (Üst üste 2 küçük slider) -->
        <div class="left-column">
          
          <!-- A) SOL ÜST SLIDER (Beaulis -> Rexona -> Intenpure) -->
          <div class="small-slider group" @mouseenter="pauseAutoSlide('tl')" @mouseleave="startAutoSlide('tl')">
            
            <!-- Slide Görselleri -->
            <div 
              class="slide-wrapper"
              v-for="(slide, index) in topLeftSlides" 
              :key="'tl-'+index"
              v-show="topLeftCurrent === index"
            >
              <img :src="slide.image" :alt="slide.alt" class="slider-img" />
            </div>
            
            <!-- Noktalar -->
            <div class="dots-container">
              <span 
                v-for="(slide, index) in topLeftSlides" 
                :key="'dot-tl-'+index"
                class="dot" 
                :class="{ active: topLeftCurrent === index }"
                @click.stop="topLeftCurrent = index"
              ></span>
            </div>

            <!-- Oklar -->
            <button class="nav-btn prev" @click.stop="prevSlide('tl')">‹</button>
            <button class="nav-btn next" @click.stop="nextSlide('tl')">›</button>
          </div>

          <!-- B) SOL ALT SLIDER (Lip Smacker -> Hyp Me) -->
          <div class="small-slider group" @mouseenter="pauseAutoSlide('bl')" @mouseleave="startAutoSlide('bl')">
             
             <!-- Slide Görselleri -->
             <div 
                class="slide-wrapper"
                v-for="(slide, index) in bottomLeftSlides" 
                :key="'bl-'+index"
                v-show="bottomLeftCurrent === index"
             >
                <img :src="slide.image" :alt="slide.alt" class="slider-img" />
             </div>

             <!-- Noktalar -->
             <div class="dots-container" v-if="bottomLeftSlides.length > 1">
              <span 
                v-for="(slide, index) in bottomLeftSlides" 
                :key="'dot-bl-'+index"
                class="dot" 
                :class="{ active: bottomLeftCurrent === index }"
                @click.stop="bottomLeftCurrent = index"
              ></span>
            </div>

            <!-- Oklar -->
            <button class="nav-btn prev" @click.stop="prevSlide('bl')" v-if="bottomLeftSlides.length > 1">‹</button>
            <button class="nav-btn next" @click.stop="nextSlide('bl')" v-if="bottomLeftSlides.length > 1">›</button>
          </div>

        </div>

        <!-- 2. SAĞ KOLON (Büyük Slider - ARTIK KAYDIRMALI) -->
        <div class="right-column">
           <div class="big-slider group" @mouseenter="pauseAutoSlide('rb')" @mouseleave="startAutoSlide('rb')">
              
              <!-- Slide Görselleri -->
              <div 
                class="slide-wrapper"
                v-for="(slide, index) in rightBigSlides" 
                :key="'rb-'+index"
                v-show="rightBigCurrent === index"
              >
                 <img :src="slide.image" :alt="slide.alt" class="slider-img" />
              </div>

              <!-- Noktalar -->
              <div class="dots-container" v-if="rightBigSlides.length > 1">
                <span 
                  v-for="(slide, index) in rightBigSlides" 
                  :key="'dot-rb-'+index"
                  class="dot" 
                  :class="{ active: rightBigCurrent === index }"
                  @click.stop="rightBigCurrent = index"
                ></span>
              </div>

              <!-- Oklar -->
              <button class="nav-btn prev" @click.stop="prevSlide('rb')" v-if="rightBigSlides.length > 1">‹</button>
              <button class="nav-btn next" @click.stop="nextSlide('rb')" v-if="rightBigSlides.length > 1">›</button>
           </div>
        </div>
        
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

// --- RESİMLERİ IMPORT ET ---
import slider1 from '@/assets/slider-1.webp'; // Sağ Büyük 1
import slider2 from '@/assets/slider-2.webp'; // Sol Üst (Beaulis)
import slider4 from '@/assets/slider-4.webp'; // Sol Üst (Intenpure)
import slider5 from '@/assets/slider-5.webp'; // Sol Alt (Lip Smacker)
import slider6 from '@/assets/Slider-6.webp'; // Sol Üst (Rexona)
import slider7 from '@/assets/slider-7.webp'; // Sol Alt (Hyp Me)
// YENİ EKLENEN: Sağ Büyük 2 (Dosya ismindeki 'sider' yazımına dikkat ettim)
import slider8 from '@/assets/sider-8.webp'; 

// --- 1. SOL ÜST SLIDER VERİSİ ---
const topLeftSlides = ref([
  { image: slider2, alt: 'Beaulis Ruj' },        
  { image: slider6, alt: 'Rexona Deodorant' },   
  { image: slider4, alt: 'Intenpure Saç Vitamini' }
]);
const topLeftCurrent = ref(0);
let topLeftInterval = null;

// --- 2. SOL ALT SLIDER VERİSİ ---
const bottomLeftSlides = ref([
  { image: slider5, alt: 'Lip Smacker' },
  { image: slider7, alt: 'Hyp Me Saç Serumu' }
]);
const bottomLeftCurrent = ref(0);
let bottomLeftInterval = null;

// --- 3. SAĞ BÜYÜK SLIDER VERİSİ (GÜNCELLENDİ) ---
const rightBigSlides = ref([
  { image: slider1, alt: 'Büyük İndirim Kampanyası' },
  { image: slider8, alt: 'Rexona Dove Axe İndirim' } // Yeni görsel eklendi
]);
const rightBigCurrent = ref(0);
let rightBigInterval = null;


// --- ORTAK FONKSİYONLAR ---

const nextSlide = (type) => {
  if (type === 'tl') {
    topLeftCurrent.value = (topLeftCurrent.value + 1) % topLeftSlides.value.length;
  } else if (type === 'bl' && bottomLeftSlides.value.length > 1) {
    bottomLeftCurrent.value = (bottomLeftCurrent.value + 1) % bottomLeftSlides.value.length;
  } else if (type === 'rb' && rightBigSlides.value.length > 1) {
    rightBigCurrent.value = (rightBigCurrent.value + 1) % rightBigSlides.value.length;
  }
};

const prevSlide = (type) => {
  if (type === 'tl') {
    topLeftCurrent.value = (topLeftCurrent.value - 1 + topLeftSlides.value.length) % topLeftSlides.value.length;
  } else if (type === 'bl' && bottomLeftSlides.value.length > 1) {
    bottomLeftCurrent.value = (bottomLeftCurrent.value - 1 + bottomLeftSlides.value.length) % bottomLeftSlides.value.length;
  } else if (type === 'rb' && rightBigSlides.value.length > 1) {
    rightBigCurrent.value = (rightBigCurrent.value - 1 + rightBigSlides.value.length) % rightBigSlides.value.length;
  }
};

// Otomatik Geçiş
const startAutoSlide = (type) => {
  if (type === 'tl') {
    if(topLeftInterval) clearInterval(topLeftInterval);
    topLeftInterval = setInterval(() => nextSlide('tl'), 4000); 
  }
  if (type === 'bl' && bottomLeftSlides.value.length > 1) {
    if(bottomLeftInterval) clearInterval(bottomLeftInterval);
    bottomLeftInterval = setInterval(() => nextSlide('bl'), 4000);
  }
  if (type === 'rb' && rightBigSlides.value.length > 1) {
    if(rightBigInterval) clearInterval(rightBigInterval);
    rightBigInterval = setInterval(() => nextSlide('rb'), 4000);
  }
};

const pauseAutoSlide = (type) => {
  if (type === 'tl' && topLeftInterval) clearInterval(topLeftInterval);
  if (type === 'bl' && bottomLeftInterval) clearInterval(bottomLeftInterval);
  if (type === 'rb' && rightBigInterval) clearInterval(rightBigInterval);
};

// Lifecycle
onMounted(() => {
  startAutoSlide('tl');
  if (bottomLeftSlides.value.length > 1) startAutoSlide('bl');
  if (rightBigSlides.value.length > 1) startAutoSlide('rb');
});

onUnmounted(() => {
  if(topLeftInterval) clearInterval(topLeftInterval);
  if(bottomLeftInterval) clearInterval(bottomLeftInterval);
  if(rightBigInterval) clearInterval(rightBigInterval);
});
</script>

<style scoped>
.slider-section {
  width: 100%;
  margin-top: 20px;
  padding-bottom: 20px;
}

.container {
  width: 95%;
  max-width: 1250px;
  margin: 0 auto;
}

/* GRID DÜZENİ */
.grid-wrapper {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* Masaüstü (Tablet ve üzeri) */
@media (min-width: 768px) {
  .grid-wrapper {
    /* Sol kolon 300px, Sağ kolon kalanı kaplar */
    grid-template-columns: 300px 1fr; 
    height: 620px; 
  }
}

/* --- SOL KOLON --- */
.left-column {
  display: flex;
  flex-direction: column;
  gap: 16px;
  height: 100%;
}

/* --- KÜÇÜK SLIDER --- */
.small-slider {
  position: relative;
  width: 100%;
  flex: 1; 
  border-radius: 12px;
  overflow: hidden;
  background-color: #fff;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  cursor: pointer;
}

/* --- BÜYÜK SLIDER --- */
.right-column {
  height: 100%;
}

.big-slider {
  position: relative;
  width: 100%;
  height: 100%;
  border-radius: 12px;
  overflow: hidden;
  background-color: #fff;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  cursor: pointer;
}

/* --- ORTAK RESİM STİLLERİ --- */
.slide-wrapper {
  width: 100%;
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
  background-color: #fff; /* Resim yüklenirken arka plan beyaz kalsın */
}

.slider-img {
  width: 100%;
  height: 100%;
  object-fit: cover; 
  display: block;
  animation: fadeEffect 0.5s ease-in-out;
}

@keyframes fadeEffect {
  from { opacity: 0.6; }
  to { opacity: 1; }
}

/* --- NOKTALAR --- */
.dots-container {
  position: absolute;
  bottom: 12px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 6px;
  z-index: 20;
  padding: 4px 8px;
  background-color: rgba(0,0,0,0.15);
  border-radius: 12px;
}

.dot {
  width: 8px;
  height: 8px;
  background-color: rgba(255, 255, 255, 0.6);
  border-radius: 50%;
  cursor: pointer;
  transition: all 0.3s;
}

.dot.active {
  background-color: #fff;
  transform: scale(1.2);
}

/* --- OKLAR --- */
.nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background-color: rgba(255, 255, 255, 0.9);
  border: none;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  font-size: 18px;
  color: #490e6f;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  z-index: 50;
  opacity: 0; 
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
  padding-bottom: 3px;
}

/* Hover olunca oklar görünsün */
.group:hover .nav-btn {
  opacity: 1;
}

.nav-btn:hover {
  background-color: #490e6f;
  color: white;
}

.prev { left: 10px; }
.next { right: 10px; }
</style>