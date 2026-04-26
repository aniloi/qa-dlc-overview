<script setup>
import logo from '../public/drivewealth-logo-white.svg'
</script>

<template>
  <div class="slidev-layout cover">
    <!-- Yellow top accent bar -->
    <div class="accent-bar" />

    <!-- Logo top-left -->
    <img :src="logo" class="logo" alt="DriveWealth" />

    <!-- Content centered -->
    <div class="content">
      <slot />
    </div>

    <!-- Yellow bottom-left decorative block -->
    <div class="deco-block" />
  </div>
</template>

<style scoped>
.slidev-layout.cover {
  background-color: #000000;
  color: #ffffff;
  position: relative;
  overflow: hidden;
}

.accent-bar {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  background-color: #FFCC40;
}

.logo {
  position: absolute;
  top: 28px;
  left: 48px;
  height: 32px;
  width: auto;
}

.content {
  position: absolute;
  bottom: 80px;
  left: 48px;
  right: 48px;
}

.deco-block {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 220px;
  height: 220px;
  background-color: #FFCC40;
  opacity: 0.08;
  border-radius: 50%;
  transform: translate(40%, 40%);
}
</style>
