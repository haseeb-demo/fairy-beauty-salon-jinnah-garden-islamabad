<script setup lang="ts">
const business = {
  title: "Fairy beauty salon Jinnah Garden Islamabad",
  category: "Beauty salon",
  address: "garden, back side of society office, Fairy beauty Saloon, Jinnah, Jinnah Garden, Islamabad, Pakistan",
  phone: "+92 336 5524443",
  review_count: 153,
  review_rating: 4.7,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeUAQWVbLfvSULOnR55V9gcck48QqkkoDT2IF063tqg1PrtG7gyHjVj_reJgkK4WpYpFUGVXH3TbZ5wkoWrPZbHXvB9jrG3TpUR5zh2qoE_RjyQj433gTylT8VId0pXnjTSupUf=w408-h539-k-no",
  open_hours: {
    Friday: ["10 AM–10 PM"],
    Monday: ["11 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["11:30 AM–10 PM"],
    Thursday: ["12 AM–10 PM"],
    Tuesday: ["11 AM–10 PM"],
    Wednesday: ["11 AM–12 AM"]
  },
  reviews: [
    { name: "Marib Ali", rating: 5, text: "I am the kind of person who doesn’t get satisfied with her makeup that easily but Rida Api really has that magic and skill in her hands..." },
    { name: "Sumaira Janjua", rating: 5, text: "Loved getting ready from here! Rida did such a beautiful job. She made sure everything was perfect, and I felt so comfortable..." },
    { name: "Maria Aslam", rating: 5, text: "This is my third keratin treatment in the last 4 years, and I’m extremely satisfied with the results! Rida Baji is very cooperative..." }
  ]
}

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#contact' }
]

useSeoMeta({
  title: `${business.title} | ${business.category}`,
  description: `Visit ${business.title} in Islamabad for expert beauty services. Highly rated beauty salon specializing in makeup, keratin treatments, and more.`,
  ogTitle: business.title,
  ogDescription: `Expert beauty services at ${business.title} in Jinnah Garden, Islamabad.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900">
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
        <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div class="font-bold text-xl tracking-tight text-pink-700">{{ business.title.split(' ')[0] }} Beauty</div>
          <div class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-pink-700 transition">{{ link.name }}</a>
            <UButton :to="`tel:${business.phone}`" label="Call Now" color="pink" variant="solid" />
          </div>
        </nav>
      </header>

      <main>
        <section id="home" class="max-w-7xl mx-auto px-6 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <span class="text-pink-700 font-semibold uppercase tracking-wider text-sm">Professional Beauty Services</span>
            <h1 class="text-4xl md:text-6xl font-extrabold mt-4 mb-6 leading-tight">{{ business.title }}</h1>
            <p class="text-lg text-gray-600 mb-8 max-w-lg">Discover the magic of professional makeup artistry and premium hair treatments in the heart of Jinnah Garden, Islamabad. Your go-to destination for your big days.</p>
            <div class="flex gap-4">
              <UButton :to="`tel:${business.phone}`" label="Book Appointment" size="lg" color="pink" />
              <UButton to="#services" label="View Services" size="lg" color="gray" variant="soft" />
            </div>
          </div>
          <div class="relative">
            <img :src="business.thumbnail" :alt="business.title" class="rounded-3xl shadow-2xl w-full h-[500px] object-cover" loading="lazy" />
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl">
              <div class="flex items-center gap-2 text-yellow-500 mb-1">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="w-5 h-5 fill-current" />
              </div>
              <p class="font-bold text-lg">{{ business.review_rating }} / 5.0</p>
              <p class="text-sm text-gray-500">{{ business.review_count }}+ Happy Clients</p>
            </div>
          </div>
        </section>

        <section id="services" class="bg-gray-50 py-20">
          <div class="max-w-7xl mx-auto px-6">
            <h2 class="text-3xl font-bold mb-12 text-center">Our Beauty Services</h2>
            <div class="grid md:grid-cols-3 gap-8">
              <UCard v-for="service in ['Makeup Artistry', 'Keratin Treatments', 'Hair Styling']" :key="service" class="hover:shadow-lg transition">
                <template #header>
                  <div class="font-semibold text-lg">{{ service }}</div>
                </template>
                <p class="text-gray-600">Professional, personalized care using high-quality products to enhance your natural beauty for any occasion.</p>
              </UCard>
            </div>
          </div>
        </section>

        <section id="reviews" class="py-20 max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-12 text-center">Client Testimonials</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <UCard v-for="review in business.reviews" :key="review.name" class="border-pink-100">
              <div class="flex text-yellow-500 mb-4">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="w-4 h-4 fill-current" />
              </div>
              <p class="text-gray-700 italic mb-6">"{{ review.text }}"</p>
              <div class="font-bold text-sm">— {{ review.name }}</div>
            </UCard>
          </div>
        </section>

        <section id="contact" class="py-20 bg-pink-50">
          <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12">
            <div>
              <h2 class="text-3xl font-bold mb-6">Visit Us</h2>
              <p class="text-gray-700 mb-4">{{ business.address }}</p>
              <div class="flex flex-col gap-2">
                <a :href="`tel:${business.phone}`" class="flex items-center gap-2 text-pink-700 font-medium">
                  <UIcon name="i-lucide-phone" /> {{ business.phone }}
                </a>
              </div>
            </div>
            <div>
              <h3 class="font-bold text-xl mb-6">Opening Hours</h3>
              <div class="grid grid-cols-2 gap-4 text-sm">
                <div v-for="(hours, day) in business.open_hours" :key="day">
                  <span class="font-semibold">{{ day }}:</span> {{ hours[0] }}
                </div>
              </div>
            </div>
          </div>
        </section>
      </main>

      <footer class="bg-gray-900 text-gray-400 py-12">
        <div class="max-w-7xl mx-auto px-6 text-center">
          <p class="text-white font-bold mb-2">{{ business.title }}</p>
          <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
        </div>
      </footer>
    </div>
  </UApp>
</template>
