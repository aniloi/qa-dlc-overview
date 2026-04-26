<script setup>
import logo from '../public/drivewealth-logo-small.svg'
</script>

<template>
  <div class="slidev-layout center">
    <div class="accent-bar" />
    <div class="content">
      <slot />
    </div>
    <img :src="logo" class="logo" alt="DriveWealth" />
  </div>
</template>

<style scoped>
.slidev-layout.center {
  background-color: #ffffff;
  color: #000000;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.accent-bar {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  background-color: #FFCC40;
}

.content {
  text-align: center;
  padding: 48px;
}

.logo {
  position: absolute;
  bottom: 20px;
  right: 48px;
  height: 20px;
  width: auto;
  opacity: 0.35;
}
</style>
