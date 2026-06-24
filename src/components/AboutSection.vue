<template>
  <section id="about" class="section about-section">
    <div class="container">
      <div class="about-grid">
        <!-- Avatar side -->
        <div class="about-visual" ref="visualRef">
          <div class="avatar-wrapper">
            <div class="avatar-ring"></div>
            <div class="avatar-initials">AH</div>
            <div class="avatar-badge">
              <span class="badge-dot"></span>
              Open to Work
            </div>
          </div>
          <div class="about-meta">
            <div class="meta-item" v-for="m in metaItems" :key="m.label">
              <span class="meta-icon">{{ m.icon }}</span>
              <div>
                <p class="meta-label">{{ m.label }}</p>
                <p class="meta-value">{{ m.value }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Text side -->
        <div class="about-text" ref="textRef">
          <p class="section-label">About Me</p>
          <h2 class="section-title">A Developer Who Understands<br/><span class="accent">Banking Systems</span></h2>
          <div class="about-body">
            <p>
              Saya adalah Frontend Developer dengan lebih dari <strong>4 tahun pengalaman</strong> membangun
              aplikasi web enterprise dan digital banking menggunakan <strong>Vue.js</strong> &amp; <strong>Quasar Framework</strong>.
            </p>
            <p>
              Terbiasa bekerja dalam ekosistem perbankan digital — mulai dari membangun
              reusable components, dynamic forms, server-side pagination, hingga integrasi REST API
              untuk kebutuhan transaksi dan monitoring data real-time.
            </p>
            <p>
              Lulus dari <strong>Universitas Trunojoyo Madura</strong> (IPK 3.54) sebagai penerima
              Beasiswa Bidikmisi, saya membawa pendekatan analitis dan kolaboratif ke setiap project.
            </p>
          </div>

          <div class="highlights">
            <div class="highlight-item" v-for="h in highlights" :key="h.text">
              <span class="highlight-check">✓</span>
              <span>{{ h.text }}</span>
            </div>
          </div>

          <a href="#contact" class="btn-primary inline-btn">Let's Work Together →</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const metaItems = [
  { icon: '📍', label: 'Location', value: 'Indonesia' },
  { icon: '💼', label: 'Experience', value: '4+ Years' },
  { icon: '🎓', label: 'Education', value: 'S1 Teknik Informatika' },
  { icon: '✉️', label: 'Email', value: 'hanafiachmad2001@gmail.com' },
]

const highlights = [
  { text: 'REST API Integration dengan Axios & Postman' },
  { text: 'Git & GitLab workflow berbasis branch' },
  { text: 'Docker & CI/CD pipeline deployment' },
  { text: 'Kolaborasi lintas tim: Backend, QA, BA' },
]
</script>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 340px 1fr;
  gap: 80px;
  align-items: start;
}

/* ===== VISUAL SIDE ===== */
.about-visual {
  display: flex;
  flex-direction: column;
  gap: 24px;
  animation: fadeUp 0.7s ease both;
}

.avatar-wrapper {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  padding: 32px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
}

.avatar-ring {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 2px solid var(--color-accent);
  animation: pulse-ring 2.5s ease infinite;
  position: absolute;
  top: 28px;
}

.avatar-initials {
  width: 110px;
  height: 110px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--color-accent) 0%, #1a6fa8 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-size: 2.2rem;
  font-weight: 700;
  color: white;
  position: relative;
  z-index: 1;
}

.avatar-badge {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px;
  background: rgba(72, 187, 120, 0.12);
  border: 1px solid rgba(72, 187, 120, 0.3);
  border-radius: 100px;
  font-size: 0.78rem;
  color: var(--color-green);
  font-family: var(--font-mono);
}

.badge-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--color-green);
  animation: pulse-ring 2s ease infinite;
}

/* Meta items */
.about-meta {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 14px;
}

.meta-icon {
  font-size: 1.1rem;
  width: 24px;
  flex-shrink: 0;
}

.meta-label {
  font-size: 0.72rem;
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 2px;
}

.meta-value {
  font-size: 0.85rem;
  color: var(--color-text-secondary);
  word-break: break-all;
}

/* ===== TEXT SIDE ===== */
.about-text {
  animation: fadeUp 0.7s ease both 0.15s;
}

.accent { color: var(--color-accent); }

.about-body {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin: 24px 0 32px;
  color: var(--color-text-secondary);
  line-height: 1.8;
}

.about-body strong {
  color: var(--color-text-primary);
  font-weight: 500;
}

.highlights {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 32px;
}

.highlight-item {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 0.92rem;
  color: var(--color-text-secondary);
}

.highlight-check {
  color: var(--color-green);
  font-weight: 700;
  flex-shrink: 0;
}

.btn-primary {
  display: inline-block;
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

/* Responsive */
@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .about-visual {
    max-width: 380px;
    margin: 0 auto;
    width: 100%;
  }
}
</style>
