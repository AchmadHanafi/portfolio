<template>
  <section id="projects" class="section projects-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">Portfolio</p>
        <h2 class="section-title">Projects</h2>
        <p class="section-subtitle">Sistem nyata yang saya kembangkan untuk institusi keuangan dan pasar modal Indonesia.</p>
      </div>

      <!-- Filter -->
      <div class="filter-tabs">
        <button
          v-for="tab in tabs"
          :key="tab"
          :class="['filter-btn', { active: activeTab === tab }]"
          @click="activeTab = tab"
        >
          {{ tab }}
        </button>
      </div>

      <!-- Projects grid -->
      <div class="projects-grid">
        <div
          class="project-card"
          v-for="p in filteredProjects"
          :key="p.title"
        >
          <div class="card-top">
            <div class="card-badge" :style="{ background: p.badgeBg, color: p.badgeColor }">
              {{ p.category }}
            </div>
            <div class="card-period">{{ p.period }}</div>
          </div>

          <div class="card-icon">{{ p.icon }}</div>
          <h3 class="card-title">{{ p.title }}</h3>
          <p class="card-desc">{{ p.description }}</p>

          <ul class="card-highlights">
            <li v-for="h in p.highlights" :key="h">{{ h }}</li>
          </ul>

          <div class="card-stack">
            <span v-for="s in p.stack" :key="s" class="stack-chip">{{ s }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const tabs = ['All', 'Digital Banking', 'Capital Market', 'Credit Guarantee']
const activeTab = ref('All')

const projects = [
  {
    icon: '🏦',
    title: 'PT Allo Bank — IBB Admin & Nasabah',
    category: 'Digital Banking',
    period: 'Mei 2022 – Sekarang',
    badgeBg: 'rgba(45,156,219,0.12)',
    badgeColor: 'var(--color-accent)',
    description: 'Pengembangan & maintenance aplikasi IBB Admin, IBB Nasabah, dan IBB Sysadmin berbasis Vue.js untuk digital banking Allo Bank.',
    highlights: [
      'Dynamic form & reusable component untuk fitur transaksi',
      'Integrasi REST API & monitoring data real-time',
      'Debugging via Postman & Chrome DevTools',
    ],
    stack: ['Vue.js', 'REST API', 'Postman', 'Chrome DevTools'],
  },
  {
    icon: '📈',
    title: 'KSEI — CORES Web & E-BAE',
    category: 'Capital Market',
    period: 'Mei 2023 – Sekarang',
    badgeBg: 'rgba(159,122,234,0.12)',
    badgeColor: '#9F7AEA',
    description: 'Pengembangan aplikasi sistem pasar modal CORES Web dan E-BAE menggunakan Quasar Framework untuk KSEI (Kustodian Sentral Efek Indonesia).',
    highlights: [
      'Responsive UI & dynamic table untuk data investor',
      'Reusable component skala besar',
      'Maintenance & enhancement fitur operasional',
    ],
    stack: ['Quasar Framework', 'Vue.js', 'REST API'],
  },
  {
    icon: '🛡️',
    title: 'Jamkrindo — Jaguars Web',
    category: 'Credit Guarantee',
    period: 'Juli – Desember 2024',
    badgeBg: 'rgba(246,173,85,0.12)',
    badgeColor: 'var(--color-amber)',
    description: 'Perbaikan temuan SIT pada aplikasi Jaguars Web sistem penjaminan kredit Jamkrindo menggunakan Quasar Framework.',
    highlights: [
      'Bug fixing temuan SIT lintas modul',
      'Kolaborasi QA & Backend untuk stabilitas app',
      'Troubleshooting & validasi integrasi',
    ],
    stack: ['Quasar Framework', 'Debugging', 'SIT'],
  },
  {
    icon: '💳',
    title: 'BOII — IB Nasabah & Web Admin',
    category: 'Digital Banking',
    period: 'Desember 2024 – Sekarang',
    badgeBg: 'rgba(45,156,219,0.12)',
    badgeColor: 'var(--color-accent)',
    description: 'Enhancement & pengembangan fitur baru IB Nasabah (Vue.js) dan Web Admin IBMB, IBB Admin, IBB Sysadmin (Quasar) untuk digital banking BOII.',
    highlights: [
      'Dynamic form & integrasi REST API baru',
      'Optimasi antarmuka & performa UI',
      'Enhancement fitur digital banking',
    ],
    stack: ['Vue.js', 'Quasar Framework', 'REST API'],
  },
  {
    icon: '🔧',
    title: 'Bank INA — IBB Admin Maintenance',
    category: 'Digital Banking',
    period: 'Januari – Desember 2025',
    badgeBg: 'rgba(45,156,219,0.12)',
    badgeColor: 'var(--color-accent)',
    description: 'Maintenance & perbaikan bug pada aplikasi IBB Admin berbasis Vue.js untuk layanan digital banking Bank INA Perdana.',
    highlights: [
      'Bug fixing & debugging sistematis',
      'Stabilitas aplikasi production',
      'Kolaborasi Backend & QA',
    ],
    stack: ['Vue.js', 'Maintenance', 'Debugging'],
  },
  {
    icon: '🌐',
    title: 'Bank Sahabat Sampoerna — Web Admin',
    category: 'Digital Banking',
    period: 'Januari – Juni 2025',
    badgeBg: 'rgba(45,156,219,0.12)',
    badgeColor: 'var(--color-accent)',
    description: 'Pengembangan menu baru & maintenance aplikasi Web Admin menggunakan Quasar Framework untuk Bank Sahabat Sampoerna.',
    highlights: [
      'Pengembangan menu baru end-to-end',
      'Integrasi REST API dengan backend system',
      'Debugging & maintenance aplikasi',
    ],
    stack: ['Quasar Framework', 'REST API'],
  },
  {
    icon: '🚀',
    title: 'Bank SBI Indonesia — IB Nasabah & IBMB',
    category: 'Digital Banking',
    period: 'Januari 2026 – Sekarang',
    badgeBg: 'rgba(72,187,120,0.12)',
    badgeColor: 'var(--color-green)',
    description: 'Pengembangan IB Nasabah (Vue.js) & Web Admin IBMB (Quasar) beserta maintenance, enhancement fitur, dan integrasi API Bank SBI Indonesia.',
    highlights: [
      'Enhancement fitur & integrasi API banking',
      'Mendukung testing & deployment',
      'Maintenance sistem digital banking',
    ],
    stack: ['Vue.js', 'Quasar Framework', 'API Integration'],
  },
]

const filteredProjects = computed(() => {
  if (activeTab.value === 'All') return projects
  return projects.filter(p => p.category === activeTab.value)
})
</script>

<style scoped>
.section-header {
  margin-bottom: 40px;
}

/* Filter */
.filter-tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.filter-btn {
  font-family: var(--font-mono);
  font-size: 0.78rem;
  padding: 7px 16px;
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--color-border);
  border-radius: 100px;
  color: var(--color-text-secondary);
  cursor: pointer;
  transition: var(--transition);
}
.filter-btn:hover {
  border-color: var(--color-border-hover);
  color: var(--color-text-primary);
}
.filter-btn.active {
  background: var(--color-accent);
  border-color: var(--color-accent);
  color: var(--color-bg);
  font-weight: 600;
}

/* Grid */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.project-card {
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 24px;
  transition: var(--transition);
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.project-card:hover {
  border-color: var(--color-border-hover);
  transform: translateY(-4px);
  box-shadow: var(--shadow-card), 0 0 32px var(--color-accent-glow);
}

.card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-badge {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  padding: 3px 10px;
  border-radius: 100px;
  font-weight: 500;
}

.card-period {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: var(--color-text-muted);
}

.card-icon {
  font-size: 2rem;
  line-height: 1;
}

.card-title {
  font-family: var(--font-display);
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text-primary);
  line-height: 1.4;
}

.card-desc {
  font-size: 0.82rem;
  color: var(--color-text-secondary);
  line-height: 1.6;
}

.card-highlights {
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
}
.card-highlights li {
  font-size: 0.78rem;
  color: var(--color-text-secondary);
  padding-left: 12px;
  position: relative;
  line-height: 1.5;
}
.card-highlights li::before {
  content: '·';
  position: absolute;
  left: 0;
  color: var(--color-accent);
  font-size: 1rem;
  line-height: 1.2;
}

.card-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  padding-top: 12px;
  border-top: 1px solid var(--color-border);
  margin-top: auto;
}

.stack-chip {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  padding: 2px 8px;
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--color-border);
  border-radius: 4px;
  color: var(--color-text-muted);
}

@media (max-width: 1000px) {
  .projects-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 640px) {
  .projects-grid { grid-template-columns: 1fr; }
}
</style>
