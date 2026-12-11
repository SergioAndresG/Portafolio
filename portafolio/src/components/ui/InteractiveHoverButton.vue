<script setup lang="ts">
// Botón que se rellena desde el punto al pasar el cursor (adaptado de Inspira UI, sin Tailwind).
// Con href se dibuja como enlace; el resto de atributos (target, rel…) pasa al elemento.
const { text = 'Button', href } = defineProps<{ text?: string; href?: string }>()
</script>

<template>
  <component :is="href ? 'a' : 'button'" :href="href" :type="href ? undefined : 'button'" class="ihb">
    <span class="ihb__base">
      <span class="ihb__dot" />
      <span class="ihb__text">{{ text }}</span>
    </span>
    <!-- Copia visual del texto con flecha; el lector de pantalla ya lee el texto de arriba. -->
    <span class="ihb__hover" aria-hidden="true">
      <span>{{ text }}</span>
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path d="M5 12h14" />
        <path d="m12 5 7 7-7 7" />
      </svg>
    </span>
  </component>
</template>

<style scoped>
.ihb {
  /* Paleta blanco y negro, como el original en modo oscuro. */
  --ihb-primary: #fafafa;
  --ihb-on-primary: #0a0a0a;
  --ihb-ease: cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  display: inline-flex;
  align-items: center;
  min-height: 2.75rem;
  padding: 0 1.5rem;
  overflow: hidden;
  isolation: isolate;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 9999px;
  background: #0a0a0a;
  color: #fafafa;
  font: inherit;
  font-size: 0.875rem;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.ihb__base {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.ihb__dot {
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 0.5rem;
  background: var(--ihb-primary);
  transition: transform 0.3s var(--ihb-ease);
}

.ihb__text {
  white-space: nowrap;
  transition: transform 0.3s var(--ihb-ease), opacity 0.3s var(--ihb-ease);
}

.ihb__hover {
  position: absolute;
  inset: 0;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  color: var(--ihb-on-primary);
  white-space: nowrap;
  opacity: 0;
  transform: translateX(3rem);
  transition: transform 0.3s var(--ihb-ease), opacity 0.3s var(--ihb-ease);
}

.ihb__hover svg {
  flex: none;
  width: 1.1rem;
  height: 1.1rem;
}

/* El punto crece hasta llenar el botón, el texto sale y entra la copia con flecha. */
.ihb:hover .ihb__dot,
.ihb:focus-visible .ihb__dot {
  transform: scale(100.8);
}

.ihb:hover .ihb__text,
.ihb:focus-visible .ihb__text {
  transform: translateX(3rem);
  opacity: 0;
}

.ihb:hover .ihb__hover,
.ihb:focus-visible .ihb__hover {
  transform: translateX(0);
  opacity: 1;
}

.ihb:focus-visible {
  outline: 2px solid #fff;
  outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {
  .ihb__dot,
  .ihb__text,
  .ihb__hover {
    transition: none;
  }
}
</style>
