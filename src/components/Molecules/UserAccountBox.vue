<template>
  <div class="user-account-box">
    <!-- Kullanıcı İkonu -->
    <div class="user-icon-circle">
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
        <circle cx="12" cy="7" r="4"></circle>
      </svg>
    </div>

    <!-- Yazı Alanı -->
    <div class="user-text">
      <span class="user-name">Beyza Başaran</span>
      <span class="user-sub">Hesabım</span>
    </div>
  </div>
</template>

<style scoped>
.user-account-box {
  display: flex;
  align-items: center;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 10px;
  padding: 6px 12px;
  cursor: pointer;
  transition: background 0.2s;
  height: 45px;
}

.user-account-box:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.user-icon-circle {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 10px;
}

.user-text {
  display: flex;
  flex-direction: column;
  justify-content: center;
  color: white;
  line-height: 1.2;
}

.user-name {
  font-weight: bold;
  font-size: 13px;
}

.user-sub {
  font-size: 11px;
  opacity: 0.9;
}
</style>