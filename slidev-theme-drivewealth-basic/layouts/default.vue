<script setup>
import logo from '../public/drivewealth-logo-small.svg'
</script>

<template>
  <div class="slidev-layout default">
    <!-- Yellow top accent bar -->
    <div class="accent-bar" />

    <!-- Main content -->
    <div class="content">
      <slot />
    </div>

    <!-- Logo bottom-right -->
    <img :src="logo" class="logo" alt="DriveWealth" />
  </div>
</template>

<style scoped>
.slidev-layout.default {
  background-color: #ffffff;
  color: #000000;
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

.content {
  position: absolute;
  top: 32px;
  left: 48px;
  right: 48px;
  bottom: 56px;
  overflow: hidden;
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
