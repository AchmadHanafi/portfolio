<template>
  <section id="experience" class="section experience-section">
    <div class="container">
      <div class="exp-layout">
        <!-- Left: Header + Education -->
        <div class="exp-sidebar">
          <p class="section-label">Career</p>
          <h2 class="section-title">Work Experience</h2>
          <p class="section-subtitle">Perjalanan karir sebagai Frontend Developer di ekosistem enterprise dan digital banking.</p>

          <div class="edu-card">
            <div class="edu-icon">🎓</div>
            <div>
              <p class="edu-school">Universitas Trunojoyo Madura</p>
              <p class="edu-degree">S1 Teknik Informatika</p>
              <p class="edu-period">Agustus 2017 – Maret 2022</p>
              <div class="edu-badges">
                <span class="badge">IPK 3.54 / 4.00</span>
                <span class="badge accent">Beasiswa Bidikmisi</span>
              </div>
            </div>
          </div>

          <div class="achievement-card">
            <p class="ach-label">Achievements</p>
            <div class="ach-item" v-for="a in achievements" :key="a">
              <span class="ach-star">★</span>
              <span>{{ a }}</span>
            </div>
          </div>
        </div>

        <!-- Right: Timeline -->
        <div class="exp-timeline">
          <div class="timeline-item" v-for="(item, i) in experience" :key="i">
            <div class="timeline-connector">
              <div class="timeline-dot"></div>
              <div class="timeline-line" v-if="i < experience.length - 1"></div>
            </div>
            <div class="timeline-card">
              <div class="card-header">
                <div>
                  <h3 class="job-title">{{ item.role }}</h3>
                  <p class="job-company">{{ item.company }}</p>
                </div>
                <span class="job-period">{{ item.period }}</span>
              </div>
              <ul class="job-bullets">
                <li v-for="b in item.bullets" :key="b">{{ b }}</li>
              </ul>
              <div class="job-stack">
                <span v-for="s in item.stack" :key="s" class="stack-tag">{{ s }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const experience = [
  {
    role: 'Frontend Developer',
    company: 'PT. Primavisi Globalindo / PT. Dwidasa Samsara Indonesia (PT. Sarana Pactindo Group)',
    period: 'Mei 2022 – Sekarang',
    bullets: [
      'Mengembangkan & memelihara aplikasi web Vue.js dan Quasar untuk enterprise & digital banking',
      'Membuat reusable components, dynamic forms, dan responsive layouts untuk efisiensi fitur',
      'Implementasi REST API dengan Axios untuk transaksi dan monitoring data',
      'Membangun server-side pagination, filtering, dynamic table untuk data besar',
      'Debugging & troubleshooting via Chrome DevTools, Postman, MobaXterm',
      'Kolaborasi lintas tim: Backend, QA, Business Analyst',
      'Mengelola source code dengan Git/GitLab berbasis branch workflow',
      'Mendukung deployment dengan Docker & CI/CD pipeline',
    ],
    stack: ['Vue.js', 'Quasar Framework', 'REST API', 'Git', 'Docker', 'CI/CD'],
  },
]

const achievements = [
  'Top 7 dari 33 Penulis Terbaik (280 peserta) antologi esai "Berangkat dari Pengalaman" — Tebuireng Media Group',
  'Juara 3 Lomba Menulis Opini Hari Santri Nasional 2021 — DKC Garda Bangsa Bangkalan',
]
</script>

<style scoped>
.exp-layout {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 64px;
  align-items: start;
}

/* ===== SIDEBAR ===== */
.exp-sidebar {
  position: sticky;
  top: 100px;
}

.edu-card {
  display: flex;
  gap: 16px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 20px;
  margin-top: 32px;
}

.edu-icon {
  font-size: 1.4rem;
  flex-shrink: 0;
}

.edu-school {
  font-family: var(--font-display);
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: 4px;
}

.edu-degree {
  font-size: 0.82rem;
  color: var(--color-text-secondary);
  margin-bottom: 4px;
}

.edu-period {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--color-text-muted);
  margin-bottom: 12px;
}

.edu-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.badge {
  font-size: 0.7rem;
  padding: 3px 10px;
  border-radius: 100px;
  background: rgba(255,255,255,0.05);
  border: 1px solid var(--color-border);
  color: var(--color-text-secondary);
}
.badge.accent {
  background: rgba(45, 156, 219, 0.1);
  border-color: rgba(45, 156, 219, 0.3);
  color: var(--color-accent);
}

/* Achievements */
.achievement-card {
  margin-top: 20px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 20px;
}

.ach-label {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--color-accent);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 14px;
}

.ach-item {
  display: flex;
  gap: 10px;
  font-size: 0.82rem;
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: 12px;
}

.ach-star { color: var(--color-amber); flex-shrink: 0; }

/* ===== TIMELINE ===== */
.exp-timeline {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.timeline-item {
  display: flex;
  gap: 24px;
}

.timeline-connector {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex-shrink: 0;
}

.timeline-dot {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--color-accent);
  border: 2px solid var(--color-bg);
  box-shadow: 0 0 0 3px rgba(45, 156, 219, 0.25);
  margin-top: 4px;
  flex-shrink: 0;
}

.timeline-line {
  width: 1px;
  flex: 1;
  background: var(--color-border);
  margin: 8px 0;
  min-height: 24px;
}

.timeline-card {
  flex: 1;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 24px;
  margin-bottom: 24px;
  transition: var(--transition);
}
.timeline-card:hover {
  border-color: var(--color-border-hover);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 16px;
}

.job-title {
  font-family: var(--font-display);
  font-size: 1rem;
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: 4px;
}

.job-company {
  font-size: 0.82rem;
  color: var(--color-accent);
  line-height: 1.4;
}

.job-period {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--color-text-muted);
  white-space: nowrap;
  padding: 4px 10px;
  background: rgba(255,255,255,0.04);
  border-radius: 100px;
  border: 1px solid var(--color-border);
  flex-shrink: 0;
}

.job-bullets {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 16px;
}

.job-bullets li {
  font-size: 0.875rem;
  color: var(--color-text-secondary);
  line-height: 1.6;
  padding-left: 16px;
  position: relative;
}
.job-bullets li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--color-accent-dim);
  font-size: 0.75rem;
}

.job-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  padding-top: 16px;
  border-top: 1px solid var(--color-border);
}

.stack-tag {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  padding: 3px 10px;
  background: rgba(45, 156, 219, 0.08);
  border: 1px solid rgba(45, 156, 219, 0.2);
  border-radius: 100px;
  color: var(--color-accent-dim);
}

@media (max-width: 900px) {
  .exp-layout {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .exp-sidebar { position: static; }
  .card-header { flex-direction: column; }
}
</style>
