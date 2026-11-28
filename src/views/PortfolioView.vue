<template>
  <div class="relative min-h-screen overflow-hidden">

    <!-- Decorative background orbs -->
    <div class="absolute top-20 right-0 w-96 h-96 bg-steel/50 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute bottom-20 left-0 w-80 h-80 bg-emerald/5 rounded-full blur-3xl pointer-events-none"></div>

    <div class="relative px-8 md:px-16 lg:px-32 py-24">

      <!-- Header -->
      <section class="mb-6">
        <p class="text-emerald text-xs font-semibold tracking-widest uppercase mb-4">My Work</p>
        <h1 class="text-4xl md:text-6xl font-bold leading-tight mb-6">Portfolio</h1>
        <p class="text-silver text-lg max-w-2xl leading-relaxed">
          A selection of projects built across frontend, backend, and full-stack development.
        </p>
      </section>

      <!-- Filter Tabs -->
      <section class="mb-12 flex flex-wrap gap-2">
        <button
          v-for="tag in filters"
          :key="tag"
          @click="activeFilter = tag"
          :class="[
            'px-4 py-1.5 rounded-full text-xs font-semibold tracking-wide uppercase transition-colors duration-200',
            activeFilter === tag
              ? 'bg-emerald/30 border border-emerald/60 text-emerald'
              : 'bg-steel/30 border border-silver/20 text-silver hover:border-emerald/30 hover:text-emerald'
          ]"
        >
          {{ tag }}
        </button>
      </section>

      <!-- Project Grid -->
      <section class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <component
          :is="project.pages?.length ? 'button' : 'a'"
          v-for="project in filteredProjects"
          :key="project.title"
          v-bind="project.pages?.length
            ? { type: 'button', 'aria-label': `View walkthrough of ${project.title}` }
            : { href: project.url, target: '_blank', rel: 'noopener noreferrer' }"
          @click="project.pages?.length && (activeProject = project)"
          class="text-left bg-steel/30 backdrop-blur-sm border border-silver/10 rounded-xl overflow-hidden flex flex-col hover:border-emerald/40 hover:bg-steel/50 transition-all duration-200 group"
          data-reveal
        >
          <!-- Preview image (if provided) or placeholder -->
          <div class="relative w-full h-40 bg-navy/60 overflow-hidden border-b border-silver/10">
            <img
              v-if="project.preview"
              :src="project.preview"
              :alt="project.title + ' preview'"
              loading="lazy"
              class="w-full h-full object-cover object-top group-hover:scale-105 transition-transform duration-300"
            />
            <div v-else class="w-full h-full flex items-center justify-center">
              <div class="w-14 h-14 rounded-xl bg-emerald/15 border border-emerald/20 flex items-center justify-center text-3xl opacity-60">
                {{ project.icon }}
              </div>
            </div>
            <!-- External link indicator on hover (GitHub-only cards) -->
            <div v-if="!project.pages?.length" class="absolute top-3 right-3 opacity-0 group-hover:opacity-100 transition-opacity duration-200">
              <svg class="w-4 h-4 text-emerald" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
              </svg>
            </div>
          </div>

          <!-- Card body -->
          <div class="p-6 flex flex-col flex-1">
            <h2 class="text-ivory font-bold text-lg mb-2 group-hover:text-emerald transition-colors duration-200">
              {{ project.title }}
            </h2>
            <p class="text-silver text-sm leading-relaxed mb-6 flex-1">{{ project.desc }}</p>

            <!-- Tech tags -->
            <div class="flex flex-wrap gap-2">
              <span
                v-for="tech in project.tech"
                :key="tech"
                class="text-xs px-2 py-0.5 rounded-full bg-navy/60 border border-silver/20 text-silver/70"
              >
                {{ tech }}
              </span>
            </div>

            <p v-if="project.pages?.length" class="mt-4 text-xs font-semibold uppercase tracking-wide text-emerald">
              View walkthrough · {{ project.pages.length }} {{ project.pages.length === 1 ? 'page' : 'pages' }} →
            </p>
          </div>
        </component>
      </section>

      <ProjectWalkthrough :project="activeProject" @close="activeProject = null" />

      <!-- GitHub CTA -->
      <section class="mt-20 text-center">
        <p class="text-silver mb-6">See everything on GitHub</p>
        <a
          href="https://github.com/aprilsears/"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-3 bg-steel/30 backdrop-blur-sm border border-silver/20 text-ivory px-8 py-3 rounded-xl hover:border-emerald/50 hover:text-emerald transition-colors duration-200"
        >
          <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0 0 24 12c0-6.63-5.37-12-12-12z"/>
          </svg>
          View All Repositories
        </a>
      </section>

    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useScrollReveal } from '@/composables/useScrollReveal'
import ProjectWalkthrough from '@/components/ProjectWalkthrough.vue'

useScrollReveal()

const activeFilter = ref('All')
const activeProject = ref(null)

const filters = ['All', 'Vue', 'JavaScript', 'HTML/CSS', 'Node.js', 'React']

const projects = [
  {
    title: 'Mock Store',
    desc: 'A mock e-commerce storefront demonstrating the ability to build and manage a full product-browsing experience.',
    url: 'https://github.com/aprilsears/MockStore',
    icon: '🛒',
    preview: '/images/portfolio/mock-store.png',
    pages: [
      { title: 'Shop', caption: 'Rare indoor plant catalog with care requirements for each plant.', type: 'image', src: '/images/portfolio/mock-store/01-home.webp' },
      { title: 'Sign in', caption: 'Sign-in modal.', type: 'image', src: '/images/portfolio/mock-store/02-sign-in.webp' },
      { title: 'Cart', caption: 'Slide-out cart with quantity controls and running total.', type: 'image', src: '/images/portfolio/mock-store/03-cart.webp' },
      { title: 'Checkout: shipping', caption: 'Step 1 of a three-step checkout with form validation.', type: 'image', src: '/images/portfolio/mock-store/04-checkout-shipping.webp' },
      { title: 'Checkout: payment', caption: 'Step 2: payment details (test data only).', type: 'image', src: '/images/portfolio/mock-store/05-checkout-payment.webp' },
      { title: 'Checkout: review', caption: 'Step 3: review the order before placing it.', type: 'image', src: '/images/portfolio/mock-store/06-checkout-review.webp' },
      { title: 'Order confirmed', caption: 'Confirmation with order number and total.', type: 'image', src: '/images/portfolio/mock-store/07-order-confirmed.webp' },
    ],
    tech: ['Vue', 'JavaScript', 'CSS'],
    tags: ['Vue', 'JavaScript'],
  },
  {
    title: 'A Web of Code',
    desc: 'Business website for A Web of Code — built with Vue 3, Tailwind CSS v4, and tsParticles.',
    url: 'https://github.com/aprilsears/awebofcode',
    icon: '🌐',
    preview: '/images/portfolio/a-web-of-code.png',
    pages: [
      { title: 'Home', caption: 'Landing page with animated particle background and services overview.', type: 'image', src: '/images/portfolio/a-web-of-code/home.webp' },
      { title: 'About', caption: 'Who I am and how I work with small businesses.', type: 'image', src: '/images/portfolio/a-web-of-code/about.webp' },
      { title: 'Services', caption: 'Packages and pricing for custom web development.', type: 'image', src: '/images/portfolio/a-web-of-code/services.webp' },
      { title: 'Contact', caption: 'Project inquiry form.', type: 'image', src: '/images/portfolio/a-web-of-code/contact.webp' },
    ],
    tech: ['Vue', 'Tailwind', 'Vite'],
    tags: ['Vue'],
  },
  {
    title: 'Chronically Well (Vue)',
    desc: 'Exercise and wellness tracking app rebuilt in Vue with a component-driven architecture.',
    url: 'https://github.com/aprilsears/chronically-well-vue',
    icon: '🏃',
    preview: '/images/portfolio/chronically-well-vue.png',
    pages: [
      { title: 'Home', caption: 'Landing page for the wellness tracker.', type: 'image', src: '/images/portfolio/chronically-well-vue/home.webp' },
      { title: 'Calculator', caption: 'Calorie and macro calculator.', type: 'image', src: '/images/portfolio/chronically-well-vue/calculator.webp' },
      { title: 'Nutrition', caption: 'Food search for nutrition lookup.', type: 'image', src: '/images/portfolio/chronically-well-vue/nutrition.webp' },
      { title: 'Workouts', caption: 'Exercise library.', type: 'image', src: '/images/portfolio/chronically-well-vue/workouts.webp' },
    ],
    tech: ['Vue', 'JavaScript', 'CSS'],
    tags: ['Vue'],
  },
  {
    title: 'Chronically Well',
    desc: 'Web dev capstone project — a wellness and exercise tracker built with vanilla JavaScript.',
    url: 'https://github.com/aprilsears/chronically-well',
    icon: '💪',
    preview: '/images/portfolio/chronically-well.png',
    pages: [
      { title: 'Home', caption: 'Landing page built with vanilla JavaScript.', type: 'image', src: '/images/portfolio/chronically-well/home.webp' },
      { title: 'Macro calculator', caption: 'Calculates daily calorie and macro targets.', type: 'image', src: '/images/portfolio/chronically-well/calculator.webp' },
      { title: 'Nutrition', caption: 'Nutrition lookup page.', type: 'image', src: '/images/portfolio/chronically-well/nutrition.webp' },
      { title: 'Workout database', caption: 'Searchable exercise database.', type: 'image', src: '/images/portfolio/chronically-well/workouts.webp' },
    ],
    tech: ['JavaScript', 'HTML', 'CSS'],
    tags: ['JavaScript'],
  },
  {
    title: 'Movie Watchlist App',
    desc: 'Movie watchlist with personalized star ratings — search, save, and rate your films.',
    url: 'https://github.com/aprilsears/movie-watchlist-app',
    icon: '🎬',
    preview: '/images/portfolio/movie-watchlist.png',
    pages: [
      { title: 'Discover', caption: 'Search for movies to add to your collection.', type: 'image', src: '/images/portfolio/movie-watchlist/home.webp' },
      { title: 'My Collection', caption: 'Saved movies with personal star ratings.', type: 'image', src: '/images/portfolio/movie-watchlist/watchlist.webp' },
    ],
    tech: ['HTML', 'CSS', 'JavaScript'],
    tags: ['HTML/CSS', 'JavaScript'],
  },
  {
    title: 'Personal Portfolio & Blog',
    desc: 'Earlier personal portfolio and blog site built with HTML and CSS.',
    url: 'https://github.com/aprilsears/aprilsears-site-blog',
    icon: '✍️',
    preview: '/images/portfolio/portfolio-blog.png',
    pages: [
      { title: 'Home', caption: 'Hero and latest posts.', type: 'image', src: '/images/portfolio/portfolio-blog/home.webp' },
      { title: 'About', caption: 'About page.', type: 'image', src: '/images/portfolio/portfolio-blog/about.webp' },
      { title: 'Projects', caption: 'Project cards.', type: 'image', src: '/images/portfolio/portfolio-blog/projects.webp' },
      { title: 'Blog', caption: 'Blog post list with filters.', type: 'image', src: '/images/portfolio/portfolio-blog/blog.webp' },
    ],
    tech: ['HTML', 'CSS'],
    tags: ['HTML/CSS'],
  },
  {
    title: 'Dashboard',
    desc: 'Interactive dashboard with live data.',
    url: 'https://github.com/aprilsears/weather-dashboard',
    icon: '📊',
    preview: '/images/portfolio/dashboard.png',
    tech: ['JavaScript', 'API', 'HTML', 'CSS', 'React'],
    tags: ['JavaScript'],
  },
  {
    title: 'Book Store APP',
    desc: 'Server-rendered book store app built with React, Node.js and Express.',
    url: 'https://github.com/aprilsears/book-store',
    icon:'📚',
    preview: '/images/portfolio/bookstore.png',
    pages: [
      { title: 'The Pink Shelf', caption: 'Storefront with bestsellers by genre, book box promo, and a book club poll.', type: 'image', src: '/images/portfolio/book-store/home.webp' },
    ],
    tech: ['React', 'Node.js', 'Express', 'JavaScript'],
    tags: ['Node.js', 'React', 'JavaScript'], 
  },

]

const filteredProjects = computed(() =>
  activeFilter.value === 'All'
    ? projects
    : projects.filter(p => p.tags.includes(activeFilter.value))
)
</script>
