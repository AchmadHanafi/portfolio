<template>
  <nav class="navbar" :class="{ scrolled: isScrolled }">
    <div class="container navbar-inner">
      <a href="#home" class="navbar-logo">
        <span class="logo-bracket">&lt;</span>
        <span class="logo-name">AH</span>
        <span class="logo-bracket">/&gt;</span>
      </a>

      <ul class="navbar-links" :class="{ open: menuOpen }">
        <li v-for="item in navItems" :key="item.id">
          <a :href="`#${item.id}`" @click="menuOpen = false">{{ item.label }}</a>
        </li>
      </ul>

      <a href="mailto:hanafiachmad2001@gmail.com" class="btn-hire">
        Hire Me
      </a>

      <button class="menu-toggle" @click="menuOpen = !menuOpen" aria-label="Toggle menu">
        <span :class="{ active: menuOpen }"></span>
        <span :class="{ active: menuOpen }"></span>
        <span :class="{ active: menuOpen }"></span>
      </button>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const menuOpen = ref(false)

const navItems = [
  { id: 'about', label: 'About' },
  { id: 'skills', label: 'Skills' },
  { id: 'experience', label: 'Experience' },
  { id: 'projects', label: 'Projects' },
  { id: 'contact', label: 'Contact' },
]

function onScroll() {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 20px 0;
  transition: var(--transition);
}

.navbar.scrolled {
  background: rgba(10, 14, 26, 0.92);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--color-border);
  padding: 14px 0;
}

.navbar-inner {
  display: flex;
  align-items: center;
  gap: 40px;
}

.navbar-logo {
  font-family: var(--font-mono);
  font-size: 1.1rem;
  font-weight: 500;
  white-space: nowrap;
}
.logo-bracket { color: var(--color-accent); }
.logo-name { color: var(--color-text-primary); margin: 0 2px; }

.navbar-links {
  display: flex;
  gap: 32px;
  margin-left: auto;
}

.navbar-links a {
  font-family: var(--font-body);
  font-size: 0.9rem;
  color: var(--color-text-secondary);
  transition: color var(--transition);
  position: relative;
}

.navbar-links a::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--color-accent);
  transition: width var(--transition);
}

.navbar-links a:hover {
  color: var(--color-text-primary);
}
.navbar-links a:hover::after { width: 100%; }

.btn-hire {
  font-family: var(--font-display);
  font-size: 0.85rem;
  font-weight: 600;
  padding: 8px 20px;
  border: 1px solid var(--color-accent);
  border-radius: var(--radius-sm);
  color: var(--color-accent);
  transition: var(--transition);
  white-space: nowrap;
}
.btn-hire:hover {
  background: var(--color-accent);
  color: var(--color-bg);
}

.menu-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  margin-left: auto;
}
.menu-toggle span {
  width: 24px;
  height: 2px;
  background: var(--color-text-primary);
  border-radius: 2px;
  transition: var(--transition);
  display: block;
}

@media (max-width: 768px) {
  .navbar-links {
    display: none;
    position: fixed;
    top: 65px;
    left: 0;
    right: 0;
    background: rgba(10, 14, 26, 0.98);
    backdrop-filter: blur(20px);
    flex-direction: column;
    align-items: center;
    padding: 24px;
    gap: 20px;
    border-bottom: 1px solid var(--color-border);
  }
  .navbar-links.open { display: flex; }
  .navbar-links a { font-size: 1rem; }
  .btn-hire { display: none; }
  .menu-toggle { display: flex; }
}
</style>
