<template>
  <!-- MOLEKÜL: Ürünü gösteren, Button atomunu kullanan küçük kart -->
  <div class="text-center p-3 border border-purple-100 rounded-lg shadow-md hover:shadow-xl transition duration-300 transform hover:scale-[1.03] bg-gray-50">
    
    <!-- Ürün Görseli -->
    <img :src="product.imageUrl" class="w-full h-32 object-contain mb-2 rounded" 
         onerror="this.onerror=null;this.src='https://placehold.co/160x128/A78BFA/ffffff?text=Urun'">
    
    <!-- Ürün Adı -->
    <p class="text-sm font-semibold truncate text-gray-700 mt-2">{{ product.name }}</p>
    
    <!-- Fiyat -->
    <p class="text-md font-extrabold text-purple-600 mt-1">{{ product.price.toFixed(2) }} TL</p>
    
    <!-- Hızlı Sepete Ekle Butonu (Button ATOMU) -->
    <Button buttonClasses="mt-3 w-full text-xs bg-purple-500 text-white hover:bg-purple-600">
      Ekle
    </Button>
  </div>
</template>

<script>
import Button from '../Atoms/Button.vue';

export default {
  components: { Button },
  props: { 
    product: {
      type: Object,
      required: true
    }
  }
}
</script>