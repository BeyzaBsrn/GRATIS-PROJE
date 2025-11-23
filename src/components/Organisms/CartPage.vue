<template>
  <div class="cart-page-wrapper">
    <div class="container page-content">

      <!-- 1. ADIM NAVİGASYONU -->
      <CartSteps />

      <!-- 2. ÜST ALAN: Breadcrumb -->
      <div class="top-actions-row">
        <a href="/" class="back-link">‹ ANASAYFAYA DÖN</a>
      </div>

      <div class="cart-header-row">
          <h1 class="page-title">Sepetiniz <span class="item-count">({{ cartItems.length }} Ürün Seçildi)</span></h1>
          <button class="clear-cart-btn" @click="clearCart" v-if="cartItems.length > 0">TÜMÜNÜ SİL</button>
      </div>

      <!-- 3. SEPET DOLU GÖRÜNÜMÜ -->
      <div v-if="cartItems.length > 0" class="cart-grid">
        
        <!-- SOL KOLON: Ürün Listesi ve Kasa Arkası -->
        <div class="left-column">
          
          <!-- Ürün Listesi -->
          <div class="products-list">
            <div v-for="item in cartItems" :key="item.id" class="cart-item">
              
              <!-- SOL GRUP: Checkbox, Resim, Bilgi -->
              <div class="item-left-group">
                  <div class="select-box">
                    <input type="checkbox" :checked="item.selected" @change="toggleSelection(item.id)" class="custom-checkbox">
                  </div>
                  <div class="item-image">
                    <img :src="item.image" :alt="item.name">
                  </div>
                  <div class="item-info">
                    <p class="brand-name">{{ item.brand }}</p>
                    <p class="product-name">{{ item.name }}</p>
                    <span class="current-price">{{ formatPrice(item.price) }}</span>
                  </div>
              </div>

              <!-- SAĞ GRUP: Dikey Miktar Kontrolü -->
              <div class="item-right-actions">
                 <div class="qty-control-vertical">
                    <button class="qty-btn plus" @click="updateQuantity(item.id, 1)">
                         <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
                    </button>
                    <span class="qty-value">{{ item.quantity }}</span>
                    <button class="qty-btn trash" @click="removeItem(item.id)">
                        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
                    </button>
                 </div>
              </div>

            </div>
          </div>

          <!-- KASA ARKASI ÜRÜNLER (SLIDER) -->
          <div class="checkout-products">
            <h3 class="section-title">KASA ARKASI ÜRÜNLER</h3>
            
            <div class="checkout-slider-container">
                <!-- Ürün Kartları (Sadece o anki sayfadakiler) -->
                <div class="checkout-cards-wrapper">
                    <div 
                        class="checkout-card" 
                        v-for="product in visibleCheckoutProducts" 
                        :key="product.id"
                    >
                        <div class="card-img-area">
                            <!-- KALP İKONU GÜNCELLENDİ: Sola kaydırıldı -->
                            <button class="fav-icon">
                                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#A0A0A0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
                            </button>
                            <img :src="product.image" :alt="product.title" class="checkout-img" />
                        </div>
                        <div class="card-info">
                            <p class="card-title">{{ product.title }}</p>
                            <div class="rating">★★★★★ ({{ product.rating }})</div>
                            <div class="card-bottom-row">
                                <div class="prices">
                                    <span class="old-price">{{ formatPrice(product.oldPrice) }}</span>
                                    <span class="promo-label text-purple-700 text-[10px] font-bold">{{ product.promo }}</span>
                                    <span class="new-price">{{ formatPrice(product.newPrice) }}</span>
                                </div>
                                <button class="add-btn">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Navigasyon (Alt Sol) -->
                <div class="checkout-nav">
                    <span class="page-indicator">{{ currentPage + 1 }}/{{ totalPages }}</span>
                    <div class="nav-buttons">
                        <button class="nav-arrow prev" @click="prevPage" :disabled="currentPage === 0">
                            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 18 9 12 15 6"></polyline></svg>
                        </button>
                        <button class="nav-arrow next" @click="nextPage" :disabled="currentPage === totalPages - 1">
                            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 18 15 12 9 6"></polyline></svg>
                        </button>
                    </div>
                </div>
            </div>

          </div>
        </div>

        <!-- SAĞ KOLON: Sipariş Özeti -->
        <div class="right-column">
          
          <h3 class="summary-title">Sipariş Özetiniz</h3>

          <div class="summary-card">
            <!-- Ürünler Toplamı -->
            <div class="summary-row summary-items-total">
              <span class="label-text">Ürünler</span>
              <span class="value">{{ formatPrice(productsSubtotal) }}</span>
            </div>
            
            <!-- Teslimat Bilgisi -->
            <div class="delivery-row">
              <div class="delivery-icon-wrapper">
                  <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#C80079" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 21h18v-8a2 2 0 0 0-2-2H5a2 2 0 0 0-2 2v8z"></path><path d="M12 11V3L3 11"></path><path d="M12 3l9 8"></path></svg>
              </div>
              <div class="delivery-text-group">
                  <span class="delivery-main-text">Türkiye'nin 81 İlinde Mağazadan</span>
                  <span class="delivery-sub-text">Ücretsiz Teslimat</span>
              </div>
            </div>

            <div class="divider-line"></div>

            <div class="promo-row">
              <span class="promo-text">Promosyon Kodu Ekle</span>
              <span class="plus-icon">+</span> 
            </div>
            
            <div class="divider-line"></div>

            <div class="promo-row">
              <span class="promo-text">Hediye Kartım Var</span>
              <span class="plus-icon">+</span> 
            </div>

            <div class="divider-line"></div>
             
            <div class="promo-row puan-row">
               <div class="point-text-group">
                  <span class="promo-text inactive-text">Gratis Puan Kullanacağım</span>
                  <p class="point-desc">Bu alışverişinizde kullanabileceğiniz Gratis Puanınız: 0.00TL</p>
               </div>
               <span class="plus-icon inactive-icon">+</span> 
            </div>

            <div class="summary-total-container">
                 <div class="summary-total-row">
                    <span class="total-label">TOPLAM</span>
                    <span class="total-price">{{ formatPrice(totalPrice) }}</span>
                 </div>
            </div>

            <button class="checkout-btn">TESLİMAT ADIMINA GEÇ</button>
            
          </div>
        </div>

      </div>
      
      <!-- BOŞ SEPET -->
      <div v-else class="empty-cart">
        <div class="empty-icon">
          <svg xmlns="http://www.w3.org/2000/svg" width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="#E0E0E0" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1"></circle><circle cx="20" cy="21" r="1"></circle><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path></svg>
        </div>
        <h3>Sepetinizde Ürün Bulunmuyor</h3>
        <button class="start-shopping-btn" @click="goHome">ALIŞVERİŞE BAŞLA</button>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import CartSteps from '../Molecules/CartSteps.vue';
import productImg from '@/assets/product-emily.webp';

// Kasa arkası resimlerini import ediyoruz
import KasaArkasi1 from '@/assets/KasaArkası-1.webp';
import KasaArkasi2 from '@/assets/KasaArkası-2.webp';
import KasaArkasi3 from '@/assets/KasaArkası-3.webp';
import KasaArkasi4 from '@/assets/KasaArkası-4.webp';
import KasaArkasi5 from '@/assets/KasaArkası-5.webp';
import KasaArkasi6 from '@/assets/KasaArkası-6.webp';
import KasaArkasi7 from '@/assets/KasaArkası-7.webp';
import KasaArkasi8 from '@/assets/KasaArkası-8.webp';

// Sepet Öğeleri
const cartItems = ref([
  { id: 1, brand: 'Emily', name: 'Emily Long Lasting Lip Pencil Dudak Kalemi 203', price: 100.00, quantity: 1, image: productImg, selected: true }
]);

// --- KASA ARKASI MANTIĞI ---
const itemsPerPage = 4;
const currentPage = ref(0);

// Tüm ürün listesi (4 Sayfa olması için verileri çoğaltıyorum)
const checkoutProducts = ref([
    // 1. Sayfa
    { id: 1, title: 'Elidor Anında Onarıcı Şampuan', rating: 8, oldPrice: 368.00, newPrice: 109.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi1 },
    { id: 2, title: 'Loreal Paris Telescopic Maskara', rating: 181, oldPrice: 1230.00, newPrice: 479.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi2 },
    { id: 3, title: 'Elidor 7/24 Şekillendirici Krem', rating: 85, oldPrice: 368.00, newPrice: 109.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi3 },
    { id: 4, title: 'Nivea Micellar Temizleme Suyu', rating: 18, oldPrice: 419.50, newPrice: 124.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi4 },
    // 2. Sayfa
    { id: 5, title: 'Pantene Güç ve Parlaklık Şampuan 800 ml', rating: 18, oldPrice: 594.50, newPrice: 219.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi5 },
    { id: 6, title: 'Rexona Men Clinical Protection', rating: 5, oldPrice: 564.00, newPrice: 249.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi6 },
    { id: 7, title: 'Rexona Clinical Protection Kadın', rating: 46, oldPrice: 564.00, newPrice: 249.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi7 },
    { id: 8, title: 'Bee Beauty Duş Jeli Macaron Love', rating: 33, oldPrice: 79.50, newPrice: 42.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi8 },
    // 3. Sayfa (Tekrar - Demo için)
    { id: 9, title: 'Elidor Anında Onarıcı Şampuan', rating: 8, oldPrice: 368.00, newPrice: 109.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi1 },
    { id: 10, title: 'Loreal Paris Telescopic Maskara', rating: 181, oldPrice: 1230.00, newPrice: 479.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi2 },
    { id: 11, title: 'Elidor 7/24 Şekillendirici Krem', rating: 85, oldPrice: 368.00, newPrice: 109.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi3 },
    { id: 12, title: 'Nivea Micellar Temizleme Suyu', rating: 18, oldPrice: 419.50, newPrice: 124.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi4 },
    // 4. Sayfa (Tekrar - Demo için)
    { id: 13, title: 'Pantene Güç ve Parlaklık Şampuan 800 ml', rating: 18, oldPrice: 594.50, newPrice: 219.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi5 },
    { id: 14, title: 'Rexona Men Clinical Protection', rating: 5, oldPrice: 564.00, newPrice: 249.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi6 },
    { id: 15, title: 'Rexona Clinical Protection Kadın', rating: 46, oldPrice: 564.00, newPrice: 249.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi7 },
    { id: 16, title: 'Bee Beauty Duş Jeli Macaron Love', rating: 33, oldPrice: 79.50, newPrice: 42.00, promo: '50 TL ve Üzeri Alışverişe', image: KasaArkasi8 },
]);

// Görünen Ürünleri Hesapla
const visibleCheckoutProducts = computed(() => {
    const start = currentPage.value * itemsPerPage;
    const end = start + itemsPerPage;
    return checkoutProducts.value.slice(start, end);
});

const totalPages = computed(() => Math.ceil(checkoutProducts.value.length / itemsPerPage));

const nextPage = () => {
    if (currentPage.value < totalPages.value - 1) {
        currentPage.value++;
    }
};

const prevPage = () => {
    if (currentPage.value > 0) {
        currentPage.value--;
    }
};


// --- SEPET MANTIĞI ---
const productsSubtotal = computed(() => {
  return cartItems.value.reduce((total, item) => total + (item.price * item.quantity), 0);
});

const totalPrice = computed(() => {
  return productsSubtotal.value;
});

const formatPrice = (value) => {
  return value.toLocaleString('tr-TR', { style: 'currency', currency: 'TRY' });
};

const updateQuantity = (id, amount) => {
  const item = cartItems.value.find(i => i.id === id);
  if (item) {
    const newValue = item.quantity + amount;
    if (newValue >= 1) item.quantity = newValue;
  }
};

const removeItem = (id) => {
  cartItems.value = cartItems.value.filter(i => i.id !== id);
};

const clearCart = () => {
  cartItems.value = [];
};

const goHome = () => {
  window.location.href = '/';
};

const toggleSelection = (id) => {
    const item = cartItems.value.find(i => i.id === id);
    if (item) {
        item.selected = !item.selected;
    }
};
</script>

<style scoped>
.cart-page-wrapper {
  width: 100%;
  min-height: 100vh;
  background-color: #F9F9F9;
  font-family: Arial, Helvetica, sans-serif;
  padding-bottom: 60px;
}

.container {
  width: 95%;
  max-width: 1250px;
  margin: 0 auto;
}

.top-actions-row { padding: 10px 0; }
.back-link { text-decoration: none; color: #490E6F; font-weight: bold; font-size: 12px; }

.cart-header-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.page-title { font-size: 24px; color: #333; font-weight: 700; }
.item-count { font-size: 16px; color: #A242A4; font-weight: 500; }
.clear-cart-btn { background: none; border: none; color: #490E6F; font-weight: bold; font-size: 12px; cursor: pointer; text-decoration: underline; }

.cart-grid {
  display: grid;
  grid-template-columns: 2.5fr 1fr;
  gap: 30px;
}

/* --- ÜRÜN KARTI STİLİ --- */
.products-list { background-color: white; border-radius: 8px; padding: 20px; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
.cart-item { background-color: white; border: 1px solid #E5E7EB; border-radius: 12px; padding: 16px; margin-bottom: 15px; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 5px rgba(0,0,0,0.02); }
.cart-item:last-child { margin-bottom: 0; }

.item-left-group { display: flex; align-items: center; gap: 15px; flex-grow: 1; }
.select-box input { width: 20px; height: 20px; accent-color: #490E6F; cursor: pointer; }
.item-image { width: 80px; height: 80px; border: 1px solid #F3F4F6; border-radius: 8px; padding: 5px; display: flex; align-items: center; justify-content: center; background-color: #fff; }
.item-image img { max-width: 100%; max-height: 100%; object-fit: contain; }
.item-info { flex-grow: 1; }
.brand-name { font-size: 12px; color: #9CA3AF; font-weight: 600; margin-bottom: 4px; }
.product-name { font-size: 14px; color: #1F2937; font-weight: 600; margin-bottom: 5px; line-height: 1.4; }
.current-price { font-size: 18px; color: #490E6F; font-weight: 700; }

.item-right-actions { display: flex; align-items: center; padding-left: 15px; }
.qty-control-vertical { display: flex; flex-direction: column; align-items: center; justify-content: space-between; width: 36px; height: 96px; background-color: #F3E5F5; border-radius: 18px; padding: 4px 0; }
.qty-btn { border: none; background: transparent; color: #490E6F; font-size: 16px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; width: 100%; height: 28px; }
.qty-btn:hover { background-color: rgba(73, 14, 111, 0.1); border-radius: 50%; }
.qty-btn.plus svg { width: 14px; height: 14px; stroke-width: 3; }
.qty-btn.trash { color: #C88EC9; }
.qty-btn.trash:hover { color: #490E6F; }
.qty-value { font-size: 15px; font-weight: 700; color: #490E6F; }

/* --- KASA ARKASI ÜRÜNLER --- */
.checkout-products { margin-top: 30px; }
.section-title { font-size: 16px; color: #A242A4; font-weight: 700; margin-bottom: 15px; text-transform: uppercase; }

/* Kart Konteynerı */
.checkout-slider-container {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.checkout-cards-wrapper {
    display: grid;
    grid-template-columns: repeat(4, 1fr); /* 4 Kart Yan Yana */
    gap: 15px;
}

.checkout-card { background: white; border: 1px solid #eee; border-radius: 12px; overflow: hidden; position: relative; transition: transform 0.2s; box-shadow: 0 1px 3px rgba(0,0,0,0.05); }
.checkout-card:hover { transform: translateY(-3px); box-shadow: 0 5px 15px rgba(0,0,0,0.08); }
.card-img-area { width: 100%; height: 200px; padding: 10px; position: relative; background-color: #f0f8ff; display: flex; align-items: center; justify-content: center; }
.checkout-img { max-width: 100%; max-height: 100%; object-fit: contain; display: block; margin: 0 auto; }

/* KALP İKONU (Sola Kaydırıldı - right: 25px) */
.fav-icon { 
    position: absolute; 
    top: 10px; 
    right: 25px; /* DEĞİŞTİ: 10px yerine 25px */
    background: none; 
    border: none; 
    cursor: pointer; 
    padding: 0; 
    z-index: 10; 
}

.card-info { padding: 15px; text-align: center; position: relative; padding-bottom: 60px; }
.card-title { font-size: 13px; font-weight: 600; color: #333; line-height: 1.4; height: 36px; overflow: hidden; margin-bottom: 5px; text-align: center; }
.rating { font-size: 11px; color: #FDC200; margin-bottom: 10px; text-align: center; }
.card-bottom-row { display: flex; justify-content: space-between; align-items: center; margin-top: 5px; position: absolute; bottom: 15px; left: 15px; right: 15px; }
.prices { display: flex; flex-direction: column; align-items: flex-start; gap: 2px; }
.old-price { font-size: 12px; text-decoration: line-through; color: #999; }
.promo-label { font-size: 10px; color: #490E6F; font-weight: 600; text-align: left; }
.new-price { font-size: 18px; font-weight: 700; color: #490E6F; }
.add-btn { width: 40px; height: 40px; background-color: #490E6F; color: white; border: none; border-radius: 8px; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: background-color 0.2s; flex-shrink: 0; }
.add-btn:hover { background-color: #360655; }

/* Navigasyon (Alt Sol) */
.checkout-nav {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-top: 10px;
    margin-bottom: 30px;
}

.page-indicator {
    font-size: 14px;
    font-weight: 600;
    color: #A242A4; /* Mor */
}

.nav-buttons {
    display: flex;
    gap: 10px;
}

.nav-arrow {
    width: 32px;
    height: 32px;
    border: 1px solid #EAEAEA;
    background-color: #F9F9F9;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    color: #490E6F;
    transition: all 0.2s;
}

.nav-arrow:hover:not(:disabled) {
    background-color: #490E6F;
    color: white;
}

.nav-arrow:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}


/* --- SİPARİŞ ÖZETİ KART --- */
.summary-title { font-size: 24px; font-weight: 500; color: #280051; margin-bottom: 20px; }
.summary-card { background-color: white; border-radius: 8px; padding: 24px; box-shadow: 0 4px 12px rgba(0,0,0,0.03); position: sticky; top: 20px; border: 1px solid #f0f0f0; }
.summary-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; font-size: 14px; color: #333; }
.label-text { color: #555; font-weight: 500; }
.value { font-weight: 700; color: #280051; }
.delivery-row { display: flex; align-items: flex-start; gap: 12px; padding-bottom: 10px; }
.delivery-icon-wrapper svg { width: 24px; height: 24px; stroke: #C80079; }
.delivery-text-group { display: flex; flex-direction: column; line-height: 1.4; }
.delivery-main-text { font-size: 12px; color: #333; }
.delivery-sub-text { font-size: 12px; color: #333; font-weight: 700; }
.divider-line { height: 1px; background-color: #F0F0F0; margin: 15px 0; }
.promo-row { display: flex; justify-content: space-between; align-items: center; padding: 5px 0; cursor: pointer; }
.promo-text { font-size: 14px; font-weight: 600; color: #280051; }
.plus-icon { font-size: 24px; color: #280051; font-weight: 400; margin-left: auto; }
.inactive-text { color: #BDBDBD; }
.inactive-icon { color: #BDBDBD; }
.point-desc { font-size: 11px; color: #E0E0E0; margin: 0; }
.summary-total-container { background-color: #FCF5FA; border-radius: 6px; padding: 15px 20px; margin-top: 25px; margin-bottom: 25px; }
.summary-total-row { display: flex; justify-content: space-between; align-items: center; }
.total-label { font-size: 16px; font-weight: 700; color: #280051; text-transform: uppercase; }
.total-price { font-size: 20px; font-weight: 700; color: #280051; }
.checkout-btn { width: 100%; padding: 16px; background-color: #27AE60; color: white; border: none; border-radius: 8px; font-weight: 800; font-size: 14px; cursor: pointer; transition: background-color 0.2s; text-transform: uppercase; letter-spacing: 0.5px; }
.checkout-btn:hover { background-color: #219150; }

/* Footer Yok */
.cart-footer { display: none; }

/* Mobil */
@media (max-width: 900px) { .cart-grid { grid-template-columns: 1fr; } .checkout-cards-wrapper { grid-template-columns: repeat(2, 1fr); } }
</style>