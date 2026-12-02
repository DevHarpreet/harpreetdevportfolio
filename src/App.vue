
<script setup lang="ts">
import { ref } from 'vue'

const menuOpen = ref(false)

const navigation = [
  { label: 'About', href: '#about' },
  { label: 'Experience', href: '#experience' },
  { label: 'Skills', href: '#skills' },
  { label: 'Projects', href: '#projects' },
  { label: 'Contact', href: '#contact' },
]

const skills = [
  'PHP',
  'Laravel',
  'Vue.js',
  'React.js',
  'JavaScript',
  'TypeScript',
  'MySQL',
  'PostgreSQL',
  'WordPress',
  'Shopify',
  'Docker',
  'HTML & CSS',
  'REST APIs',
  'Git',
  'Redux',
  'CodeIgniter',
]

const experiences = [
  {
    role: 'Software Developer',
    company: 'Global Software Solutions Corp.',
    period: 'May 2023 – Present',
    location: 'Calgary, Alberta',
    description:
      'Developing a scalable business platform using PHP 8, Laravel and Vue.js. Focused on reliable software, maintainable code and improving application performance.',
    highlights: [
      'Built backend and frontend features using Laravel and Vue.js.',
      'Used Docker to support consistent development and deployment.',
      'Applied OOP, Domain-Driven Design and Test-Driven Development principles.',
      'Worked on testing, debugging and improving application reliability.',
    ],
  },
  {
    role: 'Web Developer',
    company: 'Knowbility Tech Corp.',
    period: 'July 2022 – May 2023',
    location: 'Remote',
    description:
      'Developed custom Laravel themes and web solutions, working with clients to deliver responsive websites and functionality.',
    highlights: [
      'Built responsive Laravel themes using PHP, HTML, CSS and JavaScript.',
      'Customized REST APIs for project requirements.',
      'Maintained automated tasks using cron jobs.',
      'Improved database performance with SQL indexes and query optimization.',
    ],
  },
  {
    role: 'Senior Web Developer',
    company: 'Kinex Media Inc.',
    period: 'August 2021 – June 2022',
    location: 'On-site',
    description:
      'Developed web application interfaces and features using React, JavaScript and Redux.',
    highlights: [
      'Built application features for carts, customer accounts and orders.',
      'Used React and Redux to manage application state.',
      'Reviewed code and helped troubleshoot application issues.',
      'Worked on application performance and reliability.',
    ],
  },
  {
    role: 'Web Developer',
    company: 'Kinex Media Inc.',
    period: 'September 2020 – August 2021',
    location: 'On-site',
    description:
      'Created custom WordPress themes and plugins and worked with teams to deliver client websites.',
    highlights: [
      'Developed WordPress themes and plugins from scratch.',
      'Worked with designers and project managers on requirements.',
      'Reviewed code and fixed website issues.',
    ],
  },
  {
    role: 'Senior Web Developer',
    company: 'Webriderz',
    period: 'December 2019 – September 2020',
    location: '',
    description:
      'Delivered WordPress and Shopify websites for clients with different business needs.',
    highlights: [
      'Developed reusable WordPress and Shopify themes and plugins.',
      'Built custom website features for client projects.',
      'Improved website loading speed and performance.',
    ],
  },
  {
    role: 'Web Developer',
    company: 'S.V Technologies',
    period: 'March 2016 – December 2019',
    location: '',
    description:
      'Developed custom PHP applications, ERP solutions, APIs and business dashboards.',
    highlights: [
      'Built custom web applications using PHP and CodeIgniter.',
      'Developed ERP features, dashboards and reports.',
      'Integrated payment gateways and third-party APIs.',
      'Created authentication and authorization features.',
      'Improved database queries and application performance.',
    ],
  },
]

const projects = [
  {
    number: '01',
    title: 'Business Management Platform',
    category: 'Full-Stack Development',
    description:
      'Development of a scalable business platform with backend services, responsive interfaces and data management features.',
    technologies: 'PHP · Laravel · Vue.js · PostgreSQL',
  },
  {
    number: '02',
    title: 'Dashboards & Reporting',
    category: 'Data & Analytics',
    description:
      'Interactive dashboards and reporting features that help users explore business information and understand their data.',
    technologies: 'Vue.js · JavaScript · SQL',
  },
  {
    number: '03',
    title: 'Custom ERP Applications',
    category: 'Enterprise Software',
    description:
      'Custom business applications designed to support business processes, user access, reporting and third-party integrations.',
    technologies: 'PHP · CodeIgniter · MySQL',
  },
  {
    number: '04',
    title: 'E-commerce Applications',
    category: 'Web Development',
    description:
      'E-commerce functionality including shopping carts, customer accounts, orders and custom Shopify solutions.',
    technologies: 'React · Redux · Shopify · PHP',
  },
  {
    number: '05',
    title: 'WordPress Themes & Plugins',
    category: 'CMS Development',
    description:
      'Custom WordPress themes and plugins, reusable components and responsive websites built around client requirements.',
    technologies: 'PHP · WordPress · JavaScript · CSS',
  },
  {
    number: '06',
    title: 'REST API Integrations',
    category: 'Backend Development',
    description:
      'Custom APIs and integrations connecting web applications with external services and business systems.',
    technologies: 'PHP · Laravel · REST APIs · MySQL',
  },
]
</script>

<template>
  <main class="min-h-screen bg-slate-950 text-slate-100">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 border-b border-slate-800 bg-slate-950/95 backdrop-blur">
      <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-5">
        <a href="#" class="text-2xl font-bold tracking-tight">
          Harpreet<span class="text-blue-500">.</span>
        </a>

        <div class="hidden items-center gap-7 md:flex">
          <a
            v-for="item in navigation"
            :key="item.label"
            :href="item.href"
            class="text-sm text-slate-400 transition hover:text-blue-400"
          >
            {{ item.label }}
          </a>
        </div>

        <a
          href="#contact"
          class="hidden rounded-lg bg-blue-600 px-5 py-2.5 text-sm font-medium transition hover:bg-blue-500 md:block"
        >
          Let's Talk
        </a>

        <button
          class="text-sm text-slate-300 md:hidden"
          @click="menuOpen = !menuOpen"
        >
          {{ menuOpen ? 'Close' : 'Menu' }}
        </button>
      </nav>

      <div v-if="menuOpen" class="space-y-4 border-t border-slate-800 px-6 py-5 md:hidden">
        <a
          v-for="item in navigation"
          :key="item.label"
          :href="item.href"
          class="block text-sm text-slate-300"
          @click="menuOpen = false"
        >
          {{ item.label }}
        </a>
      </div>
    </header>

    <!-- Hero -->
    <section class="mx-auto flex min-h-[75vh] max-w-6xl items-center px-6 py-24">
      <div class="max-w-3xl">
        <p class="mb-6 text-sm font-semibold uppercase tracking-[0.25em] text-blue-400">
          Senior Software Developer
        </p>

        <h1 class="text-4xl font-bold leading-tight tracking-tight sm:text-6xl">
          Hello, I'm Harpreet Kaur.
          <span class="text-blue-400">
            I build software that solves real problems.
          </span>
        </h1>

        <p class="mt-8 max-w-2xl text-lg leading-8 text-slate-400">
          Full-stack developer with 7+ years of hands-on experience
          building web applications, business platforms and custom
          software solutions. Passionate about clean code, problem-solving
          and application performance.
        </p>

        <div class="mt-10 flex flex-wrap gap-4">
          <a
            href="#projects"
            class="rounded-lg bg-blue-600 px-6 py-3 font-medium transition hover:bg-blue-500"
          >
            Explore My Work →
          </a>

          <a
            href="https://ca.linkedin.com/in/dev-harpreet-kaur"
            target="_blank"
            rel="noopener noreferrer"
            class="rounded-lg border border-slate-700 px-6 py-3 font-medium transition hover:border-blue-500"
          >
            LinkedIn Profile ↗
          </a>
        </div>

        <div class="mt-16 border-t border-slate-800 pt-8">
          <p class="mb-4 text-xs font-semibold uppercase tracking-widest text-slate-500">
            Technologies I work with
          </p>

          <div class="flex flex-wrap gap-x-6 gap-y-3 text-sm text-slate-300">
            <span>PHP</span>
            <span>Laravel</span>
            <span>Vue.js</span>
            <span>React</span>
            <span>JavaScript</span>
            <span>MySQL</span>
            <span>PostgreSQL</span>
          </div>
        </div>
      </div>
      <div class="flex justify-center md:justify-end">
    <div class="rounded-2xl border border-slate-700 bg-slate-900 p-2">
      <img
        src="/profile-photo.jpeg"
        alt="Dummy professional profile portrait"
        class="h-[300px] w-[300px] rounded-xl object-cover sm:h-[400px] sm:w-[400px]"
      />
    </div>
    </div>
    </section>

    <!-- About -->
    <section id="about" class="border-t border-slate-800 px-6 py-24">
      <div class="mx-auto grid max-w-6xl gap-12 md:grid-cols-2">
        <div>
          <p class="text-sm font-semibold uppercase tracking-widest text-blue-400">
            About Me
          </p>

          <h2 class="mt-4 text-3xl font-bold sm:text-4xl">
            Problem-solving through thoughtful software development.
          </h2>
        </div>

        <div class="space-y-5 text-lg leading-8 text-slate-400">
          <p>
            I'm a software developer with over 7 years of hands-on
            experience creating websites, web applications and
            business software.
          </p>

          <p>
            My experience covers both frontend and backend development.
            I work with PHP, Laravel, Vue.js, React, JavaScript and
            relational databases such as MySQL and PostgreSQL.
          </p>

          <p>
            I enjoy troubleshooting issues, improving application
            performance and finding practical solutions to complex
            development challenges.
          </p>

          <p>
            I'm always learning and exploring better ways to build
            reliable, maintainable software.
          </p>
        </div>
      </div>
    </section>

    <!-- Experience -->
    <section id="experience" class="border-t border-slate-800 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <p class="text-sm font-semibold uppercase tracking-widest text-blue-400">
          Career Journey
        </p>

        <h2 class="mt-4 text-3xl font-bold sm:text-4xl">
          Professional Experience
        </h2>

        <p class="mt-5 max-w-2xl leading-7 text-slate-400">
          My experience across full-stack development, enterprise
          applications, e-commerce and custom web solutions.
        </p>

        <div class="mt-14 space-y-12">
          <article
            v-for="(item, index) in experiences"
            :key="item.company + item.period"
            class="grid gap-6 border-l-2 border-blue-500 pl-6 md:grid-cols-[220px_1fr]"
          >
            <div>
              <p class="text-sm font-medium text-blue-400">
                {{ item.period }}
              </p>
              <p v-if="item.location" class="mt-2 text-sm text-slate-500">
                {{ item.location }}
              </p>
            </div>

            <div>
              <h3 class="text-xl font-semibold">{{ item.role }}</h3>
              <p class="mt-1 text-slate-400">{{ item.company }}</p>

              <p class="mt-5 leading-7 text-slate-400">
                {{ item.description }}
              </p>

              <ul class="mt-5 space-y-3">
                <li
                  v-for="highlight in item.highlights"
                  :key="highlight"
                  class="flex gap-3 text-sm leading-6 text-slate-400"
                >
                  <span class="text-blue-400">›</span>
                  <span>{{ highlight }}</span>
                </li>
              </ul>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills" class="border-t border-slate-800 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <p class="text-sm font-semibold uppercase tracking-widest text-blue-400">
          Technical Expertise
        </p>

        <h2 class="mt-4 text-3xl font-bold sm:text-4xl">
          Skills & Technologies
        </h2>

        <p class="mt-5 max-w-2xl leading-7 text-slate-400">
          Technologies and tools I've worked with across different
          web development projects.
        </p>

        <div class="mt-10 flex flex-wrap gap-3">
          <span
            v-for="skill in skills"
            :key="skill"
            class="rounded-lg border border-slate-700 bg-slate-900 px-5 py-3 text-sm text-slate-300 transition hover:border-blue-500 hover:text-blue-400"
          >
            {{ skill }}
          </span>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="border-t border-slate-800 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <p class="text-sm font-semibold uppercase tracking-widest text-blue-400">
          Areas of Work
        </p>

        <h2 class="mt-4 text-3xl font-bold sm:text-4xl">
          Selected Development Work
        </h2>

        <p class="mt-5 max-w-2xl leading-7 text-slate-400">
          Examples of the types of solutions I've developed throughout
          my career. These are project categories, not published client
          case studies.
        </p>

        <div class="mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
          <article
            v-for="project in projects"
            :key="project.number"
            class="rounded-xl border border-slate-800 bg-slate-900/60 p-7 transition hover:-translate-y-1 hover:border-blue-500"
          >
            <p class="text-sm font-semibold text-blue-400">
              {{ project.number }} / {{ project.category }}
            </p>

            <h3 class="mt-6 text-xl font-semibold">
              {{ project.title }}
            </h3>

            <p class="mt-4 min-h-24 leading-7 text-slate-400">
              {{ project.description }}
            </p>

            <p class="mt-6 border-t border-slate-800 pt-5 text-sm text-slate-500">
              {{ project.technologies }}
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- Education -->
    <section class="border-t border-slate-800 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <p class="text-sm font-semibold uppercase tracking-widest text-blue-400">
          Education & Certification
        </p>

        <h2 class="mt-4 text-3xl font-bold sm:text-4xl">
          Learning & Development
        </h2>

        <div class="mt-10 grid gap-6 md:grid-cols-2">
          <article class="rounded-xl border border-slate-800 bg-slate-900/60 p-7">
            <p class="text-sm text-blue-400">2012 – 2015</p>
            <h3 class="mt-3 text-xl font-semibold">
              Master of Computer Applications (MCA)
            </h3>
            <p class="mt-2 text-slate-400">
              PCTE Group of Institutes, Ludhiana
            </p>
          </article>

          <article class="rounded-xl border border-slate-800 bg-slate-900/60 p-7">
            <p class="text-sm text-blue-400">March 2023</p>
            <h3 class="mt-3 text-xl font-semibold">
              React – The Complete Guide
            </h3>
            <p class="mt-2 text-slate-400">
              Udemy · Hooks, React Router and Redux
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="border-t border-slate-800 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <div class="rounded-2xl border border-slate-800 bg-slate-900/60 p-8 sm:p-12">
          <p class="text-sm font-semibold uppercase tracking-widest text-blue-400">
            Get In Touch
          </p>

          <h2 class="mt-4 max-w-2xl text-3xl font-bold sm:text-5xl">
            Let's build something meaningful together.
          </h2>

          <p class="mt-6 max-w-xl leading-7 text-slate-400">
            Interested in software development, technology or
            collaborating on interesting projects? I'd be happy
            to connect.
          </p>

          <div class="mt-8 flex flex-wrap gap-4">
            <a
              href="https://ca.linkedin.com/in/dev-harpreet-kaur"
              target="_blank"
              rel="noopener noreferrer"
              class="rounded-lg bg-blue-600 px-6 py-3 font-medium transition hover:bg-blue-500"
            >
              Connect on LinkedIn ↗
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-slate-800 px-6 py-8">
      <div class="mx-auto flex max-w-6xl flex-col items-center justify-between gap-4 text-sm text-slate-500 sm:flex-row">
        <p>© {{ new Date().getFullYear() }} Harpreet Kaur. All rights reserved.</p>

        <a
          href="https://ca.linkedin.com/in/dev-harpreet-kaur"
          target="_blank"
          rel="noopener noreferrer"
          class="transition hover:text-blue-400"
        >
          LinkedIn ↗
        </a>
      </div>
    </footer>
  </main>
</template>
