<template>
  <div class="nav-wrapper">
    <div class="container">
      <nav class="nav-menu">
        <ul>
          <li v-for="(item, index) in menuItems" :key="index">
            <a href="#">{{ item }}</a>
          </li>
        </ul>
      </nav>
    </div>
  </div>
</template>

<script setup>
const menuItems = [
  "Makyaj",
  "Cilt Bakım",
  "Saç Bakım",
  "Parfüm & Deodorant",
  "Erkek Bakım",
  "Kişisel Bakım",
  "Anne & Bebek",
  "Ev & Yaşam",
  "Moda & Aksesuar",
  "Süpermarket",
  "Elektrikli Ürünler"
];
</script>

<style scoped>
.nav-wrapper {
  background-color: white; /* Arka plan beyaz */
  border-bottom: 1px solid #eee; /* İnce alt çizgi */
  padding: 12px 0;
}

.container {
  width: 90%;
  max-width: 1250px;
  margin: 0 auto;
}

.nav-menu ul {
  display: flex;
  justify-content: space-between; /* Eşit aralıklarla yay */
  align-items: center;
  flex-wrap: wrap; /* Ekran küçülürse alt satıra geçebilsin */
  list-style: none;
  padding: 0;
  margin: 0;
}

.nav-menu li a {
  /* Gratis'in koyu mor rengi */
  color: var(--gratis-dark); 
  font-weight: 700; /* Kalın yazı */
  font-size: 13px;
  text-decoration: none;
  text-transform: uppercase; /* Opsiyonel: Hepsi büyük harf olsun istersen açabilirsin, şu an resimdeki gibi normal */
  transition: color 0.2s;
  white-space: nowrap; /* Metinlerin aşağı kaymasını engeller */
}

.nav-menu li a:hover {
  color: var(--gratis-light); /* Üzerine gelince açık mor olsun */
}
</style>