<script setup lang="ts">
// Frase con sombra de líneas que viaja letra a letra entre dos palabras.
// Cada letra es un LineShadowText; una "ventana" [inicio, fin) indica qué letras
// llevan sombra. En reposo cubre la palabra `rest`; con el cursor se desliza con
// suavidad hasta cubrir `hover`, pasando por las letras intermedias, y vuelve al salir.
import { computed, onBeforeUnmount, ref } from 'vue'
import LineShadowText from './LineShadowText.vue'

const {
  words,
  rest,
  hover,
  as = 'p',
  shadowColor = 'black',
  offset = '0.04em',
  duration = 800,
} = defineProps<{
  words: string[]
  /** Índice de la palabra con sombra en reposo. */
  rest: number
  /** Índice de la palabra con sombra al pasar el cursor. */
  hover: number
  as?: string
  shadowColor?: string
  offset?: string
  /** Duración del recorrido completo, en ms. */
  duration?: number
}>()

const letters = computed(() => {
  let index = 0
  return words.map((word) => [...word].map((char) => ({ char, index: index++ })))
})

// Rango de letras [inicio, fin) de una palabra.
function range(word: number): [number, number] {
  const start = letters.value.slice(0, word).reduce((total, w) => total + w.length, 0)
  return [start, start + letters.value[word].length]
}

const edges = ref<[number, number]>(range(rest))
const lit = (i: number) => i + 0.5 > edges.value[0] && i + 0.5 < edges.value[1]

const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
const ease = (t: number) => (t < 0.5 ? 4 * t * t * t : 1 - (-2 * t + 2) ** 3 / 2)
let target = rest
let frame = 0

// Desliza los dos bordes de la ventana hacia la palabra destino, desde donde estén
// (si el cursor sale a mitad de camino, vuelve desde ahí).
function go(word: number) {
  target = word
  cancelAnimationFrame(frame)
  const [toStart, toEnd] = range(word)
  if (reduceMotion) {
    edges.value = [toStart, toEnd]
    return
  }
  const [fromStart, fromEnd] = edges.value
  const begin = performance.now()
  const tick = (now: number) => {
    const t = Math.min((now - begin) / duration, 1)
    const k = ease(t)
    edges.value = [fromStart + (toStart - fromStart) * k, fromEnd + (toEnd - fromEnd) * k]
    if (t < 1) frame = requestAnimationFrame(tick)
  }
  frame = requestAnimationFrame(tick)
}

function onEnter(e: PointerEvent) {
  if (e.pointerType === 'mouse') go(hover)
}
function onLeave(e: PointerEvent) {
  if (e.pointerType === 'mouse') go(rest)
}
// En táctil no hay hover: cada toque manda la sombra a la otra palabra.
function onDown(e: PointerEvent) {
  if (e.pointerType !== 'mouse') go(target === rest ? hover : rest)
}

onBeforeUnmount(() => cancelAnimationFrame(frame))
</script>

<template>
  <component :is="as" @pointerenter="onEnter" @pointerleave="onLeave" @pointerdown="onDown">
    <span class="ls-sr-only">{{ words.join(' ') }}</span>
    <template v-for="(word, w) in letters" :key="w">
      <span class="ls-word" aria-hidden="true">
        <LineShadowText
          v-for="letter in word"
          :key="letter.index"
          :shadow-color="shadowColor"
          :offset="offset"
          :active="lit(letter.index)"
        >{{ letter.char }}</LineShadowText>
      </span>{{ w < letters.length - 1 ? ' ' : '' }}
    </template>
  </component>
</template>

<style scoped>
/* Una palabra nunca se parte entre letras al saltar de línea. */
.ls-word {
  display: inline-block;
  white-space: nowrap;
}

.ls-sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
  border: 0;
}
</style>
