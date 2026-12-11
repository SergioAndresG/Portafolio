<script setup lang="ts">
import { inject, useTemplateRef, watch } from 'vue'
import type { useMouseState } from '../../../composables/useMouseState'

const {
  as = 'div',
  translateX = 0,
  translateY = 0,
  translateZ = 0,
  rotateX = 0,
  rotateY = 0,
  rotateZ = 0,
} = defineProps<{
  as?: string
  translateX?: number
  translateY?: number
  translateZ?: number
  rotateX?: number
  rotateY?: number
  rotateZ?: number
}>()

const refElement = useTemplateRef<HTMLElement>('refElement')
const mouseState = inject<ReturnType<typeof useMouseState>>('use3DCardMouseState')

// Al entrar el cursor, el elemento se separa de la tarjeta; al salir, vuelve a su sitio.
watch(
  () => mouseState?.isMouseEntered.value,
  (entered) => {
    if (!refElement.value) return
    refElement.value.style.transform = entered
      ? `translateX(${translateX}px) translateY(${translateY}px) translateZ(${translateZ}px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) rotateZ(${rotateZ}deg)`
      : ''
  },
)
</script>

<template>
  <component :is="as" ref="refElement" class="card3d-item">
    <slot />
  </component>
</template>

<style scoped>
.card3d-item {
  transition: transform 0.5s ease-in-out;
}
</style>
