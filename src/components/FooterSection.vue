<template>
  <footer class="footer">
    <div class="container footer-inner">
      <div class="footer-logo">
        <span class="logo-bracket">&lt;</span>
        <span class="logo-name">AH</span>
        <span class="logo-bracket">/&gt;</span>
      </div>
      <p class="footer-copy">
        © {{ year }} Achmad Hanafi — Frontend Developer
      </p>
      <p class="footer-made">
        Built with <span class="heart">♥</span> using Vue.js
      </p>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  border-top: 1px solid var(--color-border);
  padding: 32px 0;
  background: var(--color-bg-secondary);
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}

.footer-logo {
  font-family: var(--font-mono);
  font-size: 1rem;
  font-weight: 500;
}
.logo-bracket { color: var(--color-accent); }
.logo-name    { color: var(--color-text-primary); margin: 0 2px; }

.footer-copy {
  font-size: 0.82rem;
  color: var(--color-text-muted);
}

.footer-made {
  font-size: 0.82rem;
  color: var(--color-text-muted);
}

.heart { color: #FC8181; }

@media (max-width: 600px) {
  .footer-inner { flex-direction: column; text-align: center; }
}
</style>
