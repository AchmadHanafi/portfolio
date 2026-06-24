<template>
  <section id="contact" class="section contact-section">
    <div class="container">
      <div class="contact-layout">
        <!-- Left -->
        <div class="contact-info">
          <p class="section-label">Contact</p>
          <h2 class="section-title">Let's Build<br/><span class="accent">Something Together</span></h2>
          <p class="contact-desc">
            Saya terbuka untuk peluang baru — baik full-time, kontrak, maupun freelance project.
            Jangan ragu untuk reach out!
          </p>

          <div class="contact-links">
            <a
              v-for="link in contactLinks"
              :key="link.label"
              :href="link.href"
              class="contact-link"
              target="_blank"
              rel="noopener noreferrer"
            >
              <span class="link-icon">{{ link.icon }}</span>
              <div>
                <p class="link-label">{{ link.label }}</p>
                <p class="link-value">{{ link.value }}</p>
              </div>
              <span class="link-arrow">→</span>
            </a>
          </div>
        </div>

        <!-- Right: Form (static display, mailto action) -->
        <div class="contact-form-wrapper">
          <div class="form-card">
            <h3 class="form-title">Send a Message</h3>

            <div class="form-group">
              <label class="form-label">Name</label>
              <input
                v-model="form.name"
                type="text"
                class="form-input"
                placeholder="Your name"
              />
            </div>

            <div class="form-group">
              <label class="form-label">Email</label>
              <input
                v-model="form.email"
                type="email"
                class="form-input"
                placeholder="your@email.com"
              />
            </div>

            <div class="form-group">
              <label class="form-label">Message</label>
              <textarea
                v-model="form.message"
                class="form-textarea"
                rows="5"
                placeholder="Tell me about your project..."
              ></textarea>
            </div>

            <button class="btn-submit" @click="sendEmail">
              Send Message →
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({ name: '', email: '', message: '' })

function sendEmail() {
  const { name, email, message } = form.value
  const subject = encodeURIComponent(`Portfolio Contact - ${name}`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\n\nMessage:\n${message}`)
  window.open(`mailto:hanafiachmad2001@gmail.com?subject=${subject}&body=${body}`)
}

const contactLinks = [
  {
    icon: '✉️',
    label: 'Email',
    value: 'hanafiachmad2001@gmail.com',
    href: 'mailto:hanafiachmad2001@gmail.com',
  },
  {
    icon: '📞',
    label: 'Phone / WhatsApp',
    value: '+62 857-7004-8312',
    href: 'https://wa.me/6285770048312',
  },
  {
    icon: '📍',
    label: 'Location',
    value: 'Indonesia',
    href: '#',
  },
]
</script>

<style scoped>
.contact-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 64px;
  align-items: start;
}

.accent { color: var(--color-accent); }

.contact-desc {
  color: var(--color-text-secondary);
  line-height: 1.8;
  margin: 20px 0 32px;
  font-size: 0.95rem;
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px 20px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  transition: var(--transition);
}
.contact-link:hover {
  border-color: var(--color-border-hover);
  transform: translateX(4px);
}

.link-icon { font-size: 1.2rem; flex-shrink: 0; }

.link-label {
  font-size: 0.72rem;
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 2px;
}

.link-value {
  font-size: 0.85rem;
  color: var(--color-text-secondary);
}

.link-arrow {
  margin-left: auto;
  color: var(--color-accent);
  font-size: 0.9rem;
}

/* Form */
.form-card {
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 32px;
}

.form-title {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: 24px;
}

.form-group {
  margin-bottom: 20px;
}

.form-label {
  display: block;
  font-size: 0.78rem;
  color: var(--color-text-secondary);
  margin-bottom: 8px;
  letter-spacing: 0.03em;
}

.form-input,
.form-textarea {
  width: 100%;
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  padding: 12px 16px;
  color: var(--color-text-primary);
  font-family: var(--font-body);
  font-size: 0.9rem;
  transition: var(--transition);
  outline: none;
}

.form-input:focus,
.form-textarea:focus {
  border-color: var(--color-accent);
  background: rgba(45,156,219,0.04);
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: var(--color-text-muted);
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.btn-submit {
  width: 100%;
  padding: 13px;
  background: var(--color-accent);
  color: var(--color-bg);
  border: none;
  border-radius: var(--radius-sm);
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  transition: var(--transition);
}
.btn-submit:hover {
  background: #3AACF0;
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(45,156,219,0.35);
}

@media (max-width: 900px) {
  .contact-layout {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}
</style>
