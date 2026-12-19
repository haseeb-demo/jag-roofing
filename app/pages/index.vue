<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

/**
 * JAG ROOFING - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with defensive fallback
const b = computed(() => liveData.value || {})

// --- Helpers & Normalization ---
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isNotEmpty = (val: unknown) => cleanString(val).length > 0 && cleanString(val).toLowerCase() !== 'n/a'
const safeArr = <T>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])
const safeNum = (val: unknown): number | null => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'JAG Roofing')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessRating = computed(() => safeNum(b.value?.review_rating))
const businessReviewCount = computed(() => safeNum(b.value?.review_count))

// --- Location & Maps ---
const hasCoordinates = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longtitude ?? b.value?.longitude)
  return lat !== null && lng !== null
})

const googleMapsLink = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude ?? b.value?.longitude
  if (hasCoordinates.value) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessName.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude ?? b.value?.longitude
  if (!hasCoordinates.value) return null
  return `https://maps.google.com/maps?q=${lat},${lng}&t=&z=14&ie=UTF8&iwloc=&output=embed`
})

// --- Services (Derived from category and reviews) ---
const services = computed(() => {
  const list = [
    { title: 'Emergency Leak Repair', desc: 'Rapid response to roof leaks, especially before and during storm seasons.', icon: 'i-lucide-droplets' },
    { title: 'Roof Certifications', desc: 'Professional 2-year roof certifications for residential and rental properties.', icon: 'i-lucide-file-check' },
    { title: 'Regular Maintenance', desc: 'Scheduled roof inspections and service to extend the lifespan of your roof.', icon: 'i-lucide-wrench' },
    { title: 'Full Inspection', desc: 'Thorough assessment of roofing systems to identify potential vulnerabilities.', icon: 'i-lucide-search' }
  ]
  return list
})

// --- Reviews ---
const reviews = computed(() => {
  const raw = safeArr<any>(b.value?.user_reviews)
  // Deduplicate and filter for text content
  const unique = Array.from(new Map(raw.map(r => [r.review_id, r])).values())
  return unique
    .filter(r => isNotEmpty(r.Description || r.text_original))
    .filter(r => (r.Rating || r.rating_float) >= 4) // Focus on positive sentiment for the highlight section
    .slice(0, 6)
})

// --- State & UI ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name.trim()} - Website`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )

  const mailtoUrl = `mailto:${encodeURIComponent('jagroofing@example.com')}?subject=${subject}&body=${body}`
  
  // Simulate native delay before opening mail client
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

// --- SEO & Meta ---
const seoTitle = computed(() => `${businessName.value} | Expert Roofing Contractor in Central California`)
const seoDesc = computed(() => {
  return `Professional roofing services by JAG Roofing. Specializing in leak repairs, roof certifications, and storm preparation. Highly rated for timely and fair-priced service.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Schema.org
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'RoofingContractor',
    name: businessName.value,
    telephone: businessPhone.value,
    image: b.value?.thumbnail,
    address: {
      '@type': 'PostalAddress',
      addressLocality: 'Central California',
      addressRegion: 'CA'
    },
    geo: hasCoordinates.value ? {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude ?? b.value?.longitude
    } : undefined,
    aggregateRating: businessRating.value ? {
      '@type': 'AggregateRating',
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value
    } : undefined
  })
])
</script>

<template>
  <div 
    class="min-h-screen font-sans text-slate-900 bg-white selection:bg-blue-100"
    style="
      --brand: #1e40af; 
      --brand-dark: #1e3a8a; 
      --brand-soft: #eff6ff; 
      --brand-ink: #1e40af;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-2xl font-black tracking-tighter text-(--brand-ink)">JAG<span class="text-slate-400">ROOFING</span></span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="businessPhone"
            :to="`tel:${businessPhone}`"
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6 transition-all shadow-sm hover:shadow-md"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a href="#services" @click="isMenuOpen = false" class="text-lg font-semibold py-2">Services</a>
            <a href="#about" @click="isMenuOpen = false" class="text-lg font-semibold py-2">About</a>
            <a href="#reviews" @click="isMenuOpen = false" class="text-lg font-semibold py-2">Reviews</a>
            <a href="#contact" @click="isMenuOpen = false" class="text-lg font-semibold py-2">Contact</a>
            <hr class="border-slate-100" />
            <div class="flex flex-col gap-3">
              <UButton 
                v-if="businessPhone"
                :to="`tel:${businessPhone}`"
                size="lg"
                block
                class="bg-(--brand) text-white font-bold"
              >
                Call {{ businessPhone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-32 lg:pb-40 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1635414809632-1596280490b4?auto=format&fit=crop&q=80&w=2000" 
            alt="New roof installation under a clear sky"
            class="w-full h-full object-cover opacity-15 grayscale-[20%]"
            loading="eager"
            fetchpriority="high"
          />
          <div class="absolute inset-0 bg-linear-to-b from-white/90 via-white/40 to-white"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center md:text-left">
          <div class="inline-flex items-center gap-2 bg-blue-50 text-(--brand-ink) px-4 py-1.5 rounded-full text-sm font-bold mb-8 animate-fade-in">
            <UIcon name="i-lucide-shield-check" class="size-4" />
            <span>Serving Central California</span>
          </div>
          
          <h1 class="text-5xl md:text-7xl font-black text-slate-900 tracking-tight mb-6 text-balance">
            {{ businessName }}
          </h1>
          
          <p class="max-w-2xl text-xl md:text-2xl text-slate-600 mb-10 text-pretty leading-relaxed">
            Reliable, timely, and professional roofing services. We specialize in emergency repairs and inspections to protect your home before the storm hits.
          </p>

          <div class="flex flex-col sm:flex-row items-center gap-4">
            <UButton 
              href="#contact"
              size="xl"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 rounded-xl font-bold shadow-lg transition-transform hover:scale-105 active:scale-95"
            >
              Get a Free Estimate
            </UButton>
            <UButton 
              v-if="businessPhone"
              :to="`tel:${businessPhone}`"
              size="xl"
              variant="outline"
              class="border-slate-200 text-slate-700 bg-white px-10 py-4 rounded-xl font-bold hover:bg-slate-50"
            >
              Call {{ businessPhone }}
            </UButton>
          </div>

          <div v-if="businessRating" class="mt-12 flex items-center justify-center md:justify-start gap-4">
            <div class="flex items-center gap-1 text-amber-500">
              <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(businessRating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
            </div>
            <span class="text-slate-600 font-medium">
              <span class="text-slate-900 font-bold">{{ businessRating }}</span> / 5 based on {{ businessReviewCount }} reviews
            </span>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">Timely</div>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Fast Response</p>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">Fair</div>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Competitive Pricing</p>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">Expert</div>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Knowledgeable Crew</p>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">Local</div>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Community Owned</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase mb-4">What We Offer</h2>
            <h3 class="text-4xl md:text-5xl font-black text-slate-900 mb-6">Complete Roofing Solutions</h3>
            <p class="text-lg text-slate-600 leading-relaxed">
              From emergency troubleshooting to preventive maintenance, we ensure your roof remains watertight and safe through every season.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="group bg-white p-8 rounded-3xl border border-slate-100 shadow-sm hover:shadow-xl transition-all duration-300 hover:-translate-y-1"
            >
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold mb-3 text-slate-900">{{ service.title }}</h4>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us -->
      <section id="about" class="py-24 bg-slate-900 text-white overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl relative z-10 border-4 border-slate-800">
                <img 
                  src="https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&q=80&w=800" 
                  alt="Professional roofing contractor at work"
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div class="absolute -bottom-10 -right-10 size-64 bg-(--brand) rounded-full blur-3xl opacity-20"></div>
            </div>
            
            <div>
              <h2 class="text-sm font-bold text-blue-400 tracking-widest uppercase mb-4">Professional & Knowledgeable</h2>
              <h3 class="text-4xl md:text-5xl font-black mb-8 leading-tight">Expertise You Can Trust Under Pressure</h3>
              
              <div class="space-y-6">
                <p class="text-lg text-slate-300 leading-relaxed">
                  Led by John, JAG Roofing has established a reputation for being prompt and efficient, particularly when clients face urgent roofing issues before major storms.
                </p>
                <p class="text-lg text-slate-300 leading-relaxed">
                  Our clients frequently highlight our crew's professionalism and fair pricing. We believe in clear communication, providing photos of the problem areas, and offering both temporary and permanent solutions tailored to your situation.
                </p>
              </div>

              <div class="mt-12 grid grid-cols-2 gap-8">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-blue-400 shrink-0 mt-1" />
                  <div>
                    <span class="block font-bold">Responsive</span>
                    <span class="text-sm text-slate-400">Same-day assessments</span>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-blue-400 shrink-0 mt-1" />
                  <div>
                    <span class="block font-bold">Efficient</span>
                    <span class="text-sm text-slate-400">Timely repairs</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="b?.thumbnail" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Our Work</h2>
            <h3 class="text-4xl font-black text-slate-900">Project Gallery</h3>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-8">
            <!-- Main Thumbnail -->
            <div class="col-span-2 md:col-span-2 row-span-2 rounded-3xl overflow-hidden shadow-lg border border-slate-100 group">
              <img 
                :src="b.thumbnail" 
                :alt="`${businessName} main project image`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                referrerpolicy="no-referrer"
                loading="lazy"
              />
            </div>
            <!-- Illustrative stock for gallery -->
            <div class="rounded-2xl overflow-hidden shadow-md border border-slate-100 group h-48 md:h-full">
              <img 
                src="https://images.unsplash.com/photo-1628177142898-93e36e4e3a50?auto=format&fit=crop&q=80&w=400" 
                alt="Shingle roof detail"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform"
                loading="lazy"
              />
            </div>
            <div class="rounded-2xl overflow-hidden shadow-md border border-slate-100 group h-48 md:h-full">
              <img 
                src="https://images.unsplash.com/photo-1505798577917-a65157d3320a?auto=format&fit=crop&q=80&w=400" 
                alt="Roofing construction"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform"
                loading="lazy"
              />
            </div>
          </div>
          <p class="text-center mt-8 text-sm text-slate-400 italic">Photos show actual business projects and illustrative examples of our roofing craftsmanship.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Testimonials</h2>
              <h3 class="text-4xl font-black text-slate-900">What Our Clients Say</h3>
            </div>
            <div v-if="businessRating" class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100 flex items-center gap-6">
              <div class="text-center border-r border-slate-100 pr-6">
                <div class="text-3xl font-black text-slate-900">{{ businessRating }}</div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Rating</div>
              </div>
              <div class="text-center">
                <div class="text-3xl font-black text-slate-900">{{ businessReviewCount }}</div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in reviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="lg"
                  class="bg-slate-100"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" :class="i > (review.Rating || review.rating_float) ? 'opacity-20' : ''" />
                  </div>
                </div>
              </div>
              
              <blockquote class="text-slate-600 leading-relaxed mb-6 flex-grow line-clamp-6 italic">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              
              <div class="text-xs font-bold text-slate-400 uppercase tracking-widest mt-auto">
                {{ review.When }}
              </div>
            </div>
          </div>

          <div class="mt-16 text-center">
            <UButton 
              v-if="b?.link" 
              :to="b.link" 
              target="_blank"
              variant="link"
              color="gray"
              class="font-bold text-slate-500 hover:text-(--brand-ink)"
            >
              View all reviews on Google Maps
            </UButton>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase mb-4">FAQ</h2>
            <h3 class="text-4xl font-black text-slate-900">Common Questions</h3>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between gap-4 cursor-pointer focus:outline-hidden">
                <h4 class="text-lg font-bold text-slate-900">Do you offer emergency leak repairs?</h4>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, we specialize in rapid response leak troubleshooting and temporary fixes, especially during big storms to prevent further interior damage.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between gap-4 cursor-pointer focus:outline-hidden">
                <h4 class="text-lg font-bold text-slate-900">Can you provide roof certifications?</h4>
                <summary class="hidden">What is a roof certification?</summary>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Absolutely. We provide 2-year roof certifications for residential properties, which are often required during home sales or refinancing.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between gap-4 cursor-pointer focus:outline-hidden">
                <h4 class="text-lg font-bold text-slate-900">Do you offer free estimates?</h4>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We provide professional assessments. For service visits and troubleshooting, there is typically a reasonable service charge, while large repair or replacement estimates are handled case-by-case.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Form Section -->
      <section id="contact" class="py-24 bg-slate-50 border-t border-slate-100 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info -->
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Get In Touch</h2>
              <h3 class="text-4xl md:text-5xl font-black text-slate-900 mb-8">Contact Us Today</h3>
              
              <div class="space-y-8">
                <div v-if="businessPhone" class="flex gap-6 group">
                  <div class="size-14 bg-white rounded-2xl shadow-sm flex items-center justify-center shrink-0 border border-slate-100 group-hover:border-(--brand) transition-colors">
                    <UIcon name="i-lucide-phone-call" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Call for Service</div>
                    <a :href="`tel:${businessPhone}`" class="text-2xl font-black text-slate-900 hover:text-(--brand-ink) transition-colors">{{ businessPhone }}</a>
                  </div>
                </div>

                <div v-if="hasCoordinates" class="flex gap-6 group">
                  <div class="size-14 bg-white rounded-2xl shadow-sm flex items-center justify-center shrink-0 border border-slate-100 group-hover:border-(--brand) transition-colors">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Our Service Area</div>
                    <div class="text-xl font-bold text-slate-900">Serving Central California</div>
                    <UButton 
                      :to="googleMapsLink" 
                      target="_blank"
                      variant="link"
                      class="p-0 text-(--brand-ink) font-bold mt-1"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>
              </div>

              <!-- Map Fallback -->
              <div v-if="mapEmbedUrl" class="mt-12 rounded-3xl overflow-hidden border-4 border-white shadow-xl h-64 bg-slate-200">
                <iframe 
                  :src="mapEmbedUrl" 
                  class="w-full h-full border-0" 
                  loading="lazy" 
                  referrerpolicy="no-referrer"
                ></iframe>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white p-8 md:p-12 rounded-4xl shadow-2xl shadow-blue-900/5 border border-slate-100">
              <div v-if="formStatus === 'success'" class="text-center py-12" aria-live="polite">
                <div class="size-20 bg-green-50 text-green-500 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-10" />
                </div>
                <h4 class="text-2xl font-black text-slate-900 mb-4">Request Initiated</h4>
                <p class="text-slate-600 mb-8">Your email application should have opened with your enquiry ready to send. If not, please call us directly at <strong>{{ businessPhone }}</strong>.</p>
                <UButton variant="outline" class="font-bold" @click="formStatus = 'idle'">Start New Enquiry</UButton>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <h4 class="text-2xl font-black text-slate-900 mb-2">Send an Enquiry</h4>
                <p class="text-slate-600 mb-8">Describe your roofing needs and we'll get back to you promptly.</p>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Project Details *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    placeholder="E.g., Roof leak repair needed before next rain..."
                  ></textarea>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-black h-14 rounded-xl shadow-lg transition-all"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Open Email App to Send</span>
                  </UButton>
                  <p class="mt-4 text-xs text-center text-slate-400">
                    This form will open your email application with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 lg:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-2">
            <div class="text-3xl font-black tracking-tighter text-white mb-6">JAG<span class="text-slate-700">ROOFING</span></div>
            <p class="max-w-sm leading-relaxed mb-8">
              Professional roofing solutions dedicated to protecting your home and family. Timely response and fair pricing across Central California.
            </p>
            <div v-if="businessRating" class="flex items-center gap-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > (businessRating) ? 'opacity-20' : ''" />
              </div>
              <span class="text-white font-bold">{{ businessRating }}</span>
              <span class="text-xs uppercase tracking-widest opacity-60">Customer Rating</span>
            </div>
          </div>

          <div>
            <h5 class="text-white font-black uppercase tracking-widest text-sm mb-6">Navigation</h5>
            <ul class="space-y-4 font-bold">
              <li><a href="#" class="hover:text-white transition-colors">Top</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Get Started</a></li>
            </ul>
          </div>

          <div>
            <h5 class="text-white font-black uppercase tracking-widest text-sm mb-6">Contact</h5>
            <ul class="space-y-4">
              <li v-if="businessPhone" class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                <a :href="`tel:${businessPhone}`" class="text-white font-bold hover:underline">{{ businessPhone }}</a>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" />
                <span>Central California Service Area</span>
              </li>
              <li v-if="hasCoordinates">
                <UButton :to="googleMapsLink" target="_blank" variant="link" color="primary" class="p-0 font-bold">
                  View on Google Maps
                </UButton>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col md:flex-row items-center justify-between gap-4 text-xs font-bold uppercase tracking-widest">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>Roofing Contractor</span>
            <span>Privacy Policy</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-4 bg-white/95 backdrop-blur-md border-t border-slate-100 flex gap-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.08)]">
      <UButton 
        v-if="businessPhone"
        :to="`tel:${businessPhone}`"
        size="xl"
        class="flex-1 bg-(--brand) text-white font-black h-14 rounded-2xl"
      >
        <UIcon name="i-lucide-phone" />
        Call Now
      </UButton>
      <UButton 
        href="#contact"
        size="xl"
        variant="outline"
        class="flex-1 border-slate-200 text-slate-900 bg-white font-black h-14 rounded-2xl"
      >
        <UIcon name="i-lucide-mail" />
        Enquire
      </UButton>
    </div>
  </div>
</template>

<style>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fade-in 0.8s ease-out forwards;
}

/* Custom scroll-margin for smooth anchor links */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Accessibility: respect reduced motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
  .animate-fade-in {
    animation: none !important;
  }
  .transition-all, .transition-transform {
    transition: none !important;
  }
}
</style>
