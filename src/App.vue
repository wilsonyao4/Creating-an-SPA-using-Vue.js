<script setup>
import { ref, computed } from 'vue';

// Personal Info
const name = 'Wilson Yaochingco';
const title = 'IT Student';
const summary = `Aspiring IT professional and student with hands-on experience in web development.`;

// Contact Info
const contact = {
  phone: '0939-645-5377',
  email: 'wilsonyao72@gmail.com',
  location: 'Angeles City, Pampanga',
};

// Skills
const skills = ref([
  'Programming',
  'Problem Solving',
  'Project Management',
  'Network Administration',
  'Database Management',
  'Analytical Skills',
]);

const search = ref('');
const filteredSkills = computed(() =>
  skills.value.filter((s) =>
    s.toLowerCase().includes(search.value.toLowerCase())
  )
);

// Experience
const showExperience = ref(true);
const experience = [
  {
    role: 'Open Source',
    company: 'Tech',
    years: '2022 — Present',
    bullets: ['Participated in hackathons or coding competitions'],
  },
  {
    role: 'Internships',
    company: 'Technology',
    years: '2015 — 2022',
    bullets: ['Assisted in software testing, debugging, or IT support'],
  },
];
</script>

<template>
  <main
    style="
      max-width: 800px;
      margin: 2rem auto;
      font-family: 'SF Pro', system-ui;
      color: #000000;
      padding: 1rem;
      background: white;
    "
  >
    <!-- Header -->
    <header
      style="
        text-align: center;
        margin-bottom: 2rem;
        background: #ff7f50;
        border-radius: 16px;
        padding: 2rem;
        color: white;
        box-shadow: 0 8px 32px rgba(0, 0, 0, 0.08);
      "
    >
      <h1 style="font-size: 2.25rem; margin: 0; font-weight: 700">
        {{ name }}
      </h1>
      <h2 style="margin: 0.25rem 0; font-weight: 500">{{ title }}</h2>
      <p style="margin-top: 1rem; line-height: 1.5">{{ summary }}</p>
    </header>

    <!-- Skills Section -->
    <section
      style="
        margin-bottom: 2rem;
        background: white;
        border-radius: 16px;
        padding: 1rem 1.5rem;
        box-shadow: 0 4px 24px rgba(0, 0, 0, 0.05);
      "
    >
      <h3 style="margin-bottom: 0.5rem; font-weight: 600; color: #ff7f50">
        Skills
      </h3>
      <input
        v-model="search"
        placeholder="Search skills…"
        style="
          padding: 0.5rem;
          width: 100%;
          border-radius: 12px;
          border: 1px solid #ff7f50;
          outline: none;
          margin-bottom: 1rem;
        "
      />
      <div style="display: flex; flex-wrap: wrap; gap: 0.5rem">
        <span
          v-for="(s, i) in filteredSkills"
          :key="i"
          style="
            padding: 0.4rem 0.75rem;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 500;
            background: #ff7f50;
            color: white;
          "
          >{{ s }}</span
        >
      </div>
    </section>

    <!-- Contact Info Section -->
    <section
      style="
        margin-bottom: 2rem;
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
        background: white;
        border-radius: 16px;
        padding: 1rem 1.5rem;
        box-shadow: 0 4px 24px rgba(0, 0, 0, 0.05);
      "
    >
      <div>
        <strong style="color: #ff7f50">Phone:</strong> {{ contact.phone }}
      </div>
      <div>
        <strong style="color: #ff7f50">Email:</strong> {{ contact.email }}
      </div>
      <div>
        <strong style="color: #ff7f50">Location:</strong> {{ contact.location }}
      </div>
    </section>

    <!-- Experience Section -->
    <section
      style="
        background: white;
        border-radius: 16px;
        padding: 1rem 1.5rem;
        box-shadow: 0 4px 24px rgba(0, 0, 0, 0.05);
      "
    >
      <h3 style="margin-bottom: 1rem; font-weight: 600; color: #ff7f50">
        Experience
      </h3>
      <button
        @click="showExperience = !showExperience"
        style="
          padding: 0.5rem 1rem;
          border: none;
          border-radius: 12px;
          background: #ff7f50;
          color: white;
          font-weight: 500;
          cursor: pointer;
          margin-bottom: 1rem;
        "
      >
        {{ showExperience ? 'Hide Experience' : 'Show Experience' }}
      </button>
      <div v-if="showExperience" style="display: grid; gap: 1rem">
        <article
          v-for="(job, i) in experience"
          :key="i"
          style="
            padding: 1rem;
            border-radius: 12px;
            background: #fff5f0;
            box-shadow: 0 2px 16px rgba(0, 0, 0, 0.05);
          "
        >
          <h4 style="margin: 0 0 0.25rem; font-weight: 600; color: #000000">
            {{ job.role }}
          </h4>
          <p style="margin: 0 0 0.5rem; font-size: 0.9rem; color: #636366">
            {{ job.company }} • {{ job.years }}
          </p>
          <ul style="margin: 0; padding-left: 1rem; color: #000000">
            <li v-for="(b, j) in job.bullets" :key="j">{{ b }}</li>
          </ul>
        </article>
      </div>
    </section>
  </main>
</template>
