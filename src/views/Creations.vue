<template>
    <section id="creations">
      <h3>Mes créations</h3>
      <div class="grid">
        <ProjectCard
          v-for="(project, index) in projects"
          :key="index"
          :project="project"
          @open="openModal"
        />
      </div>
      <ProjectModal v-if="selectedProject" :project="selectedProject" @close="closeModal" />
    </section>
  </template>
  
  <script setup>
  import logoportfolio from '@/assets/logoportfolio.png'
  import cv from '@/assets/CV.jpg'
  import caverne from '@/assets/caverne-du-gaming.png'
  import ProjectCard from '@/components/ProjectCard.vue'
  import ProjectModal from '@/components/ProjectModal.vue'
  import { ref } from 'vue'
  
  const projects = [
  {
    title: 'La Caverne du Gaming',
    image: caverne,
    date: 'Décembre 2026',
    tech: ['Next.js', 'TypeScript', 'Tailwind CSS', 'Supabase'],
    description: "Site communautaire français de l'e-sport : calendrier des tournois, forum, articles et annuaire des diffuseurs. J'ai imaginé et conçu le projet, et je l'ai développé avec l'aide d'une IA.",
    site: 'https://www.lacavernedugaming.fr'
  },
  {
    title: 'Projet Portfolio',
    image: logoportfolio,
    date: 'Avril 2025',
    tech: ['HTML', 'CSS', 'Vue.js'],
    site: 'https://papaoursbzh.github.io/portfolio/#/presentation',
    repo: 'https://github.com/PapaOursBzH/portfolio'
  },
  {
    title: 'Mon CV',
    image: cv,
    date: 'Février 2025',
    tech: ['HTML', 'CSS'],
    site: 'https://papaoursbzh.github.io/',
    repo: 'https://github.com/PapaOursBzH/papaoursbzh.github.io'
  }
]
  
  const selectedProject = ref(null)
  const openModal = (project) => selectedProject.value = project
  const closeModal = () => selectedProject.value = null
  </script>
  
  <style scoped>
  .grid {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    justify-content: center;
  }
  #creations h3 {
  text-align: center;

}
  </style>
  