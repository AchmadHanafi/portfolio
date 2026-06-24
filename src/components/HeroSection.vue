<template>
  <section id="home" class="hero">
    <!-- Background grid -->
    <div class="hero-grid" aria-hidden="true"></div>

    <div class="container hero-inner">
      <div class="hero-content">
        <!-- Terminal window signature element -->
        <div class="terminal" aria-hidden="true">
          <div class="terminal-bar">
            <span class="dot red"></span>
            <span class="dot yellow"></span>
            <span class="dot green"></span>
            <span class="terminal-title">achmad@portfolio ~ </span>
          </div>
          <div class="terminal-body">
            <span class="prompt">$ </span>
            <span class="cmd">whoami</span>
            <br />
            <span class="output">frontend-developer --vue --quasar --banking</span>
            <br />
            <span class="prompt">$ </span>
            <span class="cmd">experience</span>
            <br />
            <span class="output accent">4+ years building enterprise &amp; digital banking apps</span>
            <br />
            <span class="prompt">$ <span class="cursor">|</span></span>
          </div>
        </div>

        <div class="hero-text">
          <p class="hero-eyebrow">Hi, I'm</p>
          <h1 class="hero-name">Achmad Hanafi</h1>
          <h2 class="hero-role">
            <span class="typed-text">{{ displayText }}</span>
            <span class="cursor-blink">|</span>
          </h2>
          <p class="hero-description">
            Frontend Developer specializing in <strong>Vue.js</strong> &amp; <strong>Quasar Framework</strong>.
            Building scalable, responsive web applications for enterprise and digital banking since 2022.
          </p>
          <div class="hero-cta">
            <a href="#projects" class="btn-primary">View Projects</a>
            <a href="#contact" class="btn-ghost">Get in Touch</a>
          </div>
          <div class="hero-stats">
            <div class="stat" v-for="s in stats" :key="s.label">
              <span class="stat-value">{{ s.value }}</span>
              <span class="stat-label">{{ s.label }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Gradient orbs -->
    <div class="orb orb-1" aria-hidden="true"></div>
    <div class="orb orb-2" aria-hidden="true"></div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const roles = [
  'Vue.js Developer',
  'Quasar Framework Expert',
  'Digital Banking Dev',
  'Frontend Engineer',
]

const displayText = ref('')
let roleIndex = 0
let charIndex = 0
let isDeleting = false
let timer = null

function type() {
  const current = roles[roleIndex]
  if (!isDeleting) {
    displayText.value = current.slice(0, ++charIndex)
    if (charIndex === current.length) {
      isDeleting = true
      timer = setTimeout(type, 1800)
      return
    }
  } else {
    displayText.value = current.slice(0, --charIndex)
    if (charIndex === 0) {
      isDeleting = false
      roleIndex = (roleIndex + 1) % roles.length
    }
  }
  timer = setTimeout(type, isDeleting ? 60 : 90)
}

const stats = [
  { value: '4+', label: 'Years Exp.' },
  { value: '7+', label: 'Projects' },
  { value: '5+', label: 'Banks Served' },
]

onMounted(() => { timer = setTimeout(type, 600) })
onUnmounted(() => clearTimeout(timer))
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding-top: 80px;
}

/* Background grid */
.hero-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(45, 156, 219, 0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(45, 156, 219, 0.04) 1px, transparent 1px);
  background-size: 48px 48px;
  pointer-events: none;
}

/* Orbs */
.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  pointer-events: none;
}
.orb-1 {
  width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(45,156,219,0.12) 0%, transparent 70%);
  top: -100px; right: -100px;
}
.orb-2 {
  width: 400px; height: 400px;
  background: radial-gradient(circle, rgba(246,173,85,0.08) 0%, transparent 70%);
  bottom: -80px; left: -80px;
}

.hero-inner {
  position: relative;
  z-index: 1;
  width: 100%;
  padding: 40px 24px;
}

.hero-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 64px;
  align-items: center;
}

/* ===== TERMINAL ===== */
.terminal {
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: var(--shadow-card), var(--shadow-glow);
  animation: fadeUp 0.8s ease both 0.2s;
}

.terminal-bar {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 16px;
  background: rgba(255,255,255,0.04);
  border-bottom: 1px solid var(--color-border);
}

.dot {
  width: 12px; height: 12px;
  border-radius: 50%;
}
.dot.red    { background: #FF5F57; }
.dot.yellow { background: #FFBD2E; }
.dot.green  { background: #28CA41; }

.terminal-title {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--color-text-muted);
  margin-left: 8px;
}

.terminal-body {
  padding: 20px;
  font-family: var(--font-mono);
  font-size: 0.85rem;
  line-height: 2;
}

.prompt  { color: var(--color-green); }
.cmd     { color: var(--color-accent); }
.output  { color: var(--color-text-secondary); }
.output.accent { color: var(--color-amber); }

.cursor {
  animation: blink 1s step-end infinite;
  color: var(--color-accent);
}

/* ===== HERO TEXT ===== */
.hero-text {
  animation: fadeUp 0.8s ease both 0.4s;
}

.hero-eyebrow {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--color-accent);
  margin-bottom: 10px;
  letter-spacing: 0.05em;
}

.hero-name {
  font-family: var(--font-display);
  font-size: clamp(2.2rem, 5vw, 3.6rem);
  font-weight: 700;
  line-height: 1.1;
  background: linear-gradient(135deg, #E8EDF5 0%, #8A9BB8 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 10px;
}

.hero-role {
  font-family: var(--font-display);
  font-size: clamp(1.1rem, 2.5vw, 1.4rem);
  font-weight: 500;
  color: var(--color-accent);
  margin-bottom: 20px;
  min-height: 2rem;
}

.cursor-blink {
  animation: blink 1s step-end infinite;
  color: var(--color-accent);
}

.hero-description {
  font-size: 1rem;
  color: var(--color-text-secondary);
  line-height: 1.8;
  margin-bottom: 32px;
  max-width: 480px;
}

.hero-description strong {
  color: var(--color-text-primary);
  font-weight: 500;
}

/* CTA buttons */
.hero-cta {
  display: flex;
  gap: 16px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.btn-primary {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 0.9rem;
  padding: 12px 28px;
  background: var(--color-accent);
  color: var(--color-bg);
  border-radius: var(--radius-sm);
  transition: var(--transition);
}
.btn-primary:hover {
  background: #3AACF0;
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(45,156,219,0.35);
}

.btn-ghost {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 0.9rem;
  padding: 12px 28px;
  border: 1px solid var(--color-border);
  color: var(--color-text-secondary);
  border-radius: var(--radius-sm);
  transition: var(--transition);
}
.btn-ghost:hover {
  border-color: var(--color-accent-dim);
  color: var(--color-text-primary);
  transform: translateY(-2px);
}

/* Stats */
.hero-stats {
  display: flex;
  gap: 32px;
  padding-top: 32px;
  border-top: 1px solid var(--color-border);
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-value {
  font-family: var(--font-display);
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--color-accent);
  line-height: 1;
}

.stat-label {
  font-size: 0.78rem;
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

/* Responsive */
@media (max-width: 900px) {
  .hero-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .terminal { order: 2; }
  .hero-text { order: 1; }
}

@media (max-width: 480px) {
  .hero-stats { gap: 20px; }
  .stat-value { font-size: 1.4rem; }
}
</style>
