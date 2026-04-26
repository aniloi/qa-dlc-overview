<script setup>
import logo from '../public/drivewealth-logo-small.svg'
</script>

<template>
  <div class="slidev-layout intro">
    <!-- Black left accent bar -->
    <div class="accent-bar" />

    <!-- Content centered vertically -->
    <div class="content">
      <slot />
    </div>

    <!-- Small logo bottom-right -->
    <img :src="logo" class="logo" alt="DriveWealth" />
  </div>
</template>

<style scoped>
.slidev-layout.intro {
  background-color: #FFCC40;
  color: #000000;
  position: relative;
  overflow: hidden;
}

.accent-bar {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 6px;
  background-color: #000000;
}

.content {
  position: absolute;
  top: 50%;
  left: 64px;
  right: 48px;
  transform: translateY(-50%);
}

.logo {
  position: absolute;
  bottom: 28px;
  right: 48px;
  height: 24px;
  width: auto;
  opacity: 0.4;
}
</style>
