<template>
  <div id="app">
    <!-- SOL PANEL: Menü (Sidebar) -->
    <aside class="sidebar">
      <h3>Components</h3>
      <ul>
        <!-- Menü Öğeleri -->
        <li 
          v-for="(comp, name) in componentList" 
          :key="name"
          @click="selectedComponent = name"
          :class="{ active: selectedComponent === name }"
        >
          {{ name }}
        </li>
      </ul>
    </aside>

    <!-- SAĞ PANEL: Önizleme Alanı -->
    <main class="preview-area">
      <div v-if="selectedComponent" class="component-wrapper">
        <!-- Dinamik Bileşen Yükleme -->
        <component :is="componentList[selectedComponent]" />
      </div>
      <div v-else class="placeholder">
        <p>Görüntülemek için soldan bir bileşen seçin.</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, shallowRef } from 'vue';

// --- COMPONENT IMPORTLARI ---
// BestsellerSlider ismini koruduk.
import Header from './components/Organisms/Header.vue';
import Footer from './components/Organisms/Footer.vue';
import Slider from './components/Organisms/Slider.vue';
import BestsellerSlider from './components/Organisms/BestsellerSlider.vue'; 
import CampaignSection from './components/Organisms/CampaignSection.vue';
import CartPage from './components/Organisms/CartPage.vue';
import Login from './components/Organisms/Login.vue';
import MembershipModal from './components/Organisms/MembershipModal.vue';
import ProductDetail from './components/Organisms/ProductDetail.vue';
import SignUp from './components/Organisms/SignUp.vue';
import SignUpForm from './components/Organisms/SignUpForm.vue';

// --- LİSTEYİ GÜNCELLEME ---
const componentList = {
  'Header': Header,
  'Slider': Slider,
  'Bestseller Slider': BestsellerSlider, 
  'Campaign Section': CampaignSection,
  'Cart Page': CartPage,
  'Product Detail': ProductDetail,
  'Login': Login,
  'Sign Up': SignUp,
  'Sign Up Form': SignUpForm,
  'Membership Modal': MembershipModal,
  'Footer': Footer,
};

// Varsayılan olarak Header açılsın
const selectedComponent = ref('Header');
</script>

<style scoped>
/* ANA YAPI */
#app {
  display: flex;
  min-height: 100vh;
}

/* SOL MENÜ (SIDEBAR) STİLLERİ */
.sidebar {
  width: 250px;
  background-color: #fcfbf5; 
  border-right: 1px solid #e0e0e0;
  padding: 20px;
  flex-shrink: 0;
  height: 100vh;
  position: sticky;
  top: 0;
  overflow-y: auto;
}

.sidebar h3 {
  margin-top: 0;
  color: #333;
  font-size: 18px;
  border-bottom: 2px solid #490E6F;
  padding-bottom: 10px;
  margin-bottom: 20px;
}

.sidebar ul {
  list-style: none;
  padding: 0;
}

.sidebar li {
  padding: 10px 15px;
  cursor: pointer;
  border-radius: 8px;
  margin-bottom: 5px;
  color: #555;
  font-weight: 500;
  transition: all 0.2s;
  font-size: 14px;
}

.sidebar li:hover {
  background-color: #eaddf5;
  color: #490E6F;
}

.sidebar li.active {
  background-color: #490E6F;
  color: white;
}

/* SAĞ ÖNİZLEME ALANI (PREVIEW AREA) STİLLERİ */
.preview-area {
  /* DÜZELTME: Kalan tüm alanı kapla */
  flex-grow: 1;
  background-color: white;
  min-height: 100vh;
  /* Taşmayı engellemek için overflow-x hidden yeterli. */
  overflow-x: hidden; 
  /* Genişlik kuralını kaldırdık, flex-grow ile çalışmalı */
}

.component-wrapper {
  /* DÜZELTME: İçerik kapsayıcısı %100 genişliği kaplamalı */
  width: 100%;
}

.placeholder {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
  color: #888;
}
</style>