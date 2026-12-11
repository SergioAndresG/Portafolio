<script setup lang="ts">
import { ref } from 'vue'
import { useRevealOnScroll } from '../composables/useRevealOnScroll'
import LogoGrid, { type LogoItem } from './ui/LogoGrid.vue'

const sectionRef = ref(null)
const { isVisible: StackVisible } = useRevealOnScroll(sectionRef)

// La pista se oculta en cuanto la persona prueba el efecto.
const discovered = ref(false)

const devicon = (path: string) => `https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/${path}`

// Orden pensado para el diseño en 2 columnas: filas de igual alto
// (Frontend junto a Herramientas, Backend junto a Base de datos).
const groups: { label: string; columns: number; items: LogoItem[] }[] = [
  {
    label: 'Frontend',
    columns: 4,
    items: [
      { name: 'HTML', icon: devicon('html5/html5-original.svg'), color: '#e34f26' },
      { name: 'CSS3', icon: devicon('css3/css3-original.svg'), color: '#2965f1' },
      { name: 'TypeScript', icon: devicon('typescript/typescript-original.svg'), color: '#3178c6' },
      { name: 'JavaScript', icon: devicon('javascript/javascript-original.svg'), color: '#f7df1e' },
      { name: 'Vue.js', icon: devicon('vuejs/vuejs-original.svg'), color: '#42b883' },
      { name: 'React', icon: devicon('react/react-original.svg'), color: '#61dafb' },
      { name: 'Nuxt', icon: devicon('nuxtjs/nuxtjs-original.svg'), color: '#00dc82' },
      { name: 'Tailwind', icon: devicon('tailwindcss/tailwindcss-original.svg'), color: '#38bdf8' },
    ],
  },
  {
    label: 'Herramientas',
    columns: 3,
    items: [
      { name: 'Git', icon: devicon('git/git-original.svg'), color: '#f05032' },
      { name: 'GitLab', icon: devicon('gitlab/gitlab-original.svg'), color: '#fc6d26' },
      { name: 'GitLab CI/CD', icon: devicon('gitlab/gitlab-original.svg'), color: '#fc6d26' },
      { name: 'GitHub', icon: devicon('github/github-original.svg'), color: '#ffffff', invert: true },
      { name: 'Docker', icon: devicon('docker/docker-original.svg'), color: '#2496ed' },
      { name: 'Vite', icon: devicon('vitejs/vitejs-original.svg'), color: '#646cff' },
    ],
  },
  {
    label: 'Backend',
    columns: 3,
    items: [
      { name: 'Python', icon: devicon('python/python-original.svg'), color: '#4b8bbe' },
      { name: 'FastAPI', icon: devicon('fastapi/fastapi-original.svg'), color: '#14b8a6' },
      { name: 'Java', icon: devicon('java/java-original.svg'), color: '#f89820' },
    ],
  },
  {
    label: 'Base de datos',
    columns: 2,
    items: [
      { name: 'MySQL', icon: devicon('mysql/mysql-original.svg'), color: '#4f9cc8' },
      { name: 'PostgreSQL', icon: devicon('postgresql/postgresql-original.svg'), color: '#5b8fc7' },
    ],
  },
]
</script>

<template>
  <section class="tech-stack-section" id="stack" ref="sectionRef" :class="{'visible': StackVisible}">
    <!-- Línea animada con scroll -->
    <div class="linea-container" >
      <hr class="linea-scroll" :class="{ visible: StackVisible }">
    </div>
    <!-- Efectos de fondo -->
    <div class="background-effects">
      <div class="blob blob-1"></div>
      <div class="blob blob-2"></div>
    </div>

    <div class="container">
      <!-- Header principal -->
      <div class="header" :class="{ visible: StackVisible }">
        <h2 class="title">Tech Stack</h2>
        <p class="subtitle">
          Tecnologías que domino y utilizo en mis proyectos
        </p>
        <!-- Pista visual del efecto (decorativa para el lector de pantalla) -->
        <p class="stack-hint" :class="{ 'is-hidden': discovered }" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M22 14a8 8 0 0 1-8 8" />
            <path d="M18 11v-1a2 2 0 0 0-2-2a2 2 0 0 0-2 2" />
            <path d="M14 10V9a2 2 0 0 0-2-2a2 2 0 0 0-2 2v1" />
            <path d="M10 9.5V4a2 2 0 0 0-2-2a2 2 0 0 0-2 2v10" />
            <path d="M18 11a2 2 0 1 1 4 0v3a8 8 0 0 1-8 8h-2c-2.8 0-4.5-.86-5.99-2.34l-3.6-3.6a2 2 0 0 1 2.83-2.82L7 15" />
          </svg>
          <span class="stack-hint__hover">Pasa el cursor sobre una tecnología</span>
          <span class="stack-hint__touch">Toca una tecnología</span>
        </p>
      </div>

      <!-- Una carta por área, cada una con su rejilla de logos en 3D -->
      <div class="stack-cards">
        <article
          v-for="(group, index) in groups"
          :key="group.label"
          class="stack-card"
          :class="{ visible: StackVisible }"
          :style="{ '--i': index }"
        >
          <h3 class="stack-card__title">{{ group.label }}</h3>
          <LogoGrid
            :items="group.items"
            :columns="group.columns"
            :label="`Tecnologías de ${group.label}`"
            :demo="StackVisible"
            :demo-delay="500 + index * 250"
            @interact="discovered = true"
          />
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* === LÍNEAS DIVISORAS === */
.linea-superior {
  width: 200px;
  height: 2px;
  background-color: #fefff04d;
  border: none;
  margin: 17px auto 0 2rem;
  transition: width 0.3s ease;
}

.linea-container {
  display: flex;
  justify-content: center;
  margin-top: 5rem;
  padding: 0 2rem;
}

.linea-scroll {
  width: 200px;
  height: 2px;
  background: linear-gradient(90deg,
    rgba(154, 154, 154, 0.2) 0%,
    rgba(240, 248, 255, 0.6) 50%,
    rgba(154, 154, 154, 0.2) 100%
  );
  border: none;
  transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  max-width: 880px;
}

.linea-scroll.visible {
  width: 880px;
}
.tech-stack-section {
  position: relative;
  padding: 1rem 0;
  overflow: hidden;
  min-height: 100vh;
}

/* Efectos de fondo */
.background-effects {
  position: absolute;
  inset: 0;
  opacity: 0.2;
  pointer-events: none;
}

.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
}

.blob-1 {
  top: 10rem;
  left: 2.5rem;
  width: 18rem;
  height: 18rem;
  background: #a855f7;
  animation: float 8s ease-in-out infinite;
}

.blob-2 {
  bottom: 5rem;
  right: 2.5rem;
  width: 24rem;
  height: 24rem;
  background: #3b82f6;
  animation: float 10s ease-in-out infinite reverse;
}

@keyframes float {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(30px, -30px) scale(1.1); }
}

/* Container */
.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 1.4rem;
  position: relative;
  z-index: 10;
  text-align: center;
  
}
/* Header */
.header {
  text-align: center;
  margin-bottom: 4rem;
  opacity: 0;
  transform: translateY(-40px);
  transition: all 0.7s ease;
}

.header.visible {
  opacity: 1;
  transform: translateY(0);
}

.title {
  font-size: 3rem;
  font-weight: 700;
  color: white;
  margin-bottom: 1rem;
}

.subtitle {
  font-size: 1.25rem;
  color: #cbd5e1;
  transition-delay: 150ms;
}

/* === Pista del efecto === */
.stack-hint {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  margin: 1rem 0 0;
  font-size: 0.9rem;
  color: #94a3b8;
  transition: opacity 0.4s ease;
}

.stack-hint svg {
  width: 1.1rem;
  height: 1.1rem;
}

.stack-hint.is-hidden {
  opacity: 0;
}

.stack-hint__touch {
  display: none;
}

/* Pantallas táctiles: no hay cursor, se invita a tocar. */
@media (hover: none) {
  .stack-hint__hover {
    display: none;
  }

  .stack-hint__touch {
    display: inline;
  }
}

/* === Cartas por área === */
.stack-cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.5rem;
}

.stack-card {
  padding: 1.5rem 2rem 2.25rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 1rem;
  opacity: 0;
  transform: translateY(24px);
  transition:
    opacity 0.6s ease,
    transform 0.6s ease;
  transition-delay: calc(var(--i) * 100ms);
}

.stack-card.visible {
  opacity: 1;
  transform: none;
}

.stack-card__title {
  margin: 0 0 1.5rem;
  font-size: 1.25rem;
  font-weight: 600;
  color: white;
}

@media (max-width: 900px) {
  .stack-cards {
    grid-template-columns: 1fr;
    max-width: 640px;
    margin: 0 auto;
  }
}

@media (max-width: 768px) {
  .title {
    font-size: 2rem;
  }

  .subtitle {
    font-size: 1rem;
  }

  .stack-card {
    padding: 1.25rem 1.25rem 1.75rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .stack-card {
    transform: none;
    transition: opacity 0.3s ease;
  }

  .blob {
    animation: none;
  }
}
</style>
