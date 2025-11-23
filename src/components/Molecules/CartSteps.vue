<template>
  <div class="cart-steps-wrapper">
    <!-- Sepetim (Aktif Adım) -->
    <div class="step-link active">
      <!-- Sepet SVG'si (image_7a9c1a.png) -->
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#490E6F" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1"></circle><circle cx="20" cy="21" r="1"></circle><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path></svg>
      <span>Sepetim</span>
    </div>
    
    <!-- Ayırıcı Çizgi (image_7aedf6.png) -->
    <div class="divider"></div>
    
    <!-- Teslimat -->
    <div class="step-link">
      <!-- Teslimat SVG'si (image_7a9c3c.png) -->
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#C88EC9" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 17H2L3 10V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v5l1 7Z"></path><path d="M12 17v5M9 19h6"></path></svg>
      <span>Teslimat</span>
    </div>
    
    <!-- Ayırıcı Çizgi -->
    <div class="divider"></div>
    
    <!-- Ödeme -->
    <div class="step-link">
      <!-- Ödeme SVG'si (image_7aee3a.png) -->
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#C88EC9" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="5" width="20" height="14" rx="2"></rect><line x1="2" y1="10" x2="22" y2="10"></line></svg>
      <span>Ödeme</span>
    </div>
    
    <!-- Ayırıcı Çizgi -->
    <div class="divider"></div>
    
    <!-- Sipariş Özeti -->
    <div class="step-link">
      <!-- Sipariş Özeti SVG'si (image_7aee19.png) -->
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#C88EC9" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="16" y1="13" x2="8" y2="13"></line><line x1="16" y1="17" x2="8" y2="17"></line><polyline points="10 9 9 9 9 3"></polyline></svg>
      <span>Sipariş Özeti</span>
    </div>
  </div>
</template>

<script setup>
// Adım mantığı (active/completed) burada props ile yönetilebilir
</script>

<style scoped>
/* Sepet adımları kapsayıcısı */
.cart-steps-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 20px;
  padding: 10px 0;
}

.step-link {
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  padding: 5px 15px;
}

/* Yazı Stilleri */
.step-link span {
  font-size: 12px;
  font-weight: 600;
  color: #C88EC9; /* Pasif Mor (#C88EC9) */
  margin-top: 5px;
}

/* Aktif Adım */
.step-link.active span {
  color: #490E6F; /* Aktif Koyu Mor */
}

.step-link.active svg {
  stroke: #490E6F;
}

/* Ayırıcı Çizgi */
.divider {
  width: 50px;
  height: 1px;
  background-color: #E5E5E5; /* Gri çizgi (image_7aedf6.png) */
  margin: 0 5px;
}

/* SVG ikonların boyutu ve rengi */
.step-link svg {
  width: 24px;
  height: 24px;
  transition: stroke 0.2s;
}

@media (max-width: 768px) {
    .cart-steps-wrapper {
        justify-content: space-between;
        padding: 0 10px;
    }
    .divider {
        width: 10px;
    }
    .step-link span {
        display: none; /* Mobilde yazıyı gizle */
    }
    .step-link svg {
        width: 20px;
        height: 20px;
    }
}
</style>