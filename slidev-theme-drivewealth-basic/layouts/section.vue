<script setup>
import logo from '../public/drivewealth-logo-small.svg'
</script>

<template>
  <div class="slidev-layout section">
    <!-- Content centered -->
    <div class="content">
      <slot />
    </div>

    <!-- Decorative circle -->
    <div class="deco-circle" />

    <!-- Logo bottom-left -->
    <img :src="logo" class="logo" alt="DriveWealth" />
  </div>
</template>

<style scoped>
.slidev-layout.section {
  background-color: #FFCC40;
  color: #000000;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.content {
  position: relative;
  z-index: 1;
  padding: 0 80px;
  text-align: center;
}

.deco-circle {
  position: absolute;
  bottom: -120px;
  right: -120px;
  width: 400px;
  height: 400px;
  border-radius: 50%;
  background-color: #000000;
  opacity: 0.06;
}

.logo {
  position: absolute;
  bottom: 28px;
  left: 48px;
  height: 20px;
  width: auto;
  opacity: 0.35;
}
</style>
