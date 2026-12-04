<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Fairy beauty salon Jinnah Garden Islamabad",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "garden, back side of society office, Fairy beauty Saloon, Jinnah, Jinnah Garden, Islamabad, Pakistan",
  complete_address: {
    street: "garden, back side of society office, Fairy beauty Saloon, Jinnah",
    borough: "Block A Jinnah Garden",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  latitude: 33.5691158,
  longitude: 73.1781204,
  phone: "+92 336 5524443",
  rating: 4.7,
  reviewCount: 153,
  reviewsPerRating: {
    "5": 135,
    "4": 5,
    "3": 3,
    "2": 1,
    "1": 9
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeUAQWVbLfvSULOnR55V9gcck48QqkkoDT2IF063tqg1PrtG7gyHjVj_reJgkK4WpYpFUGVXH3TbZ5wkoWrPZbHXvB9jrG3TpUR5zh2qoE_RjyQj433gTylT8VId0pXnjTSupUf=w1200-k-no",
  timezone: "Asia/Karachi",
  placeId: "ChIJi-f-BtXt3zgRDtrnnMYfQcI",
  mapsLink: "https://www.google.com/maps/place/Fairy+beauty+salon+Jinnah+Garden+Islamabad/data=!4m7!3m6!1s0x38dfedd506fee78b:0xc2411fc69ce7da0e!8m2!3d33.5691158!4d73.1781204!16s%2Fg%2F11h1r7xm_0!19sChIJi-f-BtXt3zgRDtrnnMYfQcI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  openHours: {
    Monday: ["11 AM–10 PM"],
    Tuesday: ["11 AM–10 PM"],
    Wednesday: ["11 AM–12 AM"],
    Thursday: ["12 AM–10 PM"],
    Friday: ["10 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["11:30 AM–10 PM"]
  },
  userReviews: [
    {
      id: "rev-1",
      name: "Marib Ali",
      profilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJVNP8ToivDEjg4naQHjOZBHvE7hMuSYwrhC_CSdBfXVQXNxA=s120-c-rp-mo-br100",
      rating: 5,
      text: "I am the kind of person who doesn’t get satisfied with her makeup that easily but Rida Api really has that magic and skill in her hands which Ma Sha Allah makes her an excellent makeup artist to trust for your big days. Apart from makeup, she is really polite and listens to what u want very calmly which is a great plus point. She’s my go-to person for my makeups and i loved my each and every look created by her. Staff is also very nice and cooperative. Highly highly recommended.",
      publishedAt: "October 2026"
    },
    {
      id: "rev-2",
      name: "Sumaira Janjua",
      profilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKrYIMWINGuMLNTu7ntn7U_zgoc1F40fW-a1ge3bDGo6Hp-5A=s120-c-rp-mo-br100",
      rating: 5,
      text: "Loved getting ready from here! Rida did such a beautiful job. She made sure everything was perfect, and I felt so comfortable throughout the process. Really happy with the overall experience. Highly recommended! ❤️",
      publishedAt: "November 2026"
    },
    {
      id: "rev-3",
      name: "Maria Aslam",
      profilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLTAP3vKzY7aBl7ql2j8TUKGAcmHc1a3Cv_GZwqT8PwljhfkA=s120-c-rp-mo-br100",
      rating: 5,
      text: "This is my third keratin treatment in the last 4 years, and I’m extremely satisfied with the results! ❤️✨\n\nRida Baji is very cooperative, professional, and always makes the experience wonderful. I’m really happy with the service and results. 💇‍♀️💖\n\nHighly recommended! I always recommend her to others. 🌸",
      publishedAt: "October 2026"
    },
    {
      id: "rev-4",
      name: "Hina",
      profilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIPDwoTsLkiYttYzlGGSGLT5VxczvwY2nn_wNPNX5RJVFEkow=s120-c-rp-mo-br100",
      rating: 5,
      text: "I cannot thank you enough for the absolutely beautiful makeup! You completely understood my vision and enhanced my features perfectly without making me look overdone. The makeup was flawless, looked incredible in photos, and felt so lightweight. I felt like the most confident version of myself. Highly recommended 👍❤️",
      publishedAt: "October 2026"
    },
    {
      id: "rev-5",
      name: "Khadija Arshad",
      profilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKnbyMIc6qkii_OeHokhS4MPZatdYGF_c9R1Ndk2wKRPYWqSg=s120-c-rp-mo-br100",
      rating: 5,
      text: "I had my bridal makeup from Rida and it turned out to be fantastic. She created a whole classic traditional look. I got married in July and makeup stayed more than eight hours. It was such a wonderful experience. Staff was good and friendly. It's highly recommended coz it's prices are reasonable and makeup artists are professional. It's 10/10.",
      publishedAt: "August 2026"
    }
  ]
}

// Brand color palette (Rose / Berry)
const brandStyle = {
  '--brand': '#be123c',
  '--brand-dark': '#881337',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

// Clean address display
const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.country === 'PK' ? 'Pakistan' : business.complete_address.country
  ].filter(Boolean)
  return parts.join(', ').replace(/\s*\|\s*/g, ' ')
})

const phoneDigits = computed(() => business.phone.replace(/[^\d+]/g, ''))

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.placeId}`
})

const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

// Client-side time detection for SSR safety
const currentDayName = ref<string | null>(null)
const imageErrorState = ref<Record<string, boolean>>({})

function handleImageError(id: string) {
  imageErrorState.value[id] = true
}

onMounted(() => {
  try {
    const day = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
    currentDayName.value = day
  } catch {
    currentDayName.value = null
  }
})

// Hours processing
const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const hoursList = computed(() => {
  return weekDays.map((day) => ({
    day,
    times: business.openHours[day as keyof typeof business.openHours] || ['Closed'],
    isToday: currentDayName.value === day
  }))
})

const todayHoursText = computed(() => {
  if (!currentDayName.value) return null
  const times = business.openHours[currentDayName.value as keyof typeof business.openHours]
  return times ? times.join(', ') : 'Closed'
})

// Review statistics calculation
const ratingDistribution = computed(() => {
  const total = business.reviewCount || 1
  return [5, 4, 3, 2, 1].map((stars) => {
    const count = business.reviewsPerRating[stars.toString() as keyof typeof business.reviewsPerRating] || 0
    const percent = Math.round((count / total) * 100)
    return { stars, count, percent }
  })
})

// Expanded reviews state
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Mobile navigation
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// SEO metadata
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Fairy Beauty Salon offers professional bridal & event makeup, keratin treatments, and hair styling in Block A Jinnah Garden, Islamabad. Rated ${business.rating} stars by ${business.reviewCount} clients.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Bridal makeup, party looks & keratin treatments in Block A Jinnah Garden, Islamabad. Highly rated salon with skilled beauty professionals.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in Islamabad`,
  twitterDescription: `Bridal makeup, party looks & keratin treatments in Block A Jinnah Garden, Islamabad.`
})

// Mandatory OG Image components
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.mapsLink,
    aggregateRating: {
      ratingValue: business.rating,
      reviewCount: business.reviewCount
    }
  })
])

// Offerings based on explicit reviews and categories
const salonOfferings = [
  {
    title: "Bridal & Traditional Makeup",
    description: "Long-lasting, photo-ready traditional and classic bridal looks customized for your special day. Clients highlight makeup staying flawless over 8 hours.",
    icon: "i-lucide-sparkles"
  },
  {
    title: "Keratin Hair Treatments",
    description: "Professional hair smoothing and revitalizing keratin treatments designed for long-term shine, softness, and manageable hair care.",
    icon: "i-lucide-scissors"
  },
  {
    title: "Event & Party Makeup",
    description: "Lightweight, feature-enhancing party makeup crafted with precision and personalized consultations for all your major celebrations.",
    icon: "i-lucide-star"
  }
]

// Supported highlights / why choose us snippets
const highlightsList = [
  {
    title: "Experienced Makeup Artistry",
    quote: "Rida Api really has that magic and skill in her hands... an excellent makeup artist to trust for your big days.",
    author: "Marib A."
  },
  {
    title: "Long-Lasting Bridal Looks",
    quote: "I got married in July and makeup stayed more than eight hours. It was such a wonderful experience.",
    author: "Khadija A."
  },
  {
    title: "Keratin & Hair Expertise",
    quote: "This is my third keratin treatment in the last 4 years, and I’m extremely satisfied with the results!",
    author: "Maria A."
  }
]
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
        <!-- Business Title -->
        <a href="#" class="flex items-center gap-2 text-stone-900 font-serif font-bold text-lg sm:text-xl tracking-tight hover:text-(--brand-ink) transition-colors duration-150">
          <UIcon name="i-lucide-sparkles" class="size-5 text-(--brand-ink) shrink-0" aria-hidden="true" />
          <span class="truncate">Fairy Beauty Salon</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors duration-150">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors duration-150">Services</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors duration-150">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors duration-150">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors duration-150">Hours</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors duration-150">Contact</a>
        </nav>

        <!-- Header Primary Action -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="`tel:${phoneDigits}`"
            class="inline-flex items-center justify-center gap-2 px-4 py-2 text-xs sm:text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors duration-150 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call to Book</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-sm text-stone-700 hover:text-stone-900 hover:bg-stone-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-stone-700" aria-label="Mobile Navigation">
          <a href="#about" class="px-2 py-1 rounded-sm hover:bg-stone-50 hover:text-(--brand-ink)" @click="closeMobileMenu">About</a>
          <a href="#services" class="px-2 py-1 rounded-sm hover:bg-stone-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Services</a>
          <a href="#why-us" class="px-2 py-1 rounded-sm hover:bg-stone-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Why Choose Us</a>
          <a href="#reviews" class="px-2 py-1 rounded-sm hover:bg-stone-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="px-2 py-1 rounded-sm hover:bg-stone-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Hours</a>
          <a href="#contact" class="px-2 py-1 rounded-sm hover:bg-stone-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Contact</a>
        </nav>
        <div class="pt-2 border-t border-stone-100 flex flex-col gap-2">
          <a
            :href="`tel:${phoneDigits}`"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors duration-150"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call +92 336 5524443</span>
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-medium text-stone-800 bg-stone-100 hover:bg-stone-200 rounded-sm transition-colors duration-150"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-white border-b border-stone-200 overflow-hidden py-12 sm:py-20 lg:py-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
            
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xs bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold tracking-wide">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" aria-hidden="true" />
                <span>{{ business.rating }} Stars on Google</span>
                <span class="text-stone-400">•</span>
                <span class="text-stone-700 font-normal">{{ business.reviewCount }} Reviews</span>
              </div>

              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-serif font-bold text-stone-900 tracking-tight leading-tight text-balance">
                Fairy Beauty Salon
              </h1>

              <p class="text-base sm:text-lg text-stone-600 leading-relaxed text-pretty max-w-2xl">
                Premier beauty salon in Block A Jinnah Garden, Islamabad. Specializing in long-lasting bridal & event makeup, keratin hair treatments, and personalized beauty care by skilled professionals.
              </p>

              <!-- Hero Actions -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 pt-2">
                <a
                  :href="`tel:${phoneDigits}`"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-sm transition-colors duration-150 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  <span>Call +92 336 5524443</span>
                </a>
                
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-medium text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-200 rounded-sm transition-colors duration-150 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-stone-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-stone-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Location Note & Today Hours snippet -->
              <div class="pt-4 flex flex-wrap items-center gap-y-2 gap-x-6 text-xs sm:text-sm text-stone-500 border-t border-stone-100">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                  <span>Block A Jinnah Garden, Islamabad</span>
                </div>
                <div v-if="todayHoursText" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                  <span>Today: <strong class="font-medium text-stone-800">{{ todayHoursText }}</strong></span>
                </div>
              </div>
            </div>

            <!-- Hero Image Framing -->
            <div class="lg:col-span-5 relative">
              <div v-if="!imageErrorState['hero']" class="relative mx-auto max-w-md lg:max-w-none rounded-sm overflow-hidden border border-stone-200 bg-stone-100 shadow-md">
                <img
                  :src="business.thumbnail"
                  alt="Fairy Beauty Salon – Beauty salon in Islamabad"
                  width="408"
                  height="539"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 lg:h-[420px] object-cover object-center"
                  @error="handleImageError('hero')"
                />
                <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-sm pointer-events-none"></div>
              </div>

              <!-- Fallback card if image fails -->
              <div v-else class="mx-auto max-w-md lg:max-w-none rounded-sm border border-stone-200 bg-(--brand-soft) p-8 text-center space-y-4">
                <UIcon name="i-lucide-sparkles" class="size-12 text-(--brand-ink) mx-auto" aria-hidden="true" />
                <h2 class="text-xl font-serif font-bold text-stone-900">Fairy Beauty Salon</h2>
                <p class="text-sm text-stone-600">Personalized bridal makeup & salon care in Jinnah Garden, Islamabad.</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-100 border-b border-stone-200 py-6">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4 sm:gap-6 text-center">
            
            <div class="bg-white p-4 rounded-sm border border-stone-200/80 shadow-xs">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900 font-serif">4.7 / 5</div>
              <div class="text-xs sm:text-sm text-stone-500 mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" aria-hidden="true" />
                <span>153 Google Reviews</span>
              </div>
            </div>

            <div class="bg-white p-4 rounded-sm border border-stone-200/80 shadow-xs">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900 font-serif">8+ Hours</div>
              <div class="text-xs sm:text-sm text-stone-500 mt-1">Bridal Makeup Wear Time</div>
            </div>

            <div class="bg-white p-4 rounded-sm border border-stone-200/80 shadow-xs">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900 font-serif">Keratin</div>
              <div class="text-xs sm:text-sm text-stone-500 mt-1">Hair Treatment Specialist</div>
            </div>

            <div class="bg-white p-4 rounded-sm border border-stone-200/80 shadow-xs">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900 font-serif">Islamabad</div>
              <div class="text-xs sm:text-sm text-stone-500 mt-1">Jinnah Garden, Block A</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-20 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">About Our Salon</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">Dedicated Beauty Artistry in Jinnah Garden</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-10 items-center">
            <div class="space-y-4 text-stone-600 leading-relaxed">
              <p>
                Fairy Beauty Salon is located in Block A, Jinnah Garden, Islamabad (situated conveniently at the back side of the society office). We provide personalized beauty services tailored to each client's unique style and vision.
              </p>
              <p>
                Clients frequently commend our salon for creating classic traditional bridal looks, lightweight photo-ready makeup, and professional keratin hair smoothing treatments.
              </p>
              <p>
                Our staff is recognized by visitors for being attentive, cooperative, and creating a calm, comfortable environment for every client during their appointments.
              </p>

              <div class="pt-2">
                <h3 class="text-sm font-semibold text-stone-900 uppercase tracking-wider mb-3">Highlighted Features</h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm text-stone-700">
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                    <span>Bridal Makeup Consultations</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                    <span>Keratin Hair Treatments</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                    <span>Lightweight Event Makeup</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                    <span>Cooperative & Polite Staff</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="bg-stone-50 border border-stone-200 p-8 rounded-sm space-y-6">
              <h3 class="text-xl font-serif font-bold text-stone-900 border-b border-stone-200 pb-3">Visit Details</h3>
              
              <div class="space-y-4 text-sm text-stone-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="font-medium text-stone-900 block">Address</span>
                    <span>{{ formattedAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="font-medium text-stone-900 block">Phone Appointments</span>
                    <a :href="`tel:${phoneDigits}`" class="text-(--brand-ink) font-medium hover:underline">{{ business.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="font-medium text-stone-900 block">Weekly Hours</span>
                    <span>Open 7 days a week (10 AM / 11 AM to 10 PM)</span>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="`tel:${phoneDigits}`"
                  class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm transition-colors duration-150"
                >
                  <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
                  <span>Call to Schedule Appointment</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 sm:py-20 bg-stone-50 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Our Offerings</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">Beauty & Styling Services</p>
            <p class="text-stone-600 text-sm sm:text-base">Customized makeup and hair care services tailored to your upcoming events and personal style.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6 lg:gap-8">
            <div
              v-for="(service, idx) in salonOfferings"
              :key="idx"
              class="bg-white p-8 rounded-sm border border-stone-200 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-stone-900">{{ service.title }}</h3>
                <p class="text-sm text-stone-600 leading-relaxed">{{ service.description }}</p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-100">
                <a
                  :href="`tel:${phoneDigits}`"
                  class="inline-flex items-center gap-1.5 text-xs font-semibold text-(--brand-ink) hover:text-(--brand-dark) transition-colors"
                >
                  <span>Inquire for details</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 sm:py-20 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Client Feedback</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">Why Clients Trust Fairy Beauty Salon</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="(item, idx) in highlightsList"
              :key="idx"
              class="bg-stone-50 p-6 rounded-sm border border-stone-200 flex flex-col justify-between"
            >
              <div class="space-y-3">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" aria-hidden="true" />
                </div>
                <h3 class="text-lg font-serif font-bold text-stone-900">{{ item.title }}</h3>
                <blockquote class="text-sm text-stone-600 italic leading-relaxed">
                  "{{ item.quote }}"
                </blockquote>
              </div>
              <div class="pt-4 mt-4 border-t border-stone-200 text-xs font-medium text-stone-500 text-right">
                — Review by {{ item.author }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 sm:py-20 bg-stone-50 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Selected Google Reviews</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">Client Ratings & Experience</p>
          </div>

          <!-- Rating Breakdown Card -->
          <div class="bg-white p-6 sm:p-8 rounded-sm border border-stone-200 mb-12">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
              
              <!-- Overall Score -->
              <div class="lg:col-span-4 text-center lg:border-r border-stone-200 lg:pr-8">
                <div class="text-5xl sm:text-6xl font-serif font-bold text-stone-900">{{ business.rating }}</div>
                <div class="flex items-center justify-center gap-1 text-amber-500 my-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" aria-hidden="true" />
                </div>
                <p class="text-sm text-stone-600">Based on {{ business.reviewCount }} verified Google reviews</p>
              </div>

              <!-- Rating Bars -->
              <div class="lg:col-span-8 space-y-2">
                <div v-for="row in ratingDistribution" :key="row.stars" class="flex items-center gap-3 text-xs sm:text-sm">
                  <span class="w-12 text-stone-700 font-medium shrink-0 flex items-center gap-1">
                    <span>{{ row.stars }}</span>
                    <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" aria-hidden="true" />
                  </span>
                  
                  <div class="grow h-3 bg-stone-100 rounded-xs overflow-hidden border border-stone-200">
                    <div
                      class="h-full bg-amber-400 rounded-xs transition-all duration-300"
                      :style="{ width: `${row.percent}%` }"
                    ></div>
                  </div>
                  
                  <span class="w-10 text-right text-stone-500 shrink-0 font-mono text-xs">{{ row.count }}</span>
                </div>
              </div>

            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="rev in business.userReviews"
              :key="rev.id"
              class="bg-white p-6 sm:p-7 rounded-sm border border-stone-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- User Profile Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.profilePicture && !imageErrorState[rev.id]"
                      :src="rev.profilePicture"
                      :alt="`${rev.name}'s profile picture`"
                      width="40"
                      height="40"
                      decoding="async"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover border border-stone-200"
                      @error="handleImageError(rev.id)"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold flex items-center justify-center text-sm border border-rose-200">
                      {{ rev.name.charAt(0) }}
                    </div>
                    
                    <div>
                      <h3 class="text-sm font-semibold text-stone-900">{{ rev.name }}</h3>
                      <p class="text-xs text-stone-400">{{ rev.publishedAt }}</p>
                    </div>
                  </div>

                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" aria-hidden="true" />
                  </div>
                </div>

                <!-- Review Text with Expand/Collapse -->
                <div class="text-sm text-stone-700 leading-relaxed whitespace-pre-line">
                  <p :class="!expandedReviews[rev.id] && rev.text.length > 220 ? 'line-clamp-4' : ''">
                    {{ rev.text }}
                  </p>
                  
                  <button
                    v-if="rev.text.length > 220"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <div class="pt-3 border-t border-stone-100 flex items-center justify-between text-xs text-stone-400">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check" class="size-4 text-emerald-600" aria-hidden="true" />
              </div>
            </div>
          </div>

          <!-- Google Maps Review Link -->
          <div class="text-center pt-8">
            <a
              :href="business.mapsLink"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-5 py-2.5 text-sm font-medium text-stone-700 bg-white border border-stone-300 hover:bg-stone-50 rounded-sm shadow-xs transition-colors"
            >
              <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" aria-hidden="true" />
              <span>Read all 153 reviews on Google Maps</span>
              <UIcon name="i-lucide-arrow-right" class="size-4 text-stone-400" aria-hidden="true" />
            </a>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-20 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <div class="text-center space-y-4 mb-10">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Business Schedule</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">Opening Hours</p>
          </div>

          <div class="bg-stone-50 border border-stone-200 rounded-sm overflow-hidden shadow-xs">
            <div class="divide-y divide-stone-200">
              <div
                v-for="item in hoursList"
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm sm:text-base transition-colors duration-150"
                :class="item.isToday ? 'bg-(--brand-soft) font-semibold text-(--brand-ink)' : 'text-stone-800'"
              >
                <div class="flex items-center gap-2">
                  <span class="w-28 font-medium">{{ item.day }}</span>
                  <UBadge v-if="item.isToday" color="neutral" variant="subtle" size="xs">Today</UBadge>
                </div>
                
                <div class="font-mono text-xs sm:text-sm text-right">
                  <span v-for="(time, idx) in item.times" :key="idx" class="block">
                    {{ time }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="contact" class="py-16 sm:py-20 bg-stone-50 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Find Us</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">Visit Fairy Beauty Salon</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address & Contact Info -->
            <div class="lg:col-span-5 bg-white p-8 rounded-sm border border-stone-200 space-y-6">
              <div>
                <h3 class="text-lg font-serif font-bold text-stone-900 mb-2">Location & Address</h3>
                <p class="text-sm text-stone-600 leading-relaxed">{{ formattedAddress }}</p>
              </div>

              <div class="pt-4 border-t border-stone-100 space-y-4">
                <div class="flex items-start gap-3 text-sm">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="text-xs text-stone-400 block uppercase font-semibold">Phone</span>
                    <a :href="`tel:${phoneDigits}`" class="text-stone-900 font-medium hover:text-(--brand-ink)">{{ business.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3 text-sm">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="text-xs text-stone-400 block uppercase font-semibold">Area</span>
                    <span class="text-stone-900 font-medium">Block A Jinnah Garden, Islamabad</span>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors duration-150"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>

                <a
                  :href="`tel:${phoneDigits}`"
                  class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 text-sm font-medium text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-200 rounded-sm transition-colors duration-150"
                >
                  <UIcon name="i-lucide-phone" class="size-4 text-stone-600" aria-hidden="true" />
                  <span>Call +92 336 5524443</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-white p-2 rounded-sm border border-stone-200 shadow-xs h-[380px] lg:h-[440px] relative overflow-hidden">
              <iframe
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Map showing location of Fairy Beauty Salon Jinnah Garden Islamabad"
                class="w-full h-full rounded-xs"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-300 py-12 border-t border-stone-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 mb-8 pb-8 border-b border-stone-800">
          
          <div class="md:col-span-5 space-y-3">
            <div class="flex items-center gap-2 text-white font-serif font-bold text-xl">
              <UIcon name="i-lucide-sparkles" class="size-5 text-rose-400" aria-hidden="true" />
              <span>Fairy Beauty Salon</span>
            </div>
            <p class="text-xs sm:text-sm text-stone-400 leading-relaxed max-w-sm">
              Professional bridal & event makeup, keratin treatments, and hair styling in Block A Jinnah Garden, Islamabad, Pakistan.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2 text-xs sm:text-sm">
            <div class="text-white font-semibold mb-2 uppercase tracking-wider">Quick Links</div>
            <ul class="space-y-1.5 text-stone-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Salon</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-2 text-xs sm:text-sm">
            <div class="text-white font-semibold mb-2 uppercase tracking-wider">Contact Info</div>
            <p class="text-stone-400">{{ formattedAddress }}</p>
            <p class="pt-1">
              <a :href="`tel:${phoneDigits}`" class="text-white font-medium hover:underline">{{ business.phone }}</a>
            </p>
            <div class="pt-2">
              <a
                :href="business.mapsLink"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 text-xs text-rose-400 hover:text-rose-300"
              >
                <span>View on Google Maps</span>
                <UIcon name="i-lucide-arrow-right" class="size-3" aria-hidden="true" />
              </a>
            </div>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ new Date().getFullYear() }} Fairy Beauty Salon. All rights reserved.</p>
          <p class="text-stone-600">Jinnah Garden, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
