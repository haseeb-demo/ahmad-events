<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Ahmad Events",
  category: "Event management company",
  categories: ["Event management company", "Caterer", "Event planner", "Tent rental service", "Wedding planner"],
  address: "Shop 1, Malik Nisar Market, Abbasi Rd, Sohan, Islamabad, Pakistan",
  phone: "+92 333 5681337",
  latitude: 33.657947799999995,
  longitude: 73.10338569999999,
  review_count: 8,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 8 },
  timezone: "Asia/Karachi",
  user_reviews: [
    { Name: "Nuzzat Iqbal", ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK2l-CNSE2EYP_HfKCM_JICsxR2Ho-dVMeO9Kc87TQt9gf5Mg=s120-c-rp-mo-br100", Rating: 5, Description: "Amazing experience. Excellent arrangements even after calling them on 11th hour 👏", published_at: "2026-09-30T17:17:09.185758Z" },
    { Name: "Chaudary Noman", ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJqokfFwdEwT6gIGQkLVsvaw6FXbSof9tyotRyZ6isIFIPpAw=s120-c-rp-mo-ba12-br100", Rating: 5, Description: "Experience team great work", published_at: "2026-08-18T11:58:12.253842Z" },
    { Name: "MR FLOKI", ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVQMhjrOlRVr3kmbaFvISjLEqUcZ55FFza_0SWTau_BHQdGxyk=s120-c-rp-mo-br100", Rating: 5, Description: "V nyc Experience with the team .", published_at: "2026-10-26T13:56:02.571936Z" },
    { Name: "Ilyas Khan", ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI1NTSfCYykThgpUK5-r9pSO0ZBgUemGl2SkqaLQXKM-QGBnQ=s120-c-rp-mo-br100", Rating: 5, Description: "Exceptional service", published_at: "2026-10-13T13:05:04.131862Z" },
    { Name: "Shawal Khan", ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKEBPiKWaAHJV_uR5_zf98aP3wH-cu3vBNCpl55cR4sTt-1AQ=s120-c-rp-mo-br100", Rating: 5, Description: "👍", published_at: "2026-07-23T10:09:39.972107Z" }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional ${business.category.toLowerCase()} in Sohan, Islamabad. Trusted event planning, catering, and wedding services with a perfect 5.0 rating.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const isMenuOpen = ref(false)
const formattedPhone = computed(() => business.phone.replace(/\s/g, ''))
const accentStyles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-stone-900" :style="accentStyles">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:z-50 focus:p-4 focus:bg-white">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <span class="font-bold text-lg text-stone-900">{{ business.title }}</span>
        
        <div class="hidden md:flex items-center gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.name }}</a>
          <a :href="`tel:${formattedPhone}`" class="px-4 py-2 bg-(--brand) text-white text-sm font-semibold rounded-full hover:bg-(--brand-dark) transition-colors">Call {{ business.phone }}</a>
        </div>

        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-stone-100 bg-white p-4 space-y-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" class="block text-sm" @click="isMenuOpen = false">{{ link.name }}</a>
        <a :href="`tel:${formattedPhone}`" class="block w-full text-center py-3 bg-(--brand) text-white font-semibold rounded-lg">Call Now</a>
      </div>
    </header>

    <main id="main" class="scroll-smooth">
      <section class="py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h1 class="text-4xl sm:text-5xl font-bold tracking-tight mb-6 text-stone-950">{{ business.title }}</h1>
          <p class="text-xl text-stone-600 mb-8 max-w-2xl">Expert {{ business.category.toLowerCase() }} serving Islamabad with excellence. Dedicated to making your events unforgettable.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${formattedPhone}`" class="px-6 py-3 bg-(--brand) text-white font-semibold rounded-full hover:bg-(--brand-dark) transition-colors flex items-center gap-2">
              <UIcon name="i-lucide-phone" /> Call {{ business.phone }}
            </a>
            <a href="#contact" class="px-6 py-3 bg-white border border-stone-200 font-semibold rounded-full hover:bg-stone-50 transition-colors">Get Directions</a>
          </div>
          <div class="mt-8 flex items-center gap-2 text-stone-600">
            <UIcon name="i-lucide-star" class="text-(--brand-ink)" />
            <span class="font-bold text-stone-900">{{ business.review_rating }}</span>
            <span>({{ business.review_count }} verified reviews)</span>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Professional Event Solutions</h2>
            <p class="text-stone-600 leading-relaxed mb-4">Ahmad Events is your trusted partner for creating seamless, high-quality event experiences in Islamabad. Whether it's a grand wedding or a specialized catering service, our team handles every detail with precision.</p>
            <p class="text-stone-600 leading-relaxed">Reviewers consistently praise our ability to manage even last-minute requests with professional excellence.</p>
          </div>
          <div class="bg-(--brand-soft) rounded-2xl p-8">
            <h3 class="font-bold text-stone-900 mb-4">Core Offerings</h3>
            <ul class="space-y-3">
              <li v-for="cat in business.categories" :key="cat" class="flex items-center gap-3">
                <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink)" />
                <span class="text-stone-700">{{ cat }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="services" class="py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">How We Can Help</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="cat in business.categories" :key="cat" class="bg-white p-6 rounded-xl border border-stone-100 shadow-sm">
              <UIcon name="i-lucide-calendar-days" class="size-8 text-(--brand-ink) mb-4" />
              <h3 class="font-bold text-lg mb-2">{{ cat }}</h3>
              <p class="text-stone-600 text-sm">Professional {{ cat.toLowerCase() }} services tailored to your specific requirements.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold mb-12">What Our Clients Say</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="review in business.user_reviews" :key="review.published_at" class="bg-white p-6 rounded-xl border border-stone-100 shadow-sm flex flex-col gap-4">
            <div class="flex items-center gap-3">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
              <div>
                <p class="font-bold text-sm">{{ review.Name }}</p>
                <div class="flex gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 text-(--brand-ink)" />
                </div>
              </div>
            </div>
            <p class="text-stone-600 text-sm whitespace-pre-line flex-grow italic">"{{ review.Description }}"</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-12">
            <div>
              <h2 class="text-3xl font-bold mb-8">Let's Plan Your Next Event</h2>
              <ul class="space-y-6">
                <li class="flex items-center gap-4">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                  {{ business.address }}
                </li>
                <li class="flex items-center gap-4">
                  <UIcon name="i-lucide-phone" class="text-(--brand)" />
                  <a :href="`tel:${formattedPhone}`" class="hover:text-(--brand)">{{ business.phone }}</a>
                </li>
                <li class="flex items-center gap-4">
                  <UIcon name="i-lucide-clock" class="text-(--brand)" />
                  <span>Always open (24/7 Service)</span>
                </li>
              </ul>
            </div>
            <div class="h-64 rounded-xl overflow-hidden bg-stone-800">
              <iframe 
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                width="100%" height="100%" loading="lazy" class="border-0" title="Location Map"
              />
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="py-8 bg-stone-950 text-stone-400 text-sm text-center">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
