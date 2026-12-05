<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 73.1781204,
  input_id: "f56852cd-755a-4a92-a0e5-cb24dab882d4",
  link: "https://www.google.com/maps/place/Fairy+beauty+salon+Jinnah+Garden+Islamabad/data=!4m7!3m6!1s0x38dfedd506fee78b:0xc2411fc69ce7da0e!8m2!3d33.5691158!4d73.1781204!16s%2Fg%2F11h1r7xm_0!19sChIJi-f-BtXt3zgRDtrnnMYfQcI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "13997504054740638222",
  title: "Fairy beauty salon Jinnah Garden Islamabad",
  categories: ["Beauty salon"],
  category: "Beauty salon",
  address: "garden, back side of society office, Fairy beauty Saloon, Jinnah, Jinnah Garden, Islamabad, Pakistan",
  open_hours: {
    Friday: ["10 AM–10 PM"],
    Monday: ["11 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["11:30 AM–10 PM"],
    Thursday: ["12 AM–10 PM"],
    Tuesday: ["11 AM–10 PM"],
    Wednesday: ["11 AM–12 AM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 336 5524443",
  plus_code: "H59H+J6 Islamabad, Pakistan",
  review_count: 153,
  review_rating: 4.7,
  reviews_per_rating: { "1": 9, "2": 1, "3": 3, "4": 5, "5": 135 },
  latitude: 33.5691158,
  longtitude: 73.1781204,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeUAQWVbLfvSULOnR55V9gcck48QqkkoDT2IF063tqg1PrtG7gyHjVj_reJgkK4WpYpFUGVXH3TbZ5wkoWrPZbHXvB9jrG3TpUR5zh2qoE_RjyQj433gTylT8VId0pXnjTSupUf=w408-h539-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38dfedd506fee78b:0xc2411fc69ce7da0e",
  street_view_url: "",
  place_id: "ChIJi-f-BtXt3zgRDtrnnMYfQcI",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: {
    id: "118399526502268635895",
    name: "Fairy beauty salon Jinnah Garden Islamabad (Owner)",
    link: "https://www.google.com/maps/contrib/118399526502268635895"
  },
  complete_address: {
    borough: "Block A Jinnah Garden",
    street: "garden, back side of society office, Fairy beauty Saloon, Jinnah",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Marib Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJVNP8ToivDEjg4naQHjOZBHvE7hMuSYwrhC_CSdBfXVQXNxA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am the kind of person who doesn’t get satisfied with her makeup that easily but Rida Api really has that magic and skill in her hands which Ma Sha Allah makes her an excellent makeup artist to trust for your big days. Apart from makeup, she is really polite and listens to what u want very calmly which is a great plus point. She’s my go-to person for my makeups and i loved my each and every look created by her. Staff is also very nice and cooperative. Highly highly recommended.",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21scFJucGFSazlwWlVaRmRtdEhibXgzY2pKQ2FrRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/111025331478788859914/reviews?hl=en-US",
      language: "en",
      published_at: "2026-10-26T16:12:59.565936Z"
    },
    {
      Name: "Sumaira Janjua",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKrYIMWINGuMLNTu7ntn7U_zgoc1F40fW-a1ge3bDGo6Hp-5A=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Loved getting ready from here! Rida did such a beautiful job. She made sure everything was perfect, and I felt so comfortable throughout the process. Really happy with the overall experience. Highly recommended! ❤️",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25GbGNFeHZNVGc1ZUdocFRISnlOMFpuUjNaMVlXYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/100594052251621380508/reviews?hl=en-US",
      language: "en",
      published_at: "2026-11-02T17:54:30.033213Z"
    },
    {
      Name: "Maria Aslam",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLTAP3vKzY7aBl7ql2j8TUKGAcmHc1a3Cv_GZwqT8PwljhfkA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "This is my third keratin treatment in the last 4 years, and I’m extremely satisfied with the results! ❤️✨\n\nRida Baji is very cooperative, professional, and always makes the experience wonderful. I’m really happy with the service and results. 💇‍♀️💖\n\nHighly recommended! I always recommend her to others. 🌸",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xsWVdVbDNkRVpxWW01ME9XaEpZbGRPV1VKbk4xRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/108600754515422204669/reviews?hl=en-US",
      language: "en",
      published_at: "2026-10-19T07:19:40.989529Z"
    },
    {
      Name: "Hina",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIPDwoTsLkiYttYzlGGSGLT5VxczvwY2nn_wNPNX5RJVFEkow=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I cannot thank you enough for the absolutely beautiful makeup! You completely understood my vision and enhanced my features perfectly without making me look overdone. The makeup was flawless, looked incredible in photos, and felt so lightweight. I felt like the most confident version of myself. Highly recommended 👍❤️",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25ZMWN6aDFYMlJRY2t0aGFVMUlWakY0TVZkb2NVRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/116245604473529231660/reviews?hl=en-US",
      language: "en",
      published_at: "2026-10-19T07:20:21.881335Z"
    },
    {
      Name: "Khadija Arshad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKnbyMIc6qkii_OeHokhS4MPZatdYGF_c9R1Ndk2wKRPYWqSg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my bridal makeup from Rida and it turned out to be fantastic. She created a whole classic traditional look. I got married in July and makeup stayed more than eight hours. It was such a wonderful experience. Staff was good and friendly. It's highly recommended coz it's prices are reasonable and makeup artists are professional. It's 10/10.",
      Images: null,
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT210c2FrUXpWVmt0WjNoeWNrcERVVkV6Ym5ONGNtYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/106692962971857165880/reviews?hl=en-US",
      language: "en",
      published_at: "2026-08-15T08:33:48.040054Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => live.value || fallbackData)

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Fairy Beauty Salon')
const category = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const reviewRating = computed(() => Number(b.value?.review_rating) || 4.7)
const reviewCount = computed(() => Number(b.value?.review_count) || 153)
const thumbnail = computed(() => cleanString(b.value?.thumbnail))

useSeoMeta({
  title: `${businessTitle.value} | ${category.value} in ${city.value}`,
  description: `Professional beauty salon services in ${city.value}. Rated ${reviewRating.value} stars by ${reviewCount.value}+ clients. Visit us for bridal makeup, hair treatments, and personal styling.`,
  ogTitle: `${businessTitle.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional beauty salon services in ${city.value}. Rated ${reviewRating.value} stars by ${reviewCount.value}+ clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${category.value}`,
  twitterDescription: `Professional beauty salon services in ${city.value}. Rated ${reviewRating.value} stars.`
})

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today's hours logic
const currentDayName = ref('')
const todaysHours = computed(() => {
  if (!b.value?.open_hours || !currentDayName.value) return ''
  const hoursList = b.value.open_hours[currentDayName.value]
  if (Array.isArray(hoursList) && hoursList.length > 0) {
    return hoursList.join(', ')
  }
  return 'Hours unavailable'
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  currentDayName.value = days[d.getDay()] || ''
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

const handleContactSubmit = () => {
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)
  const phoneVal = cleanString(form.value.phone)

  if (!name) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }
  if (!message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a message.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  // Fallback email recipient
  const recipient = 'contact@salon.example' // or we use a mailto
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 400)
}

const servicesList = [
  {
    title: 'Bridal & Party Makeup',
    desc: 'Expert classic traditional and modern party makeup tailored to your vision, ensuring flawless, lightweight coverage that lasts throughout your special events.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Keratin & Hair Treatments',
    desc: 'Professional smoothing and restorative keratin treatments designed to revitalize damaged hair, leaving it silky, manageable, and radiant.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Styling & Personal Care',
    desc: 'Calm, personalized styling sessions delivered by experienced professionals who listen closely to your preferences in a welcoming environment.',
    icon: 'i-lucide-heart'
  }
]

const highlights = computed(() => {
  const list = []
  if (reviewRating.value) {
    list.push({ label: 'Rating', value: `${reviewRating.value} / 5.0 (${reviewCount.value} reviews)`, icon: 'i-lucide-star' })
  }
  if (city.value) {
    list.push({ label: 'Location', value: `${city.value}, Pakistan`, icon: 'i-lucide-map-pin' })
  }
  list.push({ label: 'Atmosphere', value: 'Cooperative & Professional Staff', icon: 'i-lucide-users' })
  list.push({ label: 'Booking', value: 'Phone appointments available', icon: 'i-lucide-phone-call' })
  return list
})

const reviews = computed(() => {
  const raw = b.value?.user_reviews
  if (!Array.isArray(raw)) return []
  return raw.filter(r => cleanString(r?.Description || r?.text_original)).slice(0, 6)
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-neutral-900 selection:bg-pink-100 selection:text-pink-900 [--brand:#db2777] [--brand-dark:#be185d] [--brand-soft:#fdf2f8] [--brand-ink:#9d174d]">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-lg sm:text-xl font-semibold tracking-tight text-neutral-900">
          <span class="size-8 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">F</span>
          <span class="truncate max-w-[220px] sm:max-w-md">{{ businessTitle }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <template v-if="phone">
            <a :href="`tel:${phone}`">
              <UButton color="neutral" variant="outline" size="md" icon="i-lucide-phone">
                {{ phone }}
              </UButton>
            </a>
          </template>
          <a href="#contact">
            <UButton size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
              Book Appointment
            </UButton>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-neutral-800" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-neutral-800" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-neutral-800" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-neutral-800" @click="closeMobileMenu">Hours</a>
        <a href="#contact" class="block py-2 text-base font-medium text-neutral-800" @click="closeMobileMenu">Contact</a>
        <div class="pt-4 flex flex-col gap-2">
          <template v-if="phone">
            <a :href="`tel:${phone}`" class="w-full">
              <UButton color="neutral" variant="outline" size="lg" block icon="i-lucide-phone">
                Call {{ phone }}
              </UButton>
            </a>
          </template>
          <a href="#contact" class="w-full" @click="closeMobileMenu">
            <UButton size="lg" block class="bg-(--brand) hover:bg-(--brand-dark) text-white">
              Book Appointment
            </UButton>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="grow">
      
      <!-- Hero Section -->
      <section class="relative py-16 sm:py-24 lg:py-32 overflow-hidden bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Top Rated Beauty Salon in {{ city }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience exceptional bridal makeup, expert hair treatments, and personalized styling delivered with care and professionalism in {{ city }}.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact">
                  <UButton size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 shadow-sm">
                    Book Appointment
                  </UButton>
                </a>
                <a href="#services">
                  <UButton color="neutral" variant="outline" size="xl" class="font-medium px-6">
                    View Services
                  </UButton>
                </a>
              </div>

              <!-- Rating Badge Summary -->
              <div class="pt-6 flex items-center justify-center lg:justify-start gap-4 border-t border-neutral-200/60 max-w-md mx-auto lg:mx-0">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-sm text-neutral-700 font-medium">
                  <span class="font-bold text-neutral-900">{{ reviewRating }}</span> rating from <span class="font-bold text-neutral-900">{{ reviewCount }}+</span> verified client reviews
                </div>
              </div>

            </div>

            <!-- Hero Image / Thumbnail -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md aspect-4/5 rounded-3xl overflow-hidden shadow-xl bg-neutral-100 border border-neutral-200">
                <img
                  v-if="thumbnail"
                  :src="thumbnail"
                  :alt="businessTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-neutral-400 bg-neutral-50">
                  <UIcon name="i-lucide-sparkles" class="size-16 mb-2 text-(--brand)" />
                  <span class="text-sm font-medium">Professional Salon Services</span>
                </div>
                <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-3xl pointer-events-none"></div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div v-for="(h, idx) in highlights" :key="idx" class="flex items-start gap-3">
              <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-0.5">
                <UIcon :name="h.icon" class="size-5" />
              </div>
              <div>
                <div class="text-xs font-semibold text-neutral-500 uppercase tracking-wider">{{ h.label }}</div>
                <div class="text-sm font-medium text-neutral-900 mt-0.5">{{ h.value }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand)">About Our Salon</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Dedicated to beauty, care, and confidence
            </h3>
            <p class="text-lg text-neutral-600 leading-relaxed text-pretty pt-2">
              Located conveniently in {{ city }}, {{ businessTitle }} is dedicated to providing an exceptional beauty and personal care experience. Led by skilled professionals who listen closely to your vision, we specialize in bridal looks, hair treatments, and styling designed to make you feel like the most confident version of yourself.
            </p>
          </div>

          <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-5" />
              </div>
              <h4 class="text-lg font-semibold text-neutral-900">Personalized Attention</h4>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Reviewers consistently highlight our calm, attentive approach, ensuring your unique preferences are understood and realized with care.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <h4 class="text-lg font-semibold text-neutral-900">Trusted Professionalism</h4>
              <p class="text-sm text-neutral-600 leading-relaxed">
                From specialized keratin treatments to flawless long-lasting bridal styling, our experienced team delivers reliable, high-quality results.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <h4 class="text-lg font-semibold text-neutral-900">Warm & Friendly Staff</h4>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Enjoy a welcoming, comfortable environment where our cooperative staff ensures your visit is relaxing and memorable from start to finish.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 sm:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand)">Our Offerings</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional Beauty Services
            </h3>
            <p class="text-neutral-600 text-lg">
              Explore our core salon services tailored for your special occasions and everyday maintenance.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(service, idx) in servicesList" :key="idx" class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h4 class="text-xl font-bold text-neutral-900">{{ service.title }}</h4>
                <p class="text-neutral-600 text-sm leading-relaxed">{{ service.desc }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Professional Session</span>
                <a href="#contact" class="text-sm font-medium text-(--brand) hover:text-(--brand-dark) inline-flex items-center gap-1">
                  Enquire <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Customer Feedback Highlights -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand)">Client Satisfaction</h2>
              <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Why clients trust {{ businessTitle }} for their special days
              </h3>
              <p class="text-neutral-600 text-base leading-relaxed">
                With a stellar 4.7-star rating across over 150 reviews, our clients consistently emphasize our attention to detail, lasting results, and warm hospitality.
              </p>

              <ul class="space-y-4 pt-2">
                <li class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 text-sm sm:text-base">Bridal makeup that stays flawless for over 8 hours in photos and events.</span>
                </li>
                <li class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 text-sm sm:text-base">Cooperative professionals who listen patiently to your specific vision.</span>
                </li>
                <li class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 text-sm sm:text-base">Top-tier keratin and smoothing treatments yielding long-lasting results.</span>
                </li>
              </ul>
            </div>

            <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 space-y-6">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <span class="font-bold text-neutral-900 text-lg">4.7 / 5.0</span>
              </div>
              <blockquote class="text-neutral-700 italic text-base leading-relaxed">
                "I am the kind of person who doesn’t get satisfied with her makeup that easily but Rida Api really has that magic and skill in her hands... Staff is also very nice and cooperative. Highly highly recommended."
              </blockquote>
              <div class="flex items-center gap-3 pt-2 border-t border-neutral-200">
                <div class="size-10 rounded-full bg-neutral-200 overflow-hidden flex items-center justify-center font-bold text-neutral-600 text-sm">
                  MA
                </div>
                <div>
                  <div class="font-semibold text-neutral-900 text-sm">Marib Ali</div>
                  <div class="text-xs text-neutral-500">Verified Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
            Ready for your transformation?
          </h2>
          <p class="text-pink-100 text-lg max-w-2xl mx-auto">
            Book your appointment today and experience professional beauty care tailored just for you in {{ city }}.
          </p>
          <div class="pt-2">
            <a href="#contact">
              <UButton size="xl" class="bg-white text-(--brand) hover:bg-neutral-100 font-semibold px-8 shadow-md">
                Get in Touch Now
              </UButton>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand)">Client Feedback</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected reviews from our clients
            </h3>
            <p class="text-neutral-600 text-lg">
              Read what our valued clients have to say about their experience at {{ businessTitle }}.
            </p>
          </div>

          <div v-if="reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviews" :key="rev.review_id || idx" class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200/80 flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-neutral-500">{{ rev.When }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed line-clamp-6">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div v-if="rev.ProfilePicture" class="size-9 rounded-full overflow-hidden bg-neutral-200 shrink-0">
                  <img :src="rev.ProfilePicture" :alt="rev.Name || 'Reviewer'" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                </div>
                <div v-else class="size-9 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-xs flex items-center justify-center shrink-0">
                  {{ (rev.Name || 'C').charAt(0) }}
                </div>
                <div class="overflow-hidden">
                  <div class="font-semibold text-neutral-900 text-sm truncate">{{ rev.Name || 'Valued Client' }}</div>
                  <div class="text-xs text-neutral-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500 py-12">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand)">Schedule</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h3>
            <p class="text-neutral-600 text-lg">
              Visit us during our weekly operational hours.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-white rounded-2xl border border-neutral-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-neutral-100">
              <div v-for="day in daysOrder" :key="day" class="px-6 py-4 flex items-center justify-between text-sm" :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': day === currentDayName }">
                <span class="text-neutral-900 flex items-center gap-2">
                  {{ day }}
                  <span v-if="day === currentDayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
                </span>
                <span class="text-neutral-600 font-medium">
                  {{ b.open_hours?.[day]?.[0] || 'Closed' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand)">Find Us</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Our Location
            </h3>
            <p class="text-neutral-600 text-lg">
              {{ address || city }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 items-stretch">
            <div class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200 space-y-6 flex flex-col justify-between">
              <div class="space-y-4">
                <h4 class="text-xl font-bold text-neutral-900">Contact & Visit</h4>
                <div class="space-y-3 text-sm text-neutral-600">
                  <div v-if="address" class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ address }}</span>
                  </div>
                  <div v-if="phone" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${phone}`" class="hover:underline font-medium text-neutral-900">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-neutral-200">
                <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer">
                  <UButton block color="neutral" variant="outline" icon="i-lucide-external-link">
                    Open in Google Maps
                  </UButton>
                </a>
              </div>
            </div>

            <!-- Map Iframe or Placeholder -->
            <div class="lg:col-span-2 rounded-2xl overflow-hidden border border-neutral-200 min-h-[350px] bg-neutral-100">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full min-h-[350px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                title="Location map"
              ></iframe>
              <div v-else class="w-full h-full min-h-[350px] flex items-center justify-center text-neutral-400">
                Map location coordinates unavailable.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 sm:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand)">Get in Touch</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Contact & Appointments
            </h3>
            <p class="text-neutral-600 text-lg">
              Send us a message or reach out directly to book your next session.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-5xl mx-auto">
            
            <!-- Direct Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-6">
                <h4 class="text-xl font-bold text-neutral-900">Quick Info</h4>
                
                <div class="space-y-4 text-sm text-neutral-600">
                  <div v-if="phone" class="flex items-center gap-3">
                    <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-neutral-400">Phone</div>
                      <a :href="`tel:${phone}`" class="font-semibold text-neutral-900 hover:underline">{{ phone }}</a>
                    </div>
                  </div>

                  <div v-if="address" class="flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-neutral-400">Address</div>
                      <span class="font-semibold text-neutral-900">{{ address }}</span>
                    </div>
                  </div>

                  <div class="flex items-center gap-3">
                    <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-neutral-400">Today's Hours</div>
                      <span class="font-semibold text-neutral-900">{{ todaysHours }}</span>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-neutral-100" v-if="phone">
                  <a :href="`tel:${phone}`">
                    <UButton block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                      Call Us Now
                    </UButton>
                  </a>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-neutral-200 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-medium text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                  <input
                    type="text"
                    id="name"
                    v-model="form.name"
                    required
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm text-neutral-900"
                    placeholder="Enter your name"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input
                      type="email"
                      id="email"
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm text-neutral-900"
                      placeholder="you@example.com"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="phone_input" class="block text-sm font-medium text-neutral-900">Phone Number (Optional)</label>
                    <input
                      type="tel"
                      id="phone_input"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm text-neutral-900"
                      placeholder="+92..."
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-neutral-900">Message <span class="text-red-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm text-neutral-900"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-3 rounded-lg bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-3 rounded-lg bg-emerald-50 text-emerald-800 text-sm font-medium" aria-live="polite">
                  Your email app should have opened with your message ready to send. If it did not, please contact us directly by phone.
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    :disabled="formStatus === 'sending'"
                  >
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                  <p class="text-xs text-neutral-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12">
          
          <div class="md:col-span-6 space-y-4">
            <div class="text-lg font-bold tracking-tight text-white flex items-center gap-2">
              <span class="size-8 rounded-full bg-(--brand) text-white flex items-center justify-center font-bold">F</span>
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-neutral-400 text-sm max-w-md leading-relaxed">
              Professional beauty salon services in {{ city }}, delivering bridal makeup, hair treatments, and personal styling with care.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h5 class="text-sm font-semibold uppercase tracking-wider text-neutral-300">Quick Links</h5>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h5 class="text-sm font-semibold uppercase tracking-wider text-neutral-300">Contact</h5>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li v-if="phone">Phone: <a :href="`tel:${phone}`" class="text-white hover:underline">{{ phone }}</a></li>
              <li v-if="address">Address: {{ address }}</li>
            </ul>
          </div>

        </div>

        <div class="mt-16 pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0">
            <span>Rating: {{ reviewRating }} / 5.0 ({{ reviewCount }}+ reviews)</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <template v-if="phone">
        <a :href="`tel:${phone}`" class="flex-1">
          <UButton block color="neutral" variant="outline" size="lg" icon="i-lucide-phone">
            Call
          </UButton>
        </a>
      </template>
      <a href="#contact" class="flex-1">
        <UButton block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
          Book Appointment
        </UButton>
      </a>
    </div>

  </div>
</template>
