<template>
  <div class="card3d-body">
    <slot />
  </div>
</template>

<style scoped>
.card3d-body {
  flex: 1;
  transform-style: preserve-3d;
}
</style>
