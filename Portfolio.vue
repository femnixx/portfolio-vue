<template>
  <div class="min-h-screen bg-gray-50 font-sans text-gray-900">
    <nav class="bg-white shadow-sm sticky top-0 z-50">
      <div class="max-w-5xl mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-xl font-bold tracking-tight text-blue-600">{{ resume.name }}</h1>
        <div class="space-x-6 text-sm font-medium">
          <a href="#experience" class="hover:text-blue-600 transition">Experience</a>
          <a href="#skills" class="hover:text-blue-600 transition">Skills</a>
          <a href="#contact" class="hover:text-blue-600 transition">Contact</a>
        </div>
      </div>
    </nav>

    <header class="max-w-5xl mx-auto px-6 py-16 text-center">
      <h2 class="text-4xl md:text-5xl font-extrabold mb-4">{{ resume.name }}</h2>
      <p class="text-lg text-gray-600 max-w-2xl mx-auto leading-relaxed">
        {{ resume.summary }}
      </p>
      <div class="mt-8 flex justify-center gap-4 text-sm text-gray-500">
        <span>📍 {{ resume.location }}</span>
        <span>✉️ {{ resume.email }}</span>
      </div>
    </header>

    <section id="experience" class="max-w-5xl mx-auto px-6 py-12">
      <h3 class="text-2xl font-bold mb-8 border-b pb-2">Experience</h3>
      <div class="space-y-12">
        <div v-for="(job, index) in resume.experience" :key="index" class="relative pl-8 border-l-2 border-blue-100">
          <div class="absolute -left-[9px] top-0 w-4 h-4 bg-blue-500 rounded-full"></div>
          <div class="flex justify-between items-start flex-wrap gap-2">
            <div>
              <h4 class="text-xl font-bold">{{ job.role }}</h4>
              <p class="text-blue-600 font-medium">{{ job.company }}</p>
            </div>
            <span class="text-sm bg-gray-100 px-3 py-1 rounded-full text-gray-600">{{ job.period }}</span>
          </div>
          <ul class="mt-4 space-y-2 list-disc list-inside text-gray-700">
            <li v-for="(bullet, bIndex) in job.highlights" :key="bIndex">{{ bullet }}</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="skills" class="bg-white py-16">
      <div class="max-w-5xl mx-auto px-6">
        <h3 class="text-2xl font-bold mb-8 border-b pb-2">Technical Skills</h3>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <div v-for="skill in resume.skills" :key="skill" 
               class="bg-gray-50 p-4 rounded-lg text-center font-medium hover:bg-blue-50 hover:text-blue-700 transition">
            {{ skill }}
          </div>
        </div>
      </div>
    </section>

    <section id="contact" class="max-w-3xl mx-auto px-6 py-20 text-center">
      <div class="bg-blue-600 text-white p-8 rounded-2xl shadow-xl">
        <h3 class="text-2xl font-bold mb-4">Inquiry Status</h3>
        <p class="italic mb-6 text-blue-50">
          "Selamat pagi/siang Bapak/Ibu di Sekawan Media. Saya {{ resume.name }} ingin menanyakan kabar terbaru mengenai proses seleksi posisi Fullstack Developer yang saya ikuti..."
        </p>
        <a :href="`mailto:${resume.email}`" class="inline-block bg-white text-blue-600 px-8 py-3 rounded-full font-bold hover:bg-gray-100 transition">
          Let's Connect
        </a>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const resume = ref({
  name: "Surya Pradipta", // [cite: 1]
  location: "Malang, Indonesia", // [cite: 3]
  email: "Suryapradipta06@gmail.com", // [cite: 3]
  summary: "Full-stack developer with experience shipping mobile and web apps end-to-end, skilled in frontend, backend, API design, and UI/UX collaboration.", // [cite: 2]
  experience: [
    {
      company: "RAION Community, Indonesia", // [cite: 5]
      role: "Application Programmer", // [cite: 5]
      period: "July 2025", // [cite: 5]
      highlights: [
        "Developed Jaganalar, an educational application, in 1 week, implementing both frontend & backend independently.", // 
        "Integrated AI-based features for user feedback, question generation, and content evaluation.", // [cite: 7]
        "Designed a level progression system to help users differentiate fake vs. real news." // [cite: 8]
      ]
    },
    {
      company: "RAION Community, Indonesia", // [cite: 10]
      role: "Application Programmer", // [cite: 10]
      period: "Feb 2024 - March 2024", // [cite: 10]
      highlights: [
        "Built full-stack mobile applications (Sigma, Siaga Malang) in a 2-person team.", // [cite: 12]
        "Developed real-time reporting, AI analytics, and emergency call integration.", // [cite: 13]
        "Collaborated with designers to ensure app stability and smooth delivery." // [cite: 15]
      ]
    },
    {
      company: "Freelance", // [cite: 16]
      role: "Frontend & Backend Developer", // [cite: 16]
      period: "April 2024", // [cite: 17]
      highlights: [
        "Built MoneyMate, a custom budgeting web-application.", // [cite: 18]
        "Designed and developed the backend API with complete technical documentation.", // [cite: 20]
        "Contributed to high-fidelity Figma designs to refine UI/UX flow." // [cite: 19]
      ]
    }
  ],
  skills: [
    "Laravel", "React", "Next.js", "Node.js", 
    "Kotlin", "Flutter", "SQL", "MongoDB", 
    "Python", "Java", "Firebase", "AWS"
  ] // [cite: 23, 24, 25, 26, 27, 30, 31, 32, 34, 36]
})
</script>