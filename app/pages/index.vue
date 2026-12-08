<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const businessName = b.value?.title || 'Dental Clinic'
const category = b.value?.category || 'Dental Clinic'
const location = b.value?.complete_address?.city || 'Karachi'
const title = `${businessName} | ${category} in ${location}`
const description = `Visit ${businessName} in ${location} for professional dental care. We specialize in implants, root canals, teeth whitening, and pain-free procedures. Book your appointment today.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title
})

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Formatting
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const phone = cleanString(b.value?.phone)
const address = cleanString(b.value?.address)

// Navigation
const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// Hours logic
const today = ref<number | null>(null)
onMounted(() => {
  today.value = new Date().getDay()
})

const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const getTodayHours = () => {
  if (today.value === null) return null
  const dayName = days[today.value]
  return b.value?.open_hours?.[dayName] || null
}

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@haroonshahdentistry.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via website')}&body=${encodeURIComponent('Name: ' + form.value.name + '\nPhone: ' + form.value.phone + '\n\nMessage:\n' + form.value.message)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #0f766e;">
    <!-- Header -->
    <header class="fixed top-0 inset-x-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight">{{ businessName }}</a>
        
        <div class="hidden md:flex gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
        </div>

        <UButton :to="`tel:${phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="fixed inset-0 z-40 bg-white pt-24 px-6 md:hidden">
      <div class="flex flex-col gap-6 text-xl">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMobileMenuOpen = false">{{ link.name }}</a>
      </div>
    </div>

    <main class="pt-20">
      <!-- Hero -->
      <section id="hero" class="py-20 md:py-32 px-6 max-w-7xl mx-auto grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink)">{{ category }}</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold mb-6 tracking-tight text-balance">Professional Dental Care in {{ location }}</h1>
          <p class="text-lg text-slate-600 mb-8 max-w-lg">Expert dental services specializing in implants, root canals, and pain-free care. Experience premium treatment in the heart of Clifton.</p>
          <div class="flex gap-4">
            <UButton :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Call {{ phone }}</UButton>
          </div>
        </div>
        <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Dental Clinic" class="rounded-2xl shadow-xl w-full h-auto aspect-video object-cover" referrerpolicy="no-referrer" />
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-6 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div v-for="(stat, i) in [{l: 'Rating', v: b?.review_rating}, {l: 'Reviews', v: b?.review_count}, {l: 'Category', v: category}, {l: 'City', v: location}]" :key="i">
            <p class="text-sm text-slate-500 uppercase tracking-wider">{{ stat.l }}</p>
            <p class="text-2xl font-bold">{{ stat.v }}</p>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in b?.user_reviews?.slice(0, 3)" :key="review.review_id" class="p-6 border border-slate-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex text-(--brand-ink)">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-slate-600 line-clamp-3">{{ review.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-(--brand-soft)">
        <div class="max-w-5xl mx-auto px-6 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
            <p class="mb-8">We are here to help. Reach out to book an appointment or ask questions.</p>
            <div class="flex flex-col gap-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ address }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <div class="flex flex-col gap-4">
              <input v-model="form.name" required placeholder="Name" class="p-3 border rounded-md" />
              <input v-model="form.email" type="email" required placeholder="Email" class="p-3 border rounded-md" />
              <textarea v-model="form.message" required placeholder="Your message" class="p-3 border rounded-md h-32"></textarea>
              <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" />
              <UButton type="submit" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) justify-center">Send Enquiry</UButton>
              <p v-if="status === 'success'" class="text-sm text-(--brand-ink)">Your email app should have opened. If not, contact us directly.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 text-center text-slate-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton href="#contact" class="flex-1 justify-center bg-slate-800">Enquire</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
