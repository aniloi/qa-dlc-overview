<script setup>
import logo from '../public/drivewealth-logo-small.svg'
</script>

<template>
  <div class="slidev-layout two-cols">
    <!-- Yellow top accent bar -->
    <div class="accent-bar" />

    <!-- Header slot (h1) -->
    <div class="header">
      <slot name="default" />
    </div>

    <!-- Left column -->
    <div class="col-left">
      <slot name="left" />
    </div>

    <!-- Yellow vertical divider -->
    <div class="divider" />

    <!-- Right column -->
    <div class="col-right">
      <slot name="right" />
    </div>

    <!-- Logo bottom-right -->
    <img :src="logo" class="logo" alt="DriveWealth" />
  </div>
</template>

<style scoped>
.slidev-layout.two-cols {
  background-color: #ffffff;
  color: #000000;
  position: relative;
  overflow: hidden;
  display: grid;
  grid-template-rows: auto 1fr;
  grid-template-columns: 1fr 4px 1fr;
  grid-template-areas:
    "header header header"
    "left divider right";
  gap: 0 24px;
  padding: 36px 48px 56px;
}

.accent-bar {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  background-color: #FFCC40;
}

.header {
  grid-area: header;
  margin-bottom: 16px;
}

.col-left {
  grid-area: left;
  overflow: auto;
}

.divider {
  grid-area: divider;
  background-color: #FFCC40;
  border-radius: 2px;
}

.col-right {
  grid-area: right;
  overflow: auto;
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
