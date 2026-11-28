<template>
  <!--
    ProjectWalkthrough — modal slideshow that walks through a project page by page.
    Each page is an image or a short video with a title and caption.
    Keys: ← → navigate, Esc closes. Swipe works on touch devices.
  -->
  <Teleport to="body">
    <div
      v-if="project"
      class="fixed inset-0 z-50 flex items-center justify-center bg-navy/90 backdrop-blur-sm p-3 md:p-6"
      @click.self="$emit('close')"
    >
      <div
        ref="dialog"
        role="dialog"
        aria-modal="true"
        :aria-label="`${project.title} walkthrough`"
        tabindex="-1"
        class="flex max-h-full w-full max-w-5xl flex-col overflow-hidden rounded-xl border border-silver/20 bg-navy shadow-2xl outline-none"
        @keydown.left.prevent="prev"
        @keydown.right.prevent="next"
        @keydown.esc.prevent="$emit('close')"
      >
        <!-- Header -->
        <div class="flex items-start justify-between gap-4 border-b border-silver/10 p-4">
          <div>
            <h2 class="text-lg font-bold text-ivory">{{ project.title }}</h2>
            <p class="text-sm text-silver">{{ project.desc }}</p>
          </div>
          <button
            type="button"
            class="rounded-full p-2 text-silver hover:bg-steel/50 hover:text-emerald"
            aria-label="Close walkthrough"
            @click="$emit('close')"
          >✕</button>
        </div>

        <!-- Stage -->
        <div
          class="relative bg-black/40"
          @touchstart.passive="touchStart"
          @touchend.passive="touchEnd"
        >
          <video
            v-if="current.type === 'video'"
            :key="current.src"
            :src="current.src"
            :poster="current.poster"
            class="aspect-[16/10] w-full object-contain"
            controls
            playsinline
            preload="metadata"
          />
          <img
            v-else
            :key="current.src"
            :src="current.src"
            :alt="`${project.title}: ${current.title}`"
            class="aspect-[16/10] w-full object-contain"
          />

          <template v-if="total > 1">
            <button
              type="button"
              class="absolute left-3 top-1/2 h-11 w-11 -translate-y-1/2 rounded-full bg-navy/70 text-2xl text-ivory hover:bg-emerald/60"
              aria-label="Previous page"
              @click="prev"
            >‹</button>
            <button
              type="button"
              class="absolute right-3 top-1/2 h-11 w-11 -translate-y-1/2 rounded-full bg-navy/70 text-2xl text-ivory hover:bg-emerald/60"
              aria-label="Next page"
              @click="next"
            >›</button>
          </template>
        </div>

        <!-- Caption -->
        <div class="p-4">
          <div class="flex items-center justify-between">
            <p class="font-semibold text-ivory">{{ current.title }}</p>
            <p class="text-xs text-silver" aria-live="polite">{{ index + 1 }} / {{ total }}</p>
          </div>
          <p class="mt-1 text-sm text-silver">{{ current.caption }}</p>
        </div>

        <!-- Thumbnails -->
        <div v-if="total > 1" class="flex gap-2 overflow-x-auto px-4 pb-4">
          <button
            v-for="(p, i) in project.pages"
            :key="p.src"
            type="button"
            class="shrink-0 overflow-hidden rounded-md border-2 transition-opacity"
            :class="i === index ? 'border-emerald' : 'border-transparent opacity-60 hover:opacity-100'"
            :aria-label="`Go to ${p.title}`"
            :aria-current="i === index"
            @click="index = i"
          >
            <img :src="p.poster || p.src" alt="" class="h-14 w-24 object-cover object-top" loading="lazy" />
          </button>
        </div>

        <!-- Links -->
        <div class="flex flex-wrap gap-4 border-t border-silver/10 px-4 py-3 text-sm font-semibold">
          <a v-if="project.liveUrl" :href="project.liveUrl" target="_blank" rel="noopener noreferrer"
             class="text-emerald hover:underline">Live Site ↗</a>
          <a v-if="project.url" :href="project.url" target="_blank" rel="noopener noreferrer"
             class="text-silver hover:text-emerald">Code on GitHub ↗</a>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { ref, computed, watch, nextTick, onBeforeUnmount } from 'vue'

const props = defineProps({
  // Project with a `pages` array: [{ title, caption, type: 'image' | 'video', src, poster? }]
  project: { type: Object, default: null },
})
defineEmits(['close'])

const index = ref(0)
const dialog = ref(null)
let opener = null

const total = computed(() => props.project?.pages?.length ?? 0)
const current = computed(() => props.project.pages[index.value])

const next = () => (index.value = (index.value + 1) % total.value)
const prev = () => (index.value = (index.value - 1 + total.value) % total.value)

let startX = 0
const touchStart = (e) => (startX = e.touches[0].clientX)
const touchEnd = (e) => {
  const dx = e.changedTouches[0].clientX - startX
  if (Math.abs(dx) > 50) dx < 0 ? next() : prev()
}

// Open: reset slide, lock page scroll, focus dialog. Close: restore focus.
watch(
  () => props.project,
  async (p) => {
    if (p) {
      index.value = 0
      opener = document.activeElement
      document.body.style.overflow = 'hidden'
      await nextTick()
      dialog.value?.focus()
    } else {
      document.body.style.overflow = ''
      opener?.focus?.()
    }
  }
)
onBeforeUnmount(() => (document.body.style.overflow = ''))
</script>
