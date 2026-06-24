<template>
  <section id="skills" class="section skills-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">Technical Skills</p>
        <h2 class="section-title">Tools & Technologies</h2>
        <p class="section-subtitle">Stack yang saya gunakan sehari-hari dalam pengembangan aplikasi enterprise dan digital banking.</p>
      </div>

      <div class="skills-grid">
        <div class="skill-category" v-for="cat in categories" :key="cat.title">
          <div class="cat-header">
            <span class="cat-icon">{{ cat.icon }}</span>
            <h3 class="cat-title">{{ cat.title }}</h3>
          </div>
          <div class="skill-tags">
            <span
              class="skill-tag"
              v-for="skill in cat.skills"
              :key="skill.name"
              :class="{ primary: skill.primary }"
            >
              {{ skill.name }}
              <span v-if="skill.primary" class="tag-dot"></span>
            </span>
          </div>
        </div>
      </div>

      <!-- Proficiency bars for core skills -->
      <div class="proficiency">
        <h3 class="prof-title">Core Proficiency</h3>
        <div class="prof-grid">
          <div class="prof-item" v-for="p in proficiency" :key="p.name">
            <div class="prof-header">
              <span class="prof-name">{{ p.name }}</span>
              <span class="prof-pct">{{ p.pct }}%</span>
            </div>
            <div class="prof-bar-bg">
              <div
                class="prof-bar-fill"
                :style="{ width: p.pct + '%', background: p.color }"
              ></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const categories = [
  {
    icon: '🖥️',
    title: 'Frontend',
    skills: [
      { name: 'Vue.js 3', primary: true },
      { name: 'Quasar Framework', primary: true },
      { name: 'HTML5', primary: false },
      { name: 'CSS3', primary: false },
      { name: 'JavaScript (ES6+)', primary: false },
      { name: 'Bootstrap', primary: false },
      { name: 'Responsive Design', primary: false },
    ]
  },
  {
    icon: '🔧',
    title: 'Tools & DevOps',
    skills: [
      { name: 'Git', primary: true },
      { name: 'GitLab', primary: false },
      { name: 'Docker', primary: false },
      { name: 'CI/CD Pipeline', primary: false },
      { name: 'VS Code', primary: false },
      { name: 'MobaXterm', primary: false },
    ]
  },
  {
    icon: '🔌',
    title: 'API & Testing',
    skills: [
      { name: 'REST API', primary: true },
      { name: 'Axios', primary: false },
      { name: 'Postman', primary: false },
      { name: 'Chrome DevTools', primary: false },
      { name: 'SIT Testing', primary: false },
    ]
  },
  {
    icon: '🤝',
    title: 'Soft Skills',
    skills: [
      { name: 'Problem Solving', primary: false },
      { name: 'Analytical Thinking', primary: false },
      { name: 'Team Collaboration', primary: false },
      { name: 'Adaptability', primary: false },
    ]
  },
]

const proficiency = [
  { name: 'Vue.js',           pct: 90, color: 'var(--color-accent)' },
  { name: 'Quasar Framework', pct: 88, color: 'var(--color-accent)' },
  { name: 'REST API / Axios', pct: 85, color: '#9F7AEA' },
  { name: 'Git & GitLab',     pct: 80, color: '#9F7AEA' },
  { name: 'Docker & CI/CD',   pct: 70, color: 'var(--color-amber)' },
]
</script>

<style scoped>
.section-header {
  margin-bottom: 56px;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  margin-bottom: 56px;
}

.skill-category {
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 24px;
  transition: var(--transition);
}

.skill-category:hover {
  border-color: var(--color-border-hover);
  box-shadow: 0 4px 24px var(--color-accent-glow);
}

.cat-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.cat-icon { font-size: 1.2rem; }

.cat-title {
  font-family: var(--font-display);
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text-primary);
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-tag {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  padding: 5px 12px;
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--color-border);
  border-radius: 100px;
  color: var(--color-text-secondary);
  display: flex;
  align-items: center;
  gap: 6px;
  transition: var(--transition);
}

.skill-tag.primary {
  background: rgba(45, 156, 219, 0.1);
  border-color: rgba(45, 156, 219, 0.3);
  color: var(--color-accent);
}

.tag-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--color-accent);
  flex-shrink: 0;
}

/* Proficiency */
.proficiency {
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 32px;
}

.prof-title {
  font-family: var(--font-display);
  font-size: 1rem;
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: 28px;
}

.prof-grid {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.prof-item {}

.prof-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.prof-name {
  font-size: 0.88rem;
  color: var(--color-text-secondary);
}

.prof-pct {
  font-family: var(--font-mono);
  font-size: 0.78rem;
  color: var(--color-accent);
}

.prof-bar-bg {
  height: 6px;
  background: rgba(255,255,255,0.06);
  border-radius: 3px;
  overflow: hidden;
}

.prof-bar-fill {
  height: 100%;
  border-radius: 3px;
  transition: width 1.2s cubic-bezier(0.4, 0, 0.2, 1);
}

@media (max-width: 768px) {
  .skills-grid { grid-template-columns: 1fr; }
}
</style>
