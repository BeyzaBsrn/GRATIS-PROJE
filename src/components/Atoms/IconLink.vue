<template>
  <div class="icon-link-wrapper">
    <!-- İkonu SVG olarak veya emoji olarak alabiliriz -->
    <span class="icon">
        <slot></slot> <!-- İçeriği dışarıdan alacağız -->
    </span>
  </div>
</template>

<style scoped>
.icon-link-wrapper {
  color: white;
  font-size: 24px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  transition: transform 0.2s;
}

.icon-link-wrapper:hover {
  transform: scale(1.1);
}
</style>