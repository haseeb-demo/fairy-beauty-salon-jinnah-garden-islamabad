<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * FAIRY BEAUTY SALON JINNAH GARDEN ISLAMABAD
 * 
 * A premium landing page for a high-rated beauty salon in Islamabad.
 * Focused on conversion, trust signals from reviews, and clear contact paths.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

// Helper: Clean string normalization
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (res.toLowerCase() === 'n/a' || !res) ? '' : res
}

// Helper: Safe array access
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

// 2. SEO & Metadata
const businessTitle = computed(() => clean(b.value?.title) || 'Fairy Beauty Salon')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Islamabad')
const seoDescription = computed(() => {
  const rating = b.value?.review_rating ? `${b.value.review_rating}/5 stars` : ''
  const reviews = b.value?.review_count ? `from ${b.value.review_count} reviews` : ''
  return `Professional beauty services at Fairy Beauty Salon in Jinnah Garden, ${city.value}. Expert makeup, keratin treatments, and bridal styling rated ${rating} ${reviews}.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessTitle.value} | Beauty Salon in ${city.value}`,
  description: seoDescription.value,
  ogTitle: businessTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// 3. Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: clean(b.value?.complete_address?.city),
      addressCountry: clean(b.value?.complete_address?.country) || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude,
    },
    telephone: clean(b.value?.phone),
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined,
    image: b.value?.thumbnail
  })
])

// 4. UI State & Navigation
const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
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

const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// 5. Computed Business Logic
const services = [
  { 
    id: 'makeup',
    name: 'Bridal & Party Makeup', 
    description: 'Expert makeup artistry by Rida Baji, specializing in classic traditional looks that stay flawless for 8+ hours.',
    icon: 'i-lucide-sparkles'
  },
  { 
    id: 'hair',
    name: 'Keratin Treatments', 
    description: 'Professional hair smoothing and keratin treatments highly recommended by our regular clients for lasting results.',
    icon: 'i-lucide-scissors'
  },
  { 
    id: 'styling',
    name: 'Personal Styling', 
    description: 'Polite and personalized service where we listen to your vision and enhance your natural features perfectly.',
    icon: 'i-lucide-user'
  }
]

const reviews = computed(() => {
  const list = safeArr<any>(b.value?.user_reviews)
  return list.slice(0, 6).filter(r => clean(r.Description) || clean(r.text_original))
})

const formattedHours = computed(() => {
  const hours = b.value?.open_hours
  if (!hours || typeof hours !== 'object') return []
  return Object.entries(hours).map(([day, times]) => ({
    day,
    time: Array.isArray(times) ? times[0] : 'Closed'
  }))
})

// 6. Contact Form Submission
const handleFormSubmit = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = clean(b.value?.phone) ? 'Support Team' : businessTitle.value
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  // Use phone as fallback if email is missing in data (Pakistan context often uses phone)
  const mailTo = `mailto:fairybeautysalon@example.com?subject=${subject}&body=${body}`
  
  window.location.href = mailTo
  formStatus.value = 'success'
}

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_LESS&q=${lat},${lng}`
  }
  return ''
})

const directionsUrl = computed(() => {
  const addr = b.value?.address
  if (addr) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  return b.value?.link || '#'
})

const phoneLink = computed(() => {
  const p = clean(b.value?.phone)
  return p ? `tel:${p.replace(/\s+/g, '')}` : null
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-pink-100 selection:text-pink-900"
    style="
      --brand: #db2777; 
      --brand-dark: #be185d; 
      --brand-soft: #fdf2f8; 
      --brand-ink: #9d174d;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-white px-4 py-2 shadow-lg z-50 rounded-md border border-pink-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
            <span class="size-8 bg-linear-to-br from-pink-500 to-pink-600 rounded-lg flex items-center justify-center text-white">
              <UIcon name="i-lucide-sparkles" class="size-5" />
            </span>
            <span class="hidden sm:inline">Fairy Beauty</span>
            <span class="sm:hidden">Fairy</span>
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton 
            v-if="phoneLink"
            :to="phoneLink"
            color="pink"
            variant="solid"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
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
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              @click="isMobileMenuOpen = false"
              class="block px-3 py-4 text-base font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-pink-50 rounded-md"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 px-3">
              <UButton 
                v-if="phoneLink"
                :to="phoneLink"
                block
                color="pink"
                size="lg"
                class="bg-(--brand) text-white"
              >
                Call +92 336 5524443
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-16 sm:pt-20 sm:pb-24 lg:pt-32 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col lg:flex-row items-center gap-12">
          <div class="flex-1 text-center lg:text-left">
            <UBadge variant="soft" color="pink" class="mb-6 rounded-full px-4 py-1 text-sm font-semibold text-(--brand-ink) bg-(--brand-soft)">
              Expert Beauty Services in Jinnah Garden
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
              Expert Makeup & <span class="text-(--brand-ink)">Keratin Styling</span> by Rida
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 mb-10 max-w-2xl mx-auto lg:mx-0 text-pretty">
              Discover the magic of professional artistry. Whether it's your big day or a hair transformation, 
              we provide flawless results that enhance your natural features.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton 
                v-if="phoneLink"
                :to="phoneLink"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-full px-10 py-4 shadow-lg shadow-pink-200 transition-all hover:-translate-y-0.5"
              >
                Book Your Appointment
              </UButton>
              <UButton 
                href="#services"
                variant="ghost"
                size="xl"
                class="text-slate-700 hover:text-(--brand-ink) font-semibold"
              >
                Our Services
              </UButton>
            </div>
            
            <div class="mt-10 flex items-center justify-center lg:justify-start gap-6">
              <div v-if="b?.review_rating" class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                </div>
                <span class="text-slate-900 font-bold">{{ b.review_rating }}</span>
                <span class="text-slate-500 text-sm">({{ b.review_count }} Reviews)</span>
              </div>
            </div>
          </div>

          <div class="flex-1 relative">
            <div class="aspect-4/5 sm:aspect-square relative z-10 overflow-hidden rounded-3xl shadow-2xl rotate-2">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail" 
                :alt="businessTitle"
                class="w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              />
              <div v-else class="w-full h-full bg-pink-50 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-20 text-pink-200" />
              </div>
            </div>
            <!-- Decorative Elements -->
            <div class="absolute -top-6 -right-6 size-32 bg-pink-100 rounded-full blur-3xl opacity-60"></div>
            <div class="absolute -bottom-10 -left-10 size-48 bg-pink-200 rounded-full blur-3xl opacity-40"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-8 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <div class="text-2xl font-bold text-slate-900">4.7/5</div>
              <div class="text-sm text-slate-500">Customer Rating</div>
            </div>
            <div>
              <div class="text-2xl font-bold text-slate-900">150+</div>
              <div class="text-sm text-slate-500">Happy Clients</div>
            </div>
            <div>
              <div class="text-2xl font-bold text-slate-900">Expert</div>
              <div class="text-sm text-slate-500">Makeup Artist</div>
            </div>
            <div>
              <div class="text-2xl font-bold text-slate-900">Premium</div>
              <div class="text-sm text-slate-500">Keratin Care</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">Our Specialty Services</h2>
            <p class="text-lg text-slate-600">
              We offer a range of professional beauty treatments tailored to make you feel confident and radiant.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="svc in services" :key="svc.id" class="group p-8 bg-white border border-slate-100 rounded-3xl hover:shadow-xl hover:shadow-pink-50 transition-all duration-300">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="svc.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ svc.name }}</h3>
              <p class="text-slate-600 leading-relaxed">
                {{ svc.description }}
              </p>
            </div>
          </div>
          
          <div class="mt-16 p-8 bg-pink-50 rounded-3xl flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="flex items-center gap-4">
              <div class="size-12 bg-white rounded-full flex items-center justify-center text-pink-500 shadow-sm">
                <UIcon name="i-lucide-info" class="size-6" />
              </div>
              <p class="text-pink-900 font-medium">Have a specific look in mind? We listen calmly to your vision to create perfection.</p>
            </div>
            <UButton 
              v-if="phoneLink"
              :to="phoneLink"
              class="bg-white text-pink-600 font-bold rounded-full px-6 hover:bg-pink-100 border border-pink-100"
            >
              Discuss Your Look
            </UButton>
          </div>
        </div>
      </section>

      <!-- About / Trust Section -->
      <section class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 items-center gap-16">
            <div>
              <h2 class="text-3xl sm:text-4xl font-extrabold mb-6 leading-tight">
                Meet the Expertise Behind <br/>
                <span class="text-pink-400">Fairy Beauty Salon</span>
              </h2>
              <div class="space-y-6 text-slate-300 text-lg leading-relaxed">
                <p>
                  Led by <strong class="text-white">Rida Baji</strong>, our salon is built on a foundation of professional skill and genuine care. Rida is widely recognized in Islamabad for her "magic hands" when it comes to makeup artistry and complex hair treatments.
                </p>
                <p>
                  Our regular clients return for our polite, calm listening and our ability to translate your desires into a classic, traditional, or modern masterpiece. From bridal styling to our signature keratin treatments, every service is delivered with 10/10 professionalism.
                </p>
              </div>
              <div class="mt-10 flex flex-wrap gap-4">
                <div class="px-4 py-2 bg-slate-800 rounded-full text-sm font-medium border border-slate-700">Polite Staff</div>
                <div class="px-4 py-2 bg-slate-800 rounded-full text-sm font-medium border border-slate-700">Skilled Artists</div>
                <div class="px-4 py-2 bg-slate-800 rounded-full text-sm font-medium border border-slate-700">Cooperative Team</div>
                <div class="px-4 py-2 bg-slate-800 rounded-full text-sm font-medium border border-slate-700">Reasonable Prices</div>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-video bg-slate-800 rounded-3xl overflow-hidden shadow-2xl relative group">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  alt="Salon interior or work"
                  class="w-full h-full object-cover opacity-70 group-hover:opacity-100 transition-opacity"
                  loading="lazy"
                />
                <div v-else class="w-full h-full flex items-center justify-center">
                  <UIcon name="i-lucide-camera" class="size-16 text-slate-700" />
                </div>
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/80 to-transparent"></div>
                <div class="absolute bottom-6 left-6 flex items-center gap-3">
                  <div class="size-12 bg-pink-500 rounded-full flex items-center justify-center text-white font-bold shadow-lg">
                    R
                  </div>
                  <div>
                    <div class="font-bold text-white">Rida Baji</div>
                    <div class="text-xs text-slate-400">Lead Makeup Artist</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <!-- Abstract BG Decoration -->
        <div class="absolute top-0 right-0 w-1/3 h-full bg-pink-500/5 -skew-x-12 transform translate-x-1/2"></div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">What Our Clients Say</h2>
              <p class="text-lg text-slate-600">
                Join 150+ satisfied clients who trust Fairy Beauty Salon for their most important days.
              </p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 px-6 py-3 rounded-2xl border border-slate-100">
              <div class="text-3xl font-black text-slate-900">4.7</div>
              <div class="flex flex-col">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
                </div>
                <span class="text-xs text-slate-500 font-medium">Average Rating</span>
              </div>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" class="p-8 bg-slate-50 rounded-3xl border border-transparent hover:border-pink-100 hover:bg-white hover:shadow-xl transition-all">
              <div class="flex items-center gap-3 mb-6">
                <img 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  class="size-12 rounded-full object-cover border-2 border-white shadow-sm"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="size-12 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center font-bold">
                  {{ review.Name ? review.Name.charAt(0) : 'U' }}
                </div>
                <div>
                  <div class="font-bold text-slate-900 text-sm">{{ review.Name || 'Verified Client' }}</div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic">
                "{{ clean(review.text_original || review.Description) }}"
              </p>
              <div v-if="review.When" class="mt-6 text-xs text-slate-400 font-medium">
                {{ review.When }}
              </div>
            </div>
          </div>
          
          <div v-if="b?.link" class="mt-12 text-center">
            <UButton 
              :to="b.link" 
              target="_blank" 
              variant="link" 
              icon="i-lucide-external-link"
              class="text-slate-500 hover:text-(--brand-ink)"
            >
              Read all reviews on Google Maps
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12">
            <!-- Opening Hours -->
            <div class="bg-white p-8 sm:p-12 rounded-3xl shadow-sm border border-slate-100">
              <h2 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-pink-500" />
                Opening Hours
              </h2>
              <ul class="space-y-4">
                <li 
                  v-for="h in formattedHours" 
                  :key="h.day"
                  class="flex items-center justify-between py-2 border-b border-slate-50 last:border-0"
                  :class="{'bg-pink-50 -mx-4 px-4 rounded-lg font-bold text-pink-700': today === h.day}"
                >
                  <span class="text-slate-700" :class="{'text-pink-900': today === h.day}">{{ h.day }}</span>
                  <span class="text-slate-900">{{ h.time }}</span>
                </li>
              </ul>
              <div v-if="b?.timezone" class="mt-8 text-xs text-slate-400">
                Timezone: {{ b.timezone }}
              </div>
            </div>

            <!-- Address & Contact Info -->
            <div class="flex flex-col justify-center">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-6">Visit Our Salon</h2>
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-pink-500 shadow-sm shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Location</h3>
                    <p class="text-slate-600 mt-1 leading-relaxed">
                      {{ clean(b?.address) || 'Jinnah Garden, Islamabad, Pakistan' }}
                    </p>
                    <a 
                      v-if="directionsUrl" 
                      :href="directionsUrl" 
                      target="_blank" 
                      class="mt-3 inline-flex items-center text-pink-600 font-bold hover:underline gap-1"
                    >
                      Get Directions
                      <UIcon name="i-lucide-arrow-up-right" class="size-4" />
                    </a>
                  </div>
                </div>

                <div v-if="clean(b?.phone)" class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-pink-500 shadow-sm shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <p class="text-slate-600 mt-1">{{ b.phone }}</p>
                    <a :href="`tel:${b.phone}`" class="mt-3 inline-block text-pink-600 font-bold hover:underline">
                      Call Now
                    </a>
                  </div>
                </div>

                <!-- Simple Map Fallback/Embed Placeholder -->
                <div class="mt-8 aspect-video w-full rounded-3xl bg-slate-200 overflow-hidden relative shadow-inner">
                  <div class="absolute inset-0 flex items-center justify-center text-center p-8">
                    <div class="space-y-4">
                      <UIcon name="i-lucide-map" class="size-12 text-slate-400 mx-auto" />
                      <p class="text-slate-500 font-medium">Jinnah Garden, Block A, Islamabad</p>
                      <UButton 
                        v-if="directionsUrl" 
                        :href="directionsUrl" 
                        target="_blank" 
                        color="white"
                        class="shadow-sm"
                      >
                        View Large Map
                      </UButton>
                    </div>
                  </div>
                  <!-- Only show if we had an actual API Key, but per instructions we omit iframes that require keys -->
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6">Send an Enquiry</h2>
              <p class="text-lg text-slate-600 mb-8">
                Ready to book your transformation? Send us a message and we'll get your appointment ready in your email application.
              </p>

              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name" 
                      v-model="contactForm.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-pink-500 focus:border-transparent outline-hidden transition-all"
                      placeholder="Your name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="contactForm.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-pink-500 focus:border-transparent outline-hidden transition-all"
                      placeholder="email@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="contactForm.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-pink-500 focus:border-transparent outline-hidden transition-all"
                    placeholder="+92..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-pink-500 focus:border-transparent outline-hidden transition-all resize-none"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div>
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl py-4"
                  >
                    Send Message via Email
                  </UButton>
                  <p class="mt-3 text-xs text-slate-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl flex items-center gap-3 text-green-800" aria-live="polite">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <p class="text-sm font-medium">Your email application should have opened. If not, contact us directly at +92 336 5524443.</p>
                  </div>
                </Transition>
              </form>
            </div>

            <div class="bg-pink-600 rounded-3xl p-8 sm:p-12 text-white relative overflow-hidden">
              <div class="relative z-10">
                <h3 class="text-2xl font-bold mb-8">Quick Contact</h3>
                <div class="space-y-10">
                  <div class="flex gap-6">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center text-white shrink-0">
                      <UIcon name="i-lucide-instagram" class="size-7" />
                    </div>
                    <div>
                      <h4 class="font-bold">Follow Our Work</h4>
                      <p class="text-pink-100 mt-1">See our latest bridal transformations and styles.</p>
                    </div>
                  </div>
                  <div class="flex gap-6">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center text-white shrink-0">
                      <UIcon name="i-lucide-sparkles" class="size-7" />
                    </div>
                    <div>
                      <h4 class="font-bold">Special Occasions</h4>
                      <p class="text-pink-100 mt-1">Book early for wedding seasons to secure your spot with Rida.</p>
                    </div>
                  </div>
                  <div class="flex gap-6">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center text-white shrink-0">
                      <UIcon name="i-lucide-check-check" class="size-7" />
                    </div>
                    <div>
                      <h4 class="font-bold">10/10 Service</h4>
                      <p class="text-pink-100 mt-1">Experience why clients rate our professionalism as perfect.</p>
                    </div>
                  </div>
                </div>

                <div class="mt-16 pt-10 border-t border-white/10">
                  <p class="text-pink-200 text-sm mb-4">Located at:</p>
                  <p class="text-xl font-bold italic">
                    "garden, back side of society office, Fairy beauty Saloon, Jinnah Garden, Islamabad"
                  </p>
                </div>
              </div>
              <!-- Decorative circles -->
              <div class="absolute -bottom-24 -right-24 size-64 bg-white/10 rounded-full blur-3xl"></div>
              <div class="absolute -top-12 -left-12 size-48 bg-pink-400/20 rounded-full blur-2xl"></div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 pt-20 pb-12 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2 lg:col-span-1">
            <a href="#" class="text-2xl font-bold text-white tracking-tight flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-sparkles" class="text-pink-500" />
              Fairy Beauty
            </a>
            <p class="text-sm leading-relaxed max-w-xs mb-6">
              Premier beauty salon in Islamabad specializing in artistic makeup and keratin hair care. 
              Led by expert artist Rida.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-pink-400 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Services</h4>
            <ul class="space-y-4 text-sm">
              <li>Bridal Makeup</li>
              <li>Party Styling</li>
              <li>Keratin Hair Care</li>
              <li>Classic Traditional Look</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-pink-500" />
                {{ b.phone }}
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-pink-500 shrink-0 mt-0.5" />
                <span>{{ clean(b?.address) || 'Jinnah Garden, Islamabad' }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-xs">
            &copy; {{ new Date().getFullYear() }} Fairy Beauty Salon Jinnah Garden Islamabad. All rights reserved.
          </p>
          <div class="flex items-center gap-6 text-xs">
            <span v-if="b?.plus_code" class="flex items-center gap-1">
              <UIcon name="i-lucide-navigation" class="size-3" />
              {{ b.plus_code }}
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-lg border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-8px_20px_-8px_rgba(0,0,0,0.1)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton 
          v-if="phoneLink"
          :to="phoneLink"
          color="pink"
          size="lg"
          icon="i-lucide-phone"
          class="bg-(--brand) text-white font-bold rounded-xl"
        >
          Call
        </UButton>
        <UButton 
          v-if="directionsUrl"
          :href="directionsUrl"
          target="_blank"
          color="slate"
          variant="outline"
          size="lg"
          icon="i-lucide-map-pin"
          class="font-bold rounded-xl border-slate-200"
        >
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom overrides for smooth experience */
:root {
  --brand: #db2777;
  --brand-dark: #be185d;
  --brand-soft: #fdf2f8;
  --brand-ink: #9d174d;
}

body {
  margin: 0;
  padding: 0;
  -webkit-font-smoothing: antialiased;
}

.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
