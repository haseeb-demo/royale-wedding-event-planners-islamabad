<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Royale wedding & Event Planners, Islamabad.",
  category: "Event management company",
  rating: 4.2,
  reviewCount: 10,
  reviewsPerRating: { "1": 1, "2": 0, "3": 1, "4": 2, "5": 6 },
  address: "Lords Trade Center, F-11 Markaz, Islamabad",
  postalCode: "44000",
  phone: "+92 321 5154946",
  hours: {
    Friday: ["10 AM–7 PM"],
    Monday: ["10 AM–7 PM"],
    Saturday: ["10 AM–7 PM"],
    Sunday: ["Closed"],
    Thursday: ["10 AM–7 PM"],
    Tuesday: ["10 AM–7 PM"],
    Wednesday: ["10 AM–7 PM"]
  },
  reviews: [
    { name: "Usman Electrician&Ac technican", rating: 5, text: "Nice", date: "August 2026" },
    { name: "Qaiser Abbas", rating: 5, text: "Better than others", date: "May 2018" },
    { name: "Maheen Mazhar", rating: 5, text: "Perfect.!!", date: "January 2020" },
    { name: "ahmed tasneem Mughal", rating: 5, text: "Superb", date: "January 2020" },
    { name: "SHAHID ASHRAF MALLICK", rating: 4, text: "", date: "May 2023" }
  ],
  coords: { lat: 33.684311, lng: 72.986493 },
  attributes: ["Wheelchair accessible parking lot"]
}

const theme = {
  brand: "#e11d48",
  brandDark: "#be123c",
  brandSoft: "#fff1f2",
  brandInk: "#9f1239"
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional ${business.category.toLowerCase()} in Islamabad. Rating: ${business.rating} stars based on ${business.reviewCount} reviews. Located at ${business.address}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const todayHours = ref<string | null>(null)

onMounted(() => {
  const weekday = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: 'Asia/Karachi' }).format(new Date())
  todayHours.value = business.hours[weekday as keyof typeof business.hours]?.[0] || null
})

const totalReviews = computed(() => Object.values(business.reviewsPerRating).reduce((a, b) => a + b, 0))
</script>

<template>
  <div :style="`--brand: ${theme.brand}; --brand-dark: ${theme.brandDark}; --brand-soft: ${theme.brandSoft}; --brand-ink: ${theme.brandInk}`" class="min-h-dvh bg-white font-sans text-stone-900">
    <a href="#main" class="sr-only focus:not-sr-only fixed top-4 left-4 z-50 bg-(--brand) px-4 py-2 text-white">Skip to content</a>

    <header class="sticky top-0 z-40 border-b border-stone-200 bg-white/80 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <div class="font-bold text-lg">{{ business.title }}</div>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#visit" class="hover:text-(--brand)">Visit</a>
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="bg-(--brand) px-4 py-2 text-white rounded-full hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none">Call Now</a>
        </div>
        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden" aria-label="Menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden border-t border-stone-100 bg-white p-4 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#visit" @click="isMenuOpen = false">Visit</a>
      </div>
    </header>

    <main id="main">
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24">
        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight">{{ business.title }}</h1>
        <p class="mt-6 text-xl text-stone-600 max-w-2xl">Expert event management services in Islamabad. We help create memorable weddings and events with professional planning.</p>
        <div class="mt-8 flex gap-4">
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="bg-(--brand) px-8 py-3 text-white rounded-full font-semibold hover:bg-(--brand-dark) transition-colors">Call Now</a>
          <a href="#visit" class="px-8 py-3 bg-stone-100 rounded-full font-semibold hover:bg-stone-200 transition-colors">Get Directions</a>
        </div>
      </section>

      <section id="about" class="mx-auto max-w-7xl px-4 py-16 border-t border-stone-100">
        <h2 class="text-3xl font-bold mb-8">About Us</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <p class="text-lg leading-relaxed text-stone-700">
            Royale Wedding & Event Planners provides comprehensive event management solutions. Based in F-11 Markaz, Islamabad, we specialize in coordinating seamless events tailored to your needs. 
          </p>
          <div class="bg-(--brand-soft) p-8 rounded-2xl">
            <h3 class="font-bold mb-4 text-(--brand-ink)">Key Features</h3>
            <ul class="space-y-2">
              <li v-for="attr in business.attributes" :key="attr" class="flex items-center gap-2 text-sm">
                <UIcon name="i-lucide-check" class="text-(--brand)" /> {{ attr }}
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="reviews" class="mx-auto max-w-7xl px-4 py-16 border-t border-stone-100">
        <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-6">
          <div v-for="(rev, i) in business.reviews.slice(0, 6)" :key="i" class="p-6 border border-stone-100 rounded-2xl hover:border-(--brand) transition-colors">
            <div class="flex items-center gap-2 mb-2">
              <div v-for="star in 5" :key="star" class="text-(--brand)">
                <UIcon name="i-lucide-star" :class="star <= rev.rating ? 'fill-current' : 'text-stone-300'" />
              </div>
            </div>
            <p class="text-stone-700 min-h-[3rem]">{{ rev.text || 'No description provided.' }}</p>
            <div class="mt-4 text-xs font-semibold uppercase tracking-wider text-stone-500">{{ rev.name }} • {{ rev.date }}</div>
          </div>
        </div>
      </section>

      <section id="visit" class="mx-auto max-w-7xl px-4 py-16 border-t border-stone-100">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
            <address class="not-italic space-y-4">
              <div class="flex gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ business.address }}</div>
              <div class="flex gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ business.phone }}</div>
              <div v-if="todayHours" class="flex gap-3"><UIcon name="i-lucide-clock" class="text-(--brand)" /> Today: {{ todayHours }}</div>
            </address>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.coords.lat},${business.coords.lng}`" target="_blank" rel="noopener noreferrer" class="mt-8 inline-block bg-(--brand) text-white px-6 py-2 rounded-lg font-medium hover:bg-(--brand-dark)">Get Directions</a>
          </div>
          <div class="h-64 rounded-2xl overflow-hidden shadow-sm">
            <iframe :src="`https://www.google.com/maps?q=${business.coords.lat},${business.coords.lng}&output=embed`" width="100%" height="100%" title="Map location" class="border-0" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="mt-16 border-t border-stone-100 bg-stone-50 p-8 text-center text-sm text-stone-600">
      &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
