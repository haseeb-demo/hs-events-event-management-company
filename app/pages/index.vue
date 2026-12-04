<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

useSeoMeta({
  title: 'HS Events | Event planner in Islamabad',
  description: 'Professional event planning, stage decoration, and catering services in G-6 Markaz, Islamabad. Highly rated for weddings, Nikkah, Valima, and memorable celebrations.',
  ogTitle: 'HS Events | Event planner in Islamabad',
  ogDescription: 'Professional event planning, stage decoration, and catering services in G-6 Markaz, Islamabad.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'HS Events | Event planner in Islamabad',
  twitterDescription: 'Professional event planning, stage decoration, and catering services in G-6 Markaz, Islamabad.',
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

useSchemaOrg([
  defineLocalBusiness({
    name: 'HS Events (Event Management Company)',
    image: 'https://lh3.googleusercontent.com/grass-cs/AABkmLeYNX6FbZGG_UgrbpwpJNqVktf4nULJ6gTtd4uARAz_GBKvGOavHj-2X-Fb3bugTe8hcbIP7osyiEYhqoTnjy_W3ZmCk_yGabnDzLS3D2ddVasYz-p6mz-iKiwzitrH_xePIInohMFY8dx4=w1200-k-no',
    telephone: '+92 335 8412264',
    address: {
      streetAddress: 'office # 10 A ,2nd Floor melody, G, 6',
      addressLocality: 'Islamabad',
      addressRegion: 'Islamabad Capital Territory',
      postalCode: '',
      addressCountry: 'PK',
    },
    geo: {
      latitude: 33.7168488,
      longitude: 73.0838364,
    },
    url: 'https://www.google.com/maps/place/HS+Events+%28Event+Management+Company%29/data=!4m7!3m6!1s0x38dfbf06a354f207:0x2287c751d1083713!8m2!3d33.7168488!4d73.0838364!16s%2Fg%2F11krht44wz!19sChIJB_JUowa_3zgREzcI0VHHhyI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
    aggregateRating: {
      ratingValue: 4.5,
      reviewCount: 15,
    },
  }),
])

const business = {
  title: 'HS Events (Event Management Company)',
  category: 'Event planner',
  categories: ['Event planner'],
  address: 'office # 10 A ,2nd Floor melody, HS Events (Event Management Company), G, 6, G-6 Markaz G 6 Markaz G-6, Islamabad, Pakistan',
  complete_address: {
    borough: 'G-6 Markaz G 6 Markaz G-6',
    street: 'office # 10 A ,2nd Floor melody, G, 6',
    city: 'Islamabad',
    postal_code: '',
    state: '',
    country: 'PK',
  },
  phone: '+92 335 8412264',
  web_site: '',
  review_count: 15,
  review_rating: 4.5,
  reviews_per_rating: {
    '1': 2,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 13,
  },
  latitude: 33.7168488,
  longitude: 73.0838364,
  thumbnail:
    'https://lh3.googleusercontent.com/grass-cs/AABkmLeYNX6FbZGG_UgrbpwpJNqVktf4nULJ6gTtd4uARAz_GBKvGOavHj-2X-Fb3bugTe8hcbIP7osyiEYhqoTnjy_W3ZmCk_yGabnDzLS3D2ddVasYz-p6mz-iKiwzitrH_xePIInohMFY8dx4=w1200-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/HS+Events+%28Event+Management+Company%29/data=!4m7!3m6!1s0x38dfbf06a354f207:0x2287c751d1083713!8m2!3d33.7168488!4d73.0838364!16s%2Fg%2F11krht44wz!19sChIJB_JUowa_3zgREzcI0VHHhyI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours'],
  },
  user_reviews: [
    {
      Name: 'Asad Hussain',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjX77RZH2f0BqtKZ9SMcpzRqZAXcEOFNM4OtWr2FxBf4QtupzzU=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'The event was really well organized and managed. Everything was arranged perfectly, and the décor was absolutely outstanding. The food was delicious, especially the biryani, which was amazing, and the BBQ was also very tasty.\n\nOverall, it was a wonderful experience. Great work by the entire event management team—highly recommended!',
      Images: null,
      When: 'a month ago',
      published_at: '2026-10-06T14:19:31.819837Z',
    },
    {
      Name: 'Dania Basit',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocLCMk20gs84tm8PcrNGrr29OU8TMZLnnBdgXtvas0AkUpdQxw=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        "HS events arranged my brother's valima decor yesterday and it was great. Everything was beautifully managed and decorated. Thanks to the management team!",
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfs8FlbPPciBtSjov6BHWqd8wLKrddjifnS3s4vDHFhDHrzvjLuztNN8YVDJXg-Je-X4uvEMruVG1Rb0APLGZmNU3WJZMPi4yFkl2wgOY6mO9VWNep_xpNlJRDe4KJAiJPThOyade25gFVZ=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcWs5g21N_wgkGH5pxblyAxLsBSSwzKV5YxQsOPWljolEV_H0aZwIaP6lLItSi2QsLI1dQ1jnCaY6BfC9f-oxdNINsFGkGHGE9kcgUkDJXVYYzxz7fc-G5eTu22rpscUWrRe0Akj2dLEp0y=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLeIaYvjJT5HBmNzrIaa_RQkvoDFv-jfaSMpf7m8ETwlbwacGhArAnJqzzeDgHfMpRgz3bXQBkYVXWwW_bzie6bck0rJ5JCbB1GNHiy6pg4J4-DJzIvH8wzujpOkfahbISNbTxN17yjpALLr=k-no',
      ],
      When: '11 months ago',
      published_at: '2025-12-15T12:01:50.245487Z',
    },
    {
      Name: 'Nouman Yousaf',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocIDsLYrUM2bdCNojjClXKwX-FYP_qJfdA7eKyro5GLMj4OK=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'We hired HS events for our Nikkah event.The event was very well organized and everything was managed smoothly. The decoration was beautiful and created a great atmosphere. The staff was very cooperative and helpful throughout. Overall, it was a wonderful experience With Hamza and his team.',
      Images: null,
      When: '8 months ago',
      published_at: '2026-04-04T12:12:47.914088Z',
    },
    {
      Name: 'Gohar Nawaz',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocJCx8xH9xBcWEdxk1iu-zLynfGHznb1tYzM-CFQBym2qsP0wg=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'I want to express my heartfelt appreciation to Hamza and the HS Event team for the outstanding décor they did for my event. Everything was absolutely up to the mark from the fresh, beautifully arranged flowers to every detailed touch that made the setup look so elegant and well-finished.My past experiences with event décor had not been very good, so I had a lot of trust issues this time. But Hamza assured me that I didn’t need to worry and that he would personally look after everything and he truly did! He went above and beyond my expectations.\nHamza is not only talented but also extremely humble and professional. I genuinely recommend Hamza and the HS Event Team for anyone looking for exceptional event decor and reliable service',
      Images: null,
      When: 'a year ago',
      published_at: '2025-11-09T20:13:32.543401Z',
    },
    {
      Name: 'aabss Malik',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocIXKmb8rYI4PXaPuvhWHHiiZ5dY854wQHCn5_zvWHd-DAfPxQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        "It is a great pleasure to share my experience with HS event management company.Hamza's team did a wonderful job and was attentive to my requests.HS event's provided all the details, including the stage decoration & food.Everything was beautiful.\nI would recommend & wish them all the best for the future.",
      Images: null,
      When: '11 months ago',
      published_at: '2025-12-05T17:51:30.647734Z',
    },
  ],
}

const brandStyles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239',
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)
const expandedReviews = ref<Record<number, boolean>>({})

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone,
    })
    todayDayName.value = formatter.format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.country,
  ].filter(Boolean)
  if (parts.length > 0) {
    return parts.join(', ').replace(/\s*,\s*,/g, ',')
  }
  return business.address.replace(/\|/g, '').trim()
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\+\d]/g, '')
  return `tel:${digits}`
})

const directionsLink = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`
})

const allImages = computed(() => {
  const imgs: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    imgs.push({ url: business.thumbnail, alt: `${business.title} – Event Planner` })
  }
  business.user_reviews.forEach((review) => {
    if (review.Images) {
      review.Images.forEach((imgUrl) => {
        imgs.push({
          url: imgUrl,
          alt: `Event photo shared by ${review.Name} in a Google review`,
        })
      })
    }
  })
  return imgs.slice(0, 9)
})

const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return {
    5: Math.round(((per['5'] || 0) / total) * 100),
    4: Math.round(((per['4'] || 0) / total) * 100),
    3: Math.round(((per['3'] || 0) / total) * 100),
    2: Math.round(((per['2'] || 0) / total) * 100),
    1: Math.round(((per['1'] || 0) / total) * 100),
  }
})

function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function formatDate(isoStr: string) {
  try {
    const d = new Date(isoStr)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

function handleImgError(e: Event) {
  const target = e.target as HTMLElement
  const container = target.closest('.image-container') || target.parentElement
  if (container) {
    container.style.display = 'none'
  } else {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-gray-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-semibold tracking-tight text-gray-900 truncate max-w-[280px] sm:max-w-md">
          {{ business.title }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-gray-900 transition-colors">About</a>
          <a href="#services" class="hover:text-gray-900 transition-colors">Services</a>
          <a href="#gallery" v-if="allImages.length > 0" class="hover:text-gray-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-gray-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-gray-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-gray-900 transition-colors">Contact</a>
        </nav>

        <!-- CTA & Mobile Toggle -->
        <div class="flex items-center gap-3">
          <a
            :href="telLink"
            class="hidden sm:inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-full shadow-xs transition-all duration-200 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>

          <button
            type="button"
            class="md:hidden p-2 rounded-lg text-gray-600 hover:text-gray-900 hover:bg-gray-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle mobile menu"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#gallery"
          v-if="allImages.length > 0"
          class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900"
          @click="mobileMenuOpen = false"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="flex items-center justify-center w-full px-4 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" aria-hidden="true" />
                {{ business.review_rating }} Rating on Google · {{ business.review_count }} Verified Reviews
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-gray-900 tracking-tight text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl text-pretty font-normal">
                Professional event planning, stunning stage decoration, and exceptional catering in Islamabad. Highly recommended by clients for Nikkah, Valima, and bespoke celebrations.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-full shadow-sm transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-gray-700 bg-white hover:bg-gray-50 border border-gray-300 rounded-full shadow-xs transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-gray-400 focus-visible:ring-offset-2 motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-gray-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>

              <div class="pt-4 flex items-center gap-6 text-sm text-gray-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-gray-400" aria-hidden="true" />
                  <span>G-6 Markaz, Islamabad</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-gray-400" aria-hidden="true" />
                  <span>Open 24 Hours Daily</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="image-container relative mx-auto max-w-md lg:max-w-none rounded-3xl overflow-hidden shadow-2xl bg-white border border-gray-100 aspect-4/5">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – Event Planner`"
                  width="800"
                  height="1000"
                  fetchpriority="high"
                  decoding="async"
                  class="w-full h-full object-cover"
                  @error="handleImgError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-gray-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-gray-900">{{ business.review_rating }} / 5</p>
              <p class="text-xs uppercase tracking-wider text-gray-500 font-medium">Google Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-gray-900">{{ business.review_count }}+</p>
              <p class="text-xs uppercase tracking-wider text-gray-500 font-medium">Verified Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-gray-900">24/7</p>
              <p class="text-xs uppercase tracking-wider text-gray-500 font-medium">Availability</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-gray-900">Islamabad</p>
              <p class="text-xs uppercase tracking-wider text-gray-500 font-medium">Primary Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-gray-100 text-gray-800 text-xs font-semibold tracking-wide uppercase">
                About The Company
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight text-balance">
                Exceptional event planning and flawless execution in Islamabad
              </h2>
              <p class="text-base text-gray-600 leading-relaxed">
                HS Events is a premier event management company located in G-6 Markaz, Islamabad. Led by Hamza and a dedicated professional team, the company specializes in comprehensive event coordination, exquisite stage decoration with fresh floral arrangements, and delicious catering services.
              </p>
              <p class="text-base text-gray-600 leading-relaxed">
                Reviewers consistently highlight our meticulous attention to detail, trustworthy communication, and ability to surpass expectations for Nikkah ceremonies, Valima receptions, and celebratory gatherings.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-star" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Outstanding Décor</h3>
                    <p class="text-sm text-gray-500">Fresh flowers and elegant styling.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-star" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Delicious Catering</h3>
                    <p class="text-sm text-gray-500">Praised biryani and BBQ menus.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="image-container rounded-2xl overflow-hidden shadow-lg aspect-3/4 bg-gray-100">
                  <img
                    v-if="allImages[1]?.url"
                    :src="allImages[1].url"
                    :alt="allImages[1].alt"
                    width="600"
                    height="800"
                    loading="lazy"
                    decoding="async"
                    class="w-full h-full object-cover"
                    @error="handleImgError"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-gray-200 text-gray-400">
                    HS Events
                  </div>
                </div>
                <div class="image-container rounded-2xl overflow-hidden shadow-lg aspect-3/4 bg-gray-100 mt-8">
                  <img
                    v-if="allImages[2]?.url"
                    :src="allImages[2].url"
                    :alt="allImages[2].alt"
                    width="600"
                    height="800"
                    loading="lazy"
                    decoding="async"
                    class="w-full h-full object-cover"
                    @error="handleImgError"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-gray-200 text-gray-400">
                    HS Events
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 md:py-28 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              Our Expertise
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Bespoke Event Management Services
            </h2>
            <p class="text-base text-gray-600">
              Tailored event planning solutions backed by verified client experiences in Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                01
              </div>
              <h3 class="text-xl font-serif font-bold text-gray-900">Stage & Hall Decoration</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                Customized stage design featuring fresh, beautifully arranged flowers and elegant detailing tailored for Nikkah, Valima, and formal receptions.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                02
              </div>
              <h3 class="text-xl font-serif font-bold text-gray-900">Catering & Dining</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                High-quality food preparation and management, specifically noted by guests for exceptional biryani and savory BBQ specialties.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                03
              </div>
              <h3 class="text-xl font-serif font-bold text-gray-900">Full Event Coordination</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                End-to-end management ensuring smooth schedules, cooperative staff support, and a stress-free hosting experience for your family.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section id="gallery" v-if="allImages.length > 0" class="py-20 md:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              Photo Gallery
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Moments & Setups
            </h2>
            <p class="text-base text-gray-600">
              Photos shared by guests on Google from recent events managed by HS Events.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in allImages"
              :key="idx"
              class="image-container relative rounded-2xl overflow-hidden shadow-sm bg-gray-100 aspect-4/3 group"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                width="600"
                height="450"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300 motion-reduce:transition-none"
                @error="handleImgError"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              Client Feedback Themes
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Why Clients Trust HS Events
            </h2>
            <p class="text-base text-gray-600">
              Insights directly extracted from verified Google customer reviews.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-gray-100 space-y-4 shadow-xs">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" v-for="i in 5" :key="i" />
              </div>
              <p class="text-gray-700 italic text-sm leading-relaxed">
                "Hamza assured me that I didn’t need to worry and that he would personally look after everything and he truly did! He went above and beyond my expectations."
              </p>
              <p class="text-xs font-semibold text-gray-900">— Gohar Nawaz</p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-gray-100 space-y-4 shadow-xs">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" v-for="i in 5" :key="i" />
              </div>
              <p class="text-gray-700 italic text-sm leading-relaxed">
                "Everything was arranged perfectly, and the décor was absolutely outstanding. The food was delicious, especially the biryani, which was amazing."
              </p>
              <p class="text-xs font-semibold text-gray-900">— Asad Hussain</p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-gray-100 space-y-4 shadow-xs">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" v-for="i in 5" :key="i" />
              </div>
              <p class="text-gray-700 italic text-sm leading-relaxed">
                "The event was very well organized and everything was managed smoothly. The staff was very cooperative and helpful throughout."
              </p>
              <p class="text-xs font-semibold text-gray-900">— Nouman Yousaf</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                Verified Reviews
              </span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
                Client Testimonials
              </h2>
              <p class="text-base text-gray-600">
                Read what families in Islamabad have to say about working with Hamza and the HS Events team.
              </p>

              <div class="bg-gray-50 p-6 rounded-3xl border border-gray-100 space-y-4">
                <div class="flex items-center gap-4">
                  <div class="text-4xl font-serif font-bold text-gray-900">{{ business.review_rating }}</div>
                  <div>
                    <div class="flex items-center gap-1 text-amber-500 mb-1">
                      <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" v-for="i in 5" :key="i" />
                    </div>
                    <p class="text-xs text-gray-500 font-medium">Based on {{ business.review_count }} Google reviews</p>
                  </div>
                </div>

                <div class="space-y-2 text-xs text-gray-600">
                  <div v-for="(pct, stars) in ratingPercentages" :key="stars" class="flex items-center gap-3">
                    <span class="w-3">{{ stars }}</span>
                    <UIcon name="i-lucide-star" class="w-3 h-3 text-amber-500 fill-current" />
                    <div class="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-500" :style="{ width: `${pct}%` }"></div>
                    </div>
                    <span class="w-8 text-right">{{ pct }}%</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div
                v-for="(review, index) in business.user_reviews"
                :key="index"
                class="bg-white p-6 sm:p-8 rounded-3xl border border-gray-100 shadow-xs space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">{{ review.Name }}</h3>
                      <p class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" v-for="i in review.Rating" :key="i" />
                  </div>
                </div>

                <p
                  class="text-gray-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-3': !expandedReviews[index] && review.Description.length > 250 }"
                >
                  {{ review.Description }}
                </p>

                <button
                  v-if="review.Description.length > 250"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                  @click="toggleReview(index)"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read more' }}
                </button>

                <div v-if="review.Images && review.Images.length > 0" class="flex gap-2 pt-2">
                  <div v-for="(imgUrl, iIdx) in review.Images" :key="iIdx" class="image-container w-16 h-16 rounded-lg overflow-hidden bg-gray-100">
                    <img
                      :src="imgUrl"
                      :alt="`Review photo ${iIdx + 1} by ${review.Name}`"
                      width="64"
                      height="64"
                      loading="lazy"
                      decoding="async"
                      class="w-full h-full object-cover"
                      @error="handleImgError"
                    />
                  </div>
                </div>
              </div>

              <div class="pt-4 text-center">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center text-sm font-medium text-(--brand-ink) hover:underline"
                >
                  Read all reviews on Google
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-gray-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              Availability
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-base text-gray-600">
              We are available to coordinate and plan your events around the clock.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-gray-100 shadow-xs overflow-hidden divide-y divide-gray-100">
            <div
              v-for="(hoursArr, day) in business.open_hours"
              :key="day"
              class="px-6 py-4 flex items-center justify-between text-sm"
              :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': todayDayName === day }"
            >
              <div class="flex items-center gap-2">
                <span>{{ day }}</span>
                <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </div>
              <span class="text-gray-600 font-medium">
                {{ hoursArr.join(', ') }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-6 space-y-8">
              <div class="space-y-4">
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                  Get In Touch
                </span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
                  Visit Our Office or Call Us
                </h2>
                <p class="text-base text-gray-600">
                  Ready to plan your next event? Contact Hamza and the team today to discuss your vision, stage decoration, or catering requirements.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-2xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Office Address</h3>
                    <p class="text-sm text-gray-600 mt-1">{{ cleanAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-2xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Phone Number</h3>
                    <p class="text-sm text-gray-600 mt-1">
                      <a :href="telLink" class="hover:text-(--brand-ink) font-medium">{{ business.phone }}</a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-full shadow-sm transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-gray-700 bg-white hover:bg-gray-50 border border-gray-300 rounded-full shadow-xs transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-gray-400 focus-visible:ring-offset-2 motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-gray-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-3xl overflow-hidden shadow-lg border border-gray-100 h-[400px] lg:h-full min-h-[400px] bg-gray-100">
                <iframe
                  src="https://www.google.com/maps?q=33.7168488,73.0838364&output=embed"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Map showing HS Events (Event Management Company)"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-gray-50 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <h3 class="font-serif text-lg font-bold text-gray-900">{{ business.title }}</h3>
            <p class="text-sm text-gray-600 max-w-sm">
              Professional event management, stage decoration, and catering services in G-6 Markaz, Islamabad.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-gray-900">Navigation</h4>
            <ul class="space-y-2 text-sm text-gray-600">
              <li><a href="#about" class="hover:text-gray-900">About</a></li>
              <li><a href="#services" class="hover:text-gray-900">Services</a></li>
              <li><a href="#gallery" v-if="allImages.length > 0" class="hover:text-gray-900">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-gray-900">Reviews</a></li>
              <li><a href="#hours" class="hover:text-gray-900">Hours</a></li>
              <li><a href="#contact" class="hover:text-gray-900">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-gray-900">Location & Contact</h4>
            <p class="text-sm text-gray-600">{{ cleanAddress }}</p>
            <p class="text-sm text-gray-600">
              <a :href="telLink" class="hover:text-(--brand-ink)">{{ business.phone }}</a>
            </p>
            <p class="text-sm">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) hover:underline font-medium">
                View on Google Maps
              </a>
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-200 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Rating {{ business.review_rating }} / 5.0 ({{ business.review_count }} Google reviews)</p>
        </div>
      </div>
    </footer>
  </div>
</template>
