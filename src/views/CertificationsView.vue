<script setup>
import HeadingFlow from '../components/HeadingFlow.vue'

const certifications = [
  {
    name: 'Git and GitHub',
    issuer: 'Coursera',
    description: 'Certificate in Git and GitHub.',
    file: '/certificates/coursera-git-and-github.pdf',
  },
  {
    name: 'TypeScript 5',
    issuer: 'Coursera',
    description: 'Certificate in TypeScript 5.',
    file: '/certificates/coursera-typescript-5.pdf',
  },
  {
    name: 'React',
    issuer: 'Coursera',
    description: 'Certificate in React.',
    file: '/certificates/coursera-react.pdf',
  },
  {
    name: 'Introduction to Cybersecurity',
    issuer: 'Life Choices Academy · Cisco Networking Academy',
    description: 'Completed through the Cisco Networking Academy program.',
    file: '/certificates/introduction-to-cybersecurity.pdf',
  },
  {
    name: 'Introduction to Data Science',
    issuer: 'Life Choices Academy · Cisco Networking Academy',
    description: 'Completed through the Cisco Networking Academy program.',
    file: '/certificates/introduction-to-data-science.pdf',
  },
]
</script>

<template>
  <section id="certifications" class="inner-page page-wrap certifications-page">
    <p class="eyebrow">Certifications</p>
    <div v-reveal class="inner-heading">
      <HeadingFlow><h1>What I've learned</h1></HeadingFlow>
      <p class="lead">Courses and certifications I've completed, with each certificate available to view.</p>
    </div>

    <div class="certifications-grid">
      <article
        v-for="(certification, index) in certifications"
        :key="certification.name"
        v-reveal="index"
        class="certification-card"
      >
        <p class="certification-number">0{{ index + 1 }} <span> / 0{{ certifications.length }}</span></p>
        <div>
          <p class="certification-issuer">{{ certification.issuer }}</p>
          <h2>{{ certification.name }}</h2>
          <p class="certification-description">{{ certification.description }}</p>
        </div>
        <a
          class="certificate-link"
          :href="certification.file"
          target="_blank"
          rel="noopener noreferrer"
        >
          View certificate <span aria-hidden="true">&nearr;</span>
        </a>
      </article>
    </div>
  </section>
</template>

<style scoped>
.certifications-page { padding-top: 64px; }
.certifications-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}
.certification-card {
  min-height: 255px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 23px 25px;
  border: 1px solid var(--line);
  background: var(--surface);
  transition: border-color .35s ease, transform .35s cubic-bezier(.22,1,.36,1);
}
.certification-number {
  margin: 0;
  color: var(--gold-bright);
  font: 11px var(--mono);
}
.certification-number span { color: var(--text-dim); }
.certification-issuer {
  margin: 26px 0 8px;
  color: var(--text-secondary);
  font: 10px var(--mono);
  line-height: 1.7;
}
.certification-card h2 {
  margin: 0;
  font: 500 clamp(20px, 2.4vw, 27px)/1.3 var(--display);
}
.certification-description {
  margin: 10px 0 0;
  color: var(--text-body);
  font-size: 12px;
}
.certificate-link {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 25px;
  padding-top: 13px;
  border-top: 1px solid var(--line);
  font-size: 12px;
}
.certificate-link span {
  color: var(--gold);
  transition: transform .25s ease;
}
@media (hover: hover) and (pointer: fine) {
  .certification-card:hover {
    transform: translateY(-4px);
    border-color: rgba(213,181,121,.55);
  }
  .certificate-link:hover { color: var(--gold-bright); }
  .certificate-link:hover span { transform: translate(2px, -2px); }
}
@media (max-width: 760px) {
  .certifications-page { padding-top: 46px; }
  .certifications-grid { grid-template-columns: 1fr; }
  .certification-card { min-height: 225px; }
}
@media (prefers-reduced-motion: reduce) {
  .certification-card, .certificate-link span { transition: none; }
  .certification-card:hover { transform: none; }
}
</style>
