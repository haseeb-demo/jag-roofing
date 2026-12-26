<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * JAG Roofing - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

definePageMeta({
  colorMode: 'light'
})

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with normalization
const b = computed(() => {
  const data = live.value || {}
  return {
    ...data,
    title: cleanString(data.title) || 'JAG Roofing',
    category: cleanString(data.category) || 'Roofing Contractor',
    phone: cleanString(data.phone),
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    address: cleanString(data.complete_address?.street || data.address),
    city: cleanString(data.complete_address?.city),
    state: cleanString(data.complete_address?.state),
    zip: cleanString(data.complete_address?.postal_code),
    lat: safeNumber(data.latitude),
    lng: safeNumber(data.longitude || data.longtitude),
    images: safeArray(data.images),
    thumbnail: cleanString(data.thumbnail),
    reviews: safeArray(data.user_reviews),
    hours: data.open_hours || {}
  }
})

// 2. SEO & Meta
const pageTitle = computed(() => `${b.value.title} | Professional Roofing in ${b.value.city || 'Central California'}`)
const pageDescription = computed(() => {
  if (b.value.description) return b.value.description
  return `Reliable roofing services from ${b.value.title}. Specializing in leak repairs, maintenance, and certifications. Trusted professional with a ${b.value.rating} star rating.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    image: b.value.thumbnail || undefined,
    telephone: b.value.phone || undefined,
    priceRange: '$$',
    address: {
      streetAddress: b.value.address || undefined,
      addressLocality: b.value.city || undefined,
      addressRegion: b.value.state || undefined,
      postalCode: b.value.zip || undefined,
      addressCountry: 'US'
    },
    geo: (b.value.lat && b.value.lng) ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    aggregateRating: (b.value.rating && b.value.reviewCount) ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// 4. UI State
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// 5. Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

function handleNavClick() {
  isMenuOpen.value = false
}

async function handleContactSubmit() {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  // Validation
  if (!form.value.name || !form.value.email || !form.value.message) {
    formStatus.value = 'error'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.emails?.[0] || 'info@jagroofing.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// 6. Content Data
const services = [
  {
    title: 'Emergency Leak Repair',
    desc: 'Rapid response for roof leaks, especially during storm seasons. We provide immediate temporary fixes to prevent water damage.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'Residential Roofing',
    desc: 'Expert installation and repair for various roofing types, ensuring your home stays dry and secure.',
    icon: 'i-lucide-home'
  },
  {
    title: 'Roof Certifications',
    desc: 'Professional 2-year roof certifications for real estate transactions, refinances, and peace of mind.',
    icon: 'i-lucide-file-check'
  },
  {
    title: 'Regular Maintenance',
    desc: 'Preventative roof services to extend the life of your roof and catch small issues before they become costly leaks.',
    icon: 'i-lucide-shield-check'
  }
]

const faqs = computed(() => [
  {
    label: 'Do you handle emergency repairs during storms?',
    content: 'Yes, we specialize in rapid response during storm weather. We often provide temporary fixes to protect your home until conditions allow for permanent repairs.'
  },
  {
    label: 'What areas do you serve?',
    content: `We are based in the ${b.value.city || 'Fresno'} area and provide roofing services to the surrounding communities.`
  },
  {
    label: 'Do you provide roof certifications?',
    content: 'Yes, we provide 2-year roof certifications which are often required for home sales or refinancing.'
  },
  {
    label: 'How can I get an estimate?',
    content: 'You can call us directly or use our contact form. John typically comes out promptly to inspect and provide a fair estimate.'
  }
])

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return b.value.link || '#'
})

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail && !imgs.includes(b.value.thumbnail)) {
    imgs.unshift(b.value.thumbnail)
  }
  // Fallback to stock if no images
  if (imgs.length === 0) {
    return [
      { url: 'https://images.unsplash.com/photo-1635424710928-0544e8512fea?auto=format&fit=crop&q=80&w=800', alt: 'Professional roofing work' },
      { url: 'https://images.unsplash.com/photo-1628413993904-94ecb60f1239?auto=format&fit=crop&q=80&w=800', alt: 'Modern roof shingles' },
      { url: 'https://images.unsplash.com/photo-1449156001935-d2863fb72690?auto=format&fit=crop&q=80&w=800', alt: 'Roofing construction' }
    ]
  }
  return imgs.slice(0, 9).map(url => ({ url, alt: `Roofing project by ${b.value.title}` }))
})
</script>

<template>
  <div 
    class="min-h-screen font-sans bg-white text-slate-900 selection:bg-blue-100 selection:text-blue-900"
    style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-xl rounded-lg">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 transition-shadow duration-300">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <UIcon name="i-lucide-hammer" class="size-8 text-(--brand)" />
          <span class="text-xl font-bold tracking-tight group-hover:text-(--brand) transition-colors">{{ b.title }}</span>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-medium hover:text-(--brand) transition-colors">
            {{ item }}
          </a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 rounded-full font-semibold shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 md:hidden"
        >
          <div class="flex flex-col gap-4">
            <a 
              v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
              :key="item" 
              :href="`#${item.toLowerCase()}`" 
              class="px-4 py-3 text-lg font-medium border-b border-slate-50 last:border-0"
              @click="handleNavClick"
            >
              {{ item }}
            </a>
            <UButton 
              v-if="b.phone" 
              :to="`tel:${b.phone}`" 
              class="bg-(--brand) hover:bg-(--brand-dark) text-white justify-center py-4 rounded-xl text-lg font-bold"
              @click="handleNavClick"
            >
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-24 md:pt-24 md:pb-32 overflow-hidden">
        <div class="container mx-auto px-4 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <div v-if="b.rating" class="flex items-center gap-2 mb-6">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-600">{{ b.rating }} / 5 ({{ b.reviewCount }} Reviews)</span>
              </div>
              <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight text-slate-900 mb-6 text-balance leading-[1.1]">
                Reliable Roofing When You Need It Most.
              </h1>
              <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
                Expert roofing services in {{ b.city || 'Central California' }}. From emergency storm repairs to professional certifications, John and the JAG Roofing crew ensure your property stays protected with quality workmanship and fair pricing.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  href="#contact" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white text-lg px-10 py-5 rounded-2xl shadow-lg shadow-blue-900/10 justify-center font-bold"
                >
                  Get an Estimate
                </UButton>
                <UButton 
                  v-if="b.phone" 
                  :to="`tel:${b.phone}`" 
                  class="bg-white hover:bg-slate-50 text-slate-900 border-2 border-slate-200 text-lg px-10 py-5 rounded-2xl justify-center font-bold"
                >
                  Call {{ b.phone }}
                </UButton>
              </div>
            </div>
            <div class="relative group">
              <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
              <img 
                :src="galleryImages[0].url" 
                :alt="galleryImages[0].alt"
                class="relative rounded-2xl shadow-2xl w-full aspect-4/3 object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              >
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden md:block">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-green-100 flex items-center justify-center text-green-600">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Professional Crew</p>
                    <p class="text-sm text-slate-500">Prompt & Knowledgeable</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="bg-slate-50 py-16 border-y border-slate-100">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-4xl font-black text-(--brand) mb-1">{{ b.rating || '4.6' }}</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Star Rating</p>
            </div>
            <div class="text-center">
              <p class="text-4xl font-black text-(--brand) mb-1">{{ b.reviewCount || '13' }}+</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Satisfied Clients</p>
            </div>
            <div class="text-center">
              <p class="text-4xl font-black text-(--brand) mb-1">Prompt</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Service</p>
            </div>
            <div class="text-center">
              <p class="text-4xl font-black text-(--brand) mb-1">Fair</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Pricing</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="max-w-4xl mx-auto text-center mb-16">
            <h2 class="text-blue-600 font-bold tracking-widest uppercase text-sm mb-4">About JAG Roofing</h2>
            <p class="text-4xl md:text-5xl font-extrabold text-slate-900 mb-6">Expertise Born from Experience</p>
            <p class="text-lg text-slate-600 leading-relaxed">
              JAG Roofing, led by John, has built a reputation in the {{ b.city || 'Central California' }} region for being responsive, professional, and honest. We understand that a leaking roof is an emergency, especially during storm season. That's why we prioritize prompt inspections and effective solutions that fit your budget.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-(--brand-soft) border border-blue-100">
              <UIcon name="i-lucide-clock" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-bold mb-3">Timely Response</h3>
              <p class="text-slate-600">We respond quickly to calls, especially before big storms hit, ensuring your roof is assessed and sealed when you need it most.</p>
            </div>
            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-briefcase" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-bold mb-3">Professionalism</h3>
              <p class="text-slate-600">John and the crew are known for their courtesy, knowledge, and clear communication throughout the repair process.</p>
            </div>
            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-tag" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-bold mb-3">Fair Pricing</h3>
              <p class="text-slate-600">We believe in "Reasonable is Excellent." Our estimates are competitive and reflective of the high-quality work we provide.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-blue-400 font-bold tracking-widest uppercase text-sm mb-4">Our Services</h2>
              <p class="text-4xl md:text-5xl font-extrabold mb-6">Complete Roof Protection</p>
              <p class="text-slate-400 text-lg">Specializing in residential roofing solutions tailored to the specific weather challenges of {{ b.city || 'Central California' }}.</p>
            </div>
            <UButton href="#contact" class="bg-blue-600 hover:bg-blue-700 text-white font-bold px-8 py-4 rounded-xl shrink-0">
              Inquire About Service
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="svc in services" :key="svc.title" class="group p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors">
              <div class="size-14 rounded-xl bg-blue-500/20 flex items-center justify-center text-blue-400 mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="svc.icon" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ svc.title }}</h3>
              <p class="text-slate-400 leading-relaxed">{{ svc.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section id="gallery" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-extrabold text-slate-900 mb-4">Our Work</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">See the quality and care we put into every roofing project.</p>
          </div>
          <div class="columns-1 md:columns-2 lg:columns-3 gap-6 space-y-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group rounded-2xl overflow-hidden shadow-md">
              <img 
                :src="img.url" 
                :alt="img.alt"
                class="w-full h-auto object-cover transition-transform duration-500 group-hover:scale-105"
                loading="lazy"
                referrerpolicy="no-referrer"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-blue-600 font-bold tracking-widest uppercase text-sm mb-4">Testimonials</h2>
            <p class="text-4xl md:text-5xl font-extrabold text-slate-900 mb-6">What Our Clients Say</p>
            <div class="flex items-center justify-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="'i-lucide-star'" class="size-6 fill-current" />
              </div>
              <span class="font-bold text-lg">{{ b.rating || '4.6' }} Average Rating</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b.reviews.filter(r => r.Rating >= 4).slice(0, 6)" 
              :key="review.review_id"
              class="p-8 bg-white rounded-3xl shadow-sm border border-slate-100 flex flex-col"
            >
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900 leading-none mb-1">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500 uppercase tracking-tighter">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic line-clamp-6 flex-grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>
          
          <div v-if="b.link" class="text-center mt-12">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-(--brand) font-bold hover:underline">
              View all reviews on Google <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="container mx-auto px-4 max-w-3xl">
          <h2 class="text-3xl md:text-4xl font-extrabold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="faqs" variant="ghost" :ui="{ item: { padding: 'px-0 py-4' }, label: 'text-lg font-bold py-4 text-slate-900' }">
            <template #default="{ item, open }">
              <button class="flex items-center justify-between w-full py-4 text-left border-b border-slate-100">
                <span class="text-lg font-bold text-slate-900">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-slate-400" />
              </button>
            </template>
            <template #content="{ item }">
              <p class="text-slate-600 pb-6">{{ item.content }}</p>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact & Hours -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info -->
            <div>
              <h2 class="text-4xl font-extrabold text-slate-900 mb-8">Get In Touch</h2>
              <p class="text-lg text-slate-600 mb-12 text-pretty">
                Have a leak? Need a roof certification? We're here to help. Contact us for a fair estimate and professional service you can trust.
              </p>

              <div class="space-y-8 mb-12">
                <div v-if="b.phone" class="flex items-start gap-6 group">
                  <div class="size-12 rounded-2xl bg-white shadow-sm flex items-center justify-center text-(--brand) shrink-0 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Call Us</p>
                    <a :href="`tel:${b.phone}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b.city" class="flex items-start gap-6 group">
                  <div class="size-12 rounded-2xl bg-white shadow-sm flex items-center justify-center text-(--brand) shrink-0 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Service Area</p>
                    <p class="text-xl font-bold text-slate-900">{{ b.city }}{{ b.state ? `, ${b.state}` : '' }}</p>
                    <a v-if="b.lat" :href="directionsUrl" target="_blank" class="text-blue-600 font-bold hover:underline text-sm mt-1 inline-block">Get Directions</a>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div class="p-8 bg-white rounded-3xl shadow-sm border border-slate-100">
                <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  Operating Hours
                </h3>
                <div class="space-y-3">
                  <div 
                    v-for="(time, day) in hours" 
                    :key="day" 
                    class="flex justify-between items-center text-sm py-1 border-b border-slate-50 last:border-0"
                    :class="{ 'font-bold text-(--brand)': today === day }"
                  >
                    <span class="capitalize">{{ day }}</span>
                    <span>{{ time }}</span>
                  </div>
                  <div v-if="Object.keys(hours).length === 0" class="text-slate-500 italic">
                    Contact us for specific availability and emergency services.
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl shadow-slate-200/50 border border-slate-100">
              <h3 class="text-2xl font-bold mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Fill out the form below and we'll get back to you shortly.</p>

              <form v-if="formStatus !== 'success'" @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      v-model="form.name"
                      type="text" 
                      id="name" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-hidden transition-all"
                      placeholder="Jane Doe"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      v-model="form.email"
                      type="email" 
                      id="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-hidden transition-all"
                      placeholder="jane@example.com"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="form.phone"
                    type="tel" 
                    id="phone" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-hidden transition-all"
                    placeholder="(555) 000-0000"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea 
                    v-model="form.message"
                    id="message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-hidden transition-all resize-none"
                    placeholder="Tell us about your roofing needs..."
                  ></textarea>
                </div>

                <UButton 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-blue-900/10 justify-center text-lg disabled:opacity-50"
                >
                  {{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Message' }}
                </UButton>
                
                <p class="text-xs text-slate-400 text-center italic">
                  This form opens your email app with your message ready to send.
                </p>
              </form>

              <div v-else class="text-center py-12 px-4">
                <div class="size-20 rounded-full bg-green-100 flex items-center justify-center text-green-600 mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h4 class="text-2xl font-bold text-slate-900 mb-4">Message Prepared</h4>
                <p class="text-slate-600 mb-8">Your email application should have opened. If it didn't, please contact us directly at <span class="font-bold">{{ b.phone || 'our phone number' }}</span>.</p>
                <UButton @click="formStatus = 'idle'" variant="ghost" class="text-(--brand) font-bold">Send another message</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section v-if="b.lat && b.lng" class="h-[450px] w-full relative">
        <iframe
          class="w-full h-full border-0 grayscale opacity-80"
          :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.lat},${b.lng}`"
          loading="lazy"
          allowfullscreen
          referrerpolicy="no-referrer-when-downgrade"
        ></iframe>
        <div class="absolute inset-0 pointer-events-none bg-linear-to-t from-white via-transparent to-transparent"></div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-20">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-hammer" class="size-8 text-blue-400" />
              <span class="text-2xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm text-lg leading-relaxed mb-8">
              Professional roofing contractor serving the {{ b.city || 'Fresno' }} area. Knowledgeable, prompt, and reasonably priced roof repairs and maintenance.
            </p>
            <div v-if="b.link" class="flex gap-4">
              <a :href="b.link" target="_blank" rel="noopener" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-blue-600 transition-colors">
                <UIcon name="i-lucide-search" class="size-5" />
              </a>
            </div>
          </div>
          <div>
            <h4 class="font-bold text-lg mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="text-slate-400 hover:text-white transition-colors">{{ item }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-lg mb-6">Contact Info</h4>
            <ul class="space-y-4">
              <li v-if="b.phone" class="flex items-center gap-3 text-slate-400">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-400" />
                {{ b.phone }}
              </li>
              <li v-if="b.address" class="flex items-start gap-3 text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-400" />
                {{ b.address }}, {{ b.city }}
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div 
      v-if="b.phone || b.lat"
      class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-100 shadow-2xl p-4 pb-[env(safe-area-inset-bottom,16px)]"
    >
      <div class="grid grid-cols-2 gap-4">
        <UButton 
          v-if="b.phone" 
          :to="`tel:${b.phone}`" 
          class="bg-(--brand) hover:bg-(--brand-dark) text-white justify-center h-14 rounded-xl font-bold"
        >
          <UIcon name="i-lucide-phone" class="size-5 mr-2" />
          Call
        </UButton>
        <UButton 
          v-if="b.lat" 
          :to="directionsUrl" 
          target="_blank"
          class="bg-slate-900 hover:bg-black text-white justify-center h-14 rounded-xl font-bold"
        >
          <UIcon name="i-lucide-map" class="size-5 mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: #1e3a8a;
  --brand-dark: #1e40af;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

/* Base resets and custom styles */
body {
  @apply antialiased text-slate-900;
}

/* Custom shadow for cards */
.shadow-premium {
  box-shadow: 0 10px 40px -10px rgba(0,0,0,0.05);
}

/* Smooth transitions for links */
a {
  @apply transition-colors duration-200;
}

/* Prevent horizontal scroll */
html, body {
  max-width: 100vw;
  overflow-x: hidden;
}

/* Hide scrollbar during animations if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
