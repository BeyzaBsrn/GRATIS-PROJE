<template>
  <!-- Logoya tıklandığında anasayfaya gitmesi için genellikle bir link (a href) içine alınır -->
  <a href="/" class="logo-container">
    <img src="@/assets/gratis-logo.webp" alt="Gratis" class="logo-image" />
  </a>
</template>

<style scoped>
.logo-container {
  display: inline-block;
  line-height: 0; /* Resmin altında boşluk kalmaması için */
}

.logo-image {
  height: 100%; /* Kapsayıcısının yüksekliğine uyar */
  width: auto;  /* Orantılı genişler */
  max-height: 50px; /* Header içinde çok büyük durmaması için sınır koyduk */
  object-fit: contain;
}
</style>