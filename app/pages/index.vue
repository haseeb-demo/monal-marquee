<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

const business = {
  title: "Monal Marquee",
  category: "Wedding venue",
  categories: ["Wedding venue"],
  address: "Main Service Road, Parallel, Main Margalla Rd, NPF E 11/4 E-11, Islamabad, Pakistan",
  complete_address: {
    borough: "Golra NPF E 11/4 E-11",
    street: "Main Service Road, Parallel, Main Margalla Rd",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 315 8554785",
  review_count: 2840,
  review_rating: 4.4,
  reviews_per_rating: {
    "1": 63,
    "2": 56,
    "3": 235,
    "4": 758,
    "5": 1728
  },
  latitude: 33.694842,
  longitude: 72.9884252,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe4zL-YdDo78zB3lYivTfFAqpqPXpQIdu3SLpbdocdhr651MfwjTqVYbCXrkwjbx4S7QW1jP5PWaA-ViyTiu4YgySLFB9Zvzb-Nw52yZOemDe-BKPc8dHmrbRwMpt4yzOtCVbUFMs6CefA=w427-h240-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Monal+Marquee/data=!4m7!3m6!1s0x38dfbdde600f7e3d:0xa9dcdb21209348c!8m2!3d33.694842!4d72.9884252!16s%2Fg%2F1ptyk6rj8!19sChIJPX4PYN693zgRjDQJErLNnQo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    "Monday": ["12–9 PM"],
    "Tuesday": ["12–9 PM"],
    "Wednesday": ["12–9 PM"],
    "Thursday": ["12–9 PM"],
    "Friday": ["12–9 PM"],
    "Saturday": ["12–9 PM"],
    "Sunday": ["12–9 PM"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Tahir Muhammad",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUMQ2SJ_aK7nKlIBPCGq3UpXecYT7Q0h9PsNF1SkoGgg0dM7xJQ=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "The food was one of the best parts of my visit. Everything tasted good, and the venue had a pleasant ambiance. Unfortunately, the cleanliness did not match the quality of the food or the appearance of the venue.\nThe sitting area needed more attention, particularly the sofas. They looked dusty and unclean, and some areas appeared to need proper deep cleaning. The sofas should be professionally cleaned to remove dirt and maintain a fresh and hygienic environment.I hope the management understands that guests notice these details. Clean furniture and well-maintained seating are essential for a comfortable experience. The venue has great potential, and improving the cleaning standards would make a significant difference.",
      Images: null,
      When: "2 months ago",
      published_at: "2026-09-14T11:53:11.359301Z"
    },
    {
      Name: "Abid Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXnn9Pp0jZ5nLzlRhBNqovfK2QgLDC3lIl54TlLCvFq-RZ9oOw=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "This marque is no more. On the basis of construction and legality code, this marquee has been buildozed.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcIP9h99BuxzwzGo2Cc4oyBPFFV1LzmzOlzUTvtLSNnTQMCA7bfKoZSlBoJuMCIynvra-boFMVE6Q5NRd7iYKhElfz4ZExbQpllKWISCzdscrcPoiD2A4BhW0_5CRuaJo-x3ldUhrllcW0=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcA-nm-Sjst-d_UAV8itnbzorMuZyxMlDK7f4NZN_uIKDGuuNde6KrUGFM1uhe4G7fAJJmhlkAkp4W8dx_Gw2PNhXAjQRuuF-Gfu87K0gvZ0A-LHsMpza8hGh4AzaTUIXswyywFMQhUgM7W=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeiMt3kn0C-jQs0QOiKKH-vyhb3S_Bbph9pqudUZUXRA5-nwnosED7W5OCkOVpVcZZlji85aOlByZ8RhbtjrDkwTL20-csAuhWDAftdYjL9DT5q9nXW5TH0h4lMLqublqaI6mnye-NmhZfp=k-no"
      ],
      When: "a month ago",
      published_at: "2026-10-20T09:24:19.540756Z"
    },
    {
      Name: "Mohsin Shahzad Films & Photography",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVWrJnAxUeFnFagzVguE0dG-g45g4Vrnuy4xQJ6wo3FiOR19vgg=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "Very Disappointing Experience at Monal Marquee E-11!\n\nHonestly, my experience was extremely disappointing. The management is very poor, uncooperative, and unprofessional. The staff, from the entrance to the inside of the venue, was extremely rude and lacked basic manners and hospitality.\n\nInstead of welcoming guests and providing assistance, their attitude was completely unacceptable. The food quality was equally disappointing, with absolutely no taste or standard.\n\nA good event venue is not just about its looks; management, staff behavior, hospitality, and food quality matter the most. Unfortunately, Monal Marquee failed in all these areas.\n\nI would not recommend this place to anyone until they seriously improve their management, staff behavior, and food quality.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLckQEzUtbmcYtk7SjlGciUcq3xp40XknhIbShG6pcvY68Fj2ZIV1IGaPvtL9jr2_b09FepKdrCL_cAD6FaDkRNKLqA7Mdol5d11zb5bgIdo-YUBBn_5QEd8pzfKffAFEgs882c5F6pNMzwZ=k-no"
      ],
      When: "a month ago",
      published_at: "2026-11-04T16:27:50.252158Z"
    },
    {
      Name: "Bilal Babar Butt",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVqPZWEybMh0ug3OMhMGZhnx-wFiGkVNplxQ3CNTgqh59Kihp41=s120-c-rp-mo-ba12-br100",
      Rating: 4,
      Description: "Monal Marquee is absolutely outstanding! 👏\n\nThe food was delicious, the ambiance was beautiful, and the overall experience was top-notch. Everything was well-organized and the service was great.\n\nHighly recommended for anyone looking to host an event or just enjoy a great meal with a wonderful atmosphere. 10/10 experience!",
      Images: null,
      When: "3 months ago",
      published_at: "2026-08-29T02:49:15.824782Z"
    },
    {
      Name: "Pro Maid Services",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU6qM2bHD9rUJAPEomDjl3khBzi2rxAzx2Ac7ZteZ8yy39At0o6=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I needed a female patient attendant for my mother. They helped us find a suitable caregiver. Thank you for your support.",
      Images: null,
      When: "6 days ago",
      published_at: "2026-11-28T03:55:49.265895Z"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  description: `Discover ${business.title}, a premier ${business.category.toLowerCase()} located in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} out of 5 stars across ${business.review_count} reviews on Google.`,
  ogTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  ogDescription: `Discover ${business.title}, a premier ${business.category.toLowerCase()} located in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} out of 5 stars across ${business.review_count} reviews on Google.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  twitterDescription: `Discover ${business.title}, a premier ${business.category.toLowerCase()} located in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} out of 5 stars across ${business.review_count} reviews on Google.`
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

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

const brandStyles = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a',
}

const mobileMenuOpen = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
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
    business.complete_address.country
  ].filter(Boolean)
  return parts.join(', ')
})

const telHref = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`
})

const mapEmbedSrc = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(business.address)}&output=embed`
})

const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return [
    { stars: 5, count: per["5"], pct: (per["5"] / total) * 100 },
    { stars: 4, count: per["4"], pct: (per["4"] / total) * 100 },
    { stars: 3, count: per["3"], pct: (per["3"] / total) * 100 },
    { stars: 2, count: per["2"], pct: (per["2"] / total) * 100 },
    { stars: 1, count: per["1"], pct: (per["1"] / total) * 100 },
  ]
})

const galleryImages = computed(() => {
  const list: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    list.push({ url: business.thumbnail, alt: `${business.title} – ${business.category}` })
  }
  business.user_reviews.forEach(r => {
    if (r.Images) {
      r.Images.forEach(imgUrl => {
        list.push({ url: imgUrl, alt: `Photo shared by ${r.Name} in a Google review` })
      })
    }
  })
  return list
})

const accessibleAttributes = computed(() => {
  const attrGroup = business.about.find(g => g.id === 'accessibility')
  if (!attrGroup) return []
  return attrGroup.options.filter(o => o.enabled)
})

const validReviews = computed(() => {
  return business.user_reviews.filter(r => r.Description && r.Description.trim().length > 0)
})

const toggleReview = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement
  const container = target.closest('figure, .image-container, div')
  if (container) {
    container.remove()
  } else {
    target.style.display = 'none'
  }
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="font-serif text-xl font-medium tracking-tight text-stone-900 hover:text-(--brand) transition-colors">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#offerings" class="hover:text-stone-900 transition-colors">Offerings</a>
          <template v-if="galleryImages.length >= 3">
            <a href="#gallery" class="hover:text-stone-900 transition-colors">Gallery</a>
          </template>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#visit" class="hover:text-stone-900 transition-colors">Visit</a>
        </nav>

        <div class="hidden md:flex items-center space-x-3">
          <a
            :href="telHref"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 rounded-lg transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-stone-500" />
            Call
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          >
            Get Directions
          </a>
        </div>

        <button
          @click="mobileMenuOpen = !mobileMenuOpen"
          type="button"
          class="md:hidden p-2 text-stone-600 hover:text-stone-900 rounded-lg focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 text-base font-medium text-stone-700 hover:bg-stone-50 rounded-md"
        >
          About
        </a>
        <a
          href="#offerings"
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 text-base font-medium text-stone-700 hover:bg-stone-50 rounded-md"
        >
          Offerings
        </a>
        <a
          v-if="galleryImages.length >= 3"
          href="#gallery"
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 text-base font-medium text-stone-700 hover:bg-stone-50 rounded-md"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 text-base font-medium text-stone-700 hover:bg-stone-50 rounded-md"
        >
          Reviews
        </a>
        <a
          href="#hours"
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 text-base font-medium text-stone-700 hover:bg-stone-50 rounded-md"
        >
          Hours
        </a>
        <a
          href="#visit"
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 text-base font-medium text-stone-700 hover:bg-stone-50 rounded-md"
        >
          Visit
        </a>
        <div class="pt-2 flex flex-col space-y-2">
          <a
            :href="telHref"
            class="flex items-center justify-center w-full px-4 py-2.5 text-sm font-medium text-stone-700 bg-stone-100 rounded-lg"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-stone-500" />
            Call Venue
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-center w-full px-4 py-2.5 text-sm font-medium text-white bg-(--brand) rounded-lg"
          >
            Get Directions
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-stone-50 py-16 lg:py-24 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center space-x-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-xs font-medium">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                <span>{{ business.review_rating }} out of 5 · {{ business.review_count.toLocaleString() }} Google Reviews</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-normal tracking-tight text-stone-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg text-stone-600 max-w-2xl leading-relaxed">
                A premier {{ business.category.toLowerCase() }} situated in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Offering a spacious and pleasant ambiance for your special events and gatherings.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                >
                  Get Directions
                </a>
                <a
                  :href="telHref"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-stone-700 bg-white hover:bg-stone-50 border border-stone-300 rounded-xl transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2 text-stone-500" />
                  Call Venue
                </a>
              </div>

              <div class="flex items-center space-x-6 text-xs text-stone-500 pt-4 border-t border-stone-200">
                <div class="flex items-center space-x-1.5">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-stone-400 shrink-0" />
                  <span>{{ business.complete_address.borough }}, {{ business.complete_address.city }}</span>
                </div>
                <div v-if="todayDayName && business.open_hours[todayDayName]" class="flex items-center space-x-1.5">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-stone-400 shrink-0" />
                  <span>Today: {{ business.open_hours[todayDayName][0] }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div v-if="business.thumbnail" class="relative rounded-2xl overflow-hidden shadow-xl bg-stone-200 aspect-video lg:aspect-4/3">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-stone-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-stone-100 [&:not(:first-child)]:border-l md:[&:not(:first-child)]:border-l-0">
            <div class="px-2">
              <div class="text-2xl font-semibold text-stone-900">{{ business.review_rating }} / 5</div>
              <div class="text-xs text-stone-500 mt-1">Google Rating</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-semibold text-stone-900">{{ business.review_count.toLocaleString() }}</div>
              <div class="text-xs text-stone-500 mt-1">Verified Reviews</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-semibold text-stone-900">{{ business.category }}</div>
              <div class="text-xs text-stone-500 mt-1">Primary Category</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-semibold text-stone-900">Islamabad</div>
              <div class="text-xs text-stone-500 mt-1">Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-space space-y-4">
            <h2 class="text-3xl font-serif text-stone-900 text-center">About {{ business.title }}</h2>
            <p class="text-stone-600 text-lg leading-relaxed text-center">
              Located along the Main Service Road in {{ business.complete_address.borough }}, {{ business.complete_address.city }}, {{ business.title }} serves as a prominent local venue dedicated to hosting weddings and significant social gatherings.
            </p>

            <div v-if="accessibleAttributes.length > 0" class="pt-8">
              <h3 class="text-sm font-semibold uppercase tracking-wider text-stone-400 text-center mb-4">Accessibility & Facilities</h3>
              <div class="flex flex-wrap justify-center gap-2">
                <UBadge
                  v-for="attr in accessibleAttributes"
                  :key="attr.name"
                  color="neutral"
                  variant="subtle"
                  class="px-3 py-1.5 text-stone-700 bg-stone-100 rounded-lg text-sm"
                >
                  <UIcon name="i-lucide-check" class="w-4 h-4 mr-1.5 text-(--brand)" />
                  {{ attr.name }}
                </UBadge>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Offerings / Services Section -->
      <section id="offerings" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-3xl font-serif text-stone-900">Venue Offerings & Categories</h2>
            <p class="text-stone-600">Specialized event space designed for memorable celebrations.</p>
          </div>

          <div class="max-w-md mx-auto bg-white rounded-2xl p-8 border border-stone-200 shadow-xs text-center space-y-4">
            <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mx-auto">
              <UIcon name="i-lucide-globe" class="w-6 h-6" />
            </div>
            <h3 class="text-xl font-medium text-stone-900">{{ business.category }}</h3>
            <p class="text-stone-600 text-sm">
              Spacious marquee setup suitable for wedding ceremonies, receptions, and large-scale celebrations in Islamabad.
            </p>
            <div class="pt-2">
              <a
                :href="directionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center text-sm font-medium text-(--brand) hover:underline"
              >
                Plan your visit <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-3xl font-serif text-stone-900">Venue & Guest Photos</h2>
            <p class="text-stone-600">Photos shared by guests and visitors on Google.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <figure
              v-for="(img, idx) in galleryImages.slice(0, 9)"
              :key="idx"
              class="relative rounded-xl overflow-hidden bg-stone-100 aspect-4/3 shadow-xs"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                decoding="async"
                @error="handleImageError"
              />
            </figure>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Review Themes Section -->
      <section class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-3xl font-serif text-stone-900">Guest Perspectives</h2>
            <p class="text-stone-600">Insights drawn directly from verified Google reviews.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <h3 class="text-lg font-medium text-stone-900">Ambiance & Space</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Reviewers frequently highlight the beautiful atmosphere and pleasant physical setup of the venue for large gatherings.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-10 h-10 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center">
                <UIcon name="i-lucide-check" class="w-5 h-5" />
              </div>
              <h3 class="text-lg font-medium text-stone-900">Accessibility</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                The venue features wheelchair-accessible entrances, parking lots, restrooms, and seating accommodations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl font-serif text-stone-900">Ratings & Reviews</h2>
              <div class="flex items-baseline space-x-3">
                <span class="text-5xl font-bold tracking-tight text-stone-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                  </div>
                  <span class="text-sm text-stone-500 mt-1 block">Based on {{ business.review_count.toLocaleString() }} Google reviews</span>
                </div>
              </div>

              <!-- Rating breakdown bars -->
              <div class="space-y-2 pt-2">
                <div v-for="row in ratingDistribution" :key="row.stars" class="flex items-center text-xs text-stone-600">
                  <span class="w-8">{{ row.stars }} star</span>
                  <div class="flex-1 mx-3 h-2 bg-stone-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${row.pct}%` }"></div>
                  </div>
                  <span class="w-10 text-right text-stone-400">{{ row.count }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div v-for="(review, index) in validReviews" :key="review.review_id || index" class="bg-stone-50 p-6 rounded-2xl border border-stone-200 space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-medium text-stone-900 text-sm">{{ review.Name }}</div>
                      <div class="text-xs text-stone-500">{{ review.When }}</div>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>

                <p
                  class="text-stone-700 text-sm whitespace-pre-line leading-relaxed"
                  :class="{ 'line-clamp-3': !expandedReviews[index] }"
                >
                  {{ review.Description }}
                </p>

                <button
                  v-if="review.Description.length > 200"
                  @click="toggleReview(index)"
                  class="text-xs font-medium text-(--brand) hover:underline focus:outline-hidden"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read more' }}
                </button>

                <div v-if="review.Images && review.Images.length > 0" class="flex space-x-2 pt-2">
                  <img
                    v-for="(imgUrl, imgIdx) in review.Images"
                    :key="imgIdx"
                    :src="imgUrl"
                    alt="Customer review photo"
                    class="w-16 h-16 object-cover rounded-lg bg-stone-200"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    decoding="async"
                    @error="handleImageError"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <h2 class="text-3xl font-serif text-stone-900">Opening Hours</h2>
            <p class="text-stone-600">Standard operating hours for {{ business.title }}.</p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200 overflow-hidden shadow-xs">
            <div
              v-for="(hoursList, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-stone-100 last:border-b-0 text-sm"
              :class="{ 'bg-(--brand-soft) font-medium text-(--brand-ink)': todayDayName === day }"
            >
              <div class="flex items-center space-x-2">
                <span>{{ day }}</span>
                <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 bg-(--brand) text-white rounded-full">Today</span>
              </div>
              <div class="text-stone-600">
                <span v-for="(range, rIdx) in hoursList" :key="rIdx">{{ range }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="visit" class="py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl font-serif text-stone-900">Visit Us</h2>
              <p class="text-stone-600 leading-relaxed">
                {{ cleanAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start space-x-3 text-stone-600">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-stone-400 mt-0.5 shrink-0" />
                  <span>{{ business.address }}</span>
                </div>
                <div class="flex items-center space-x-3 text-stone-600">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-stone-400 shrink-0" />
                  <a :href="telHref" class="hover:text-stone-900 transition-colors">{{ business.phone }}</a>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                >
                  Get Directions
                </a>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 rounded-xl transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                >
                  View on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-xl border border-stone-200 aspect-16/9 bg-stone-100">
                <iframe
                  :src="mapEmbedSrc"
                  :title="`Map showing ${business.title}`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-stone-800">
          <div class="md:col-span-6 space-y-4">
            <span class="text-xl font-serif font-medium text-white">{{ business.title }}</span>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Premier {{ business.category.toLowerCase() }} located in {{ business.complete_address.borough }}, {{ business.complete_address.city }}.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h3 class="text-sm font-medium text-white uppercase tracking-wider">Navigation</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#offerings" class="hover:text-white transition-colors">Offerings</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#visit" class="hover:text-white transition-colors">Visit</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h3 class="text-sm font-medium text-white uppercase tracking-wider">Contact</h3>
            <ul class="space-y-2 text-sm">
              <li><a :href="telHref" class="hover:text-white transition-colors">{{ business.phone }}</a></li>
              <li><a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps Listing</a></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <div>&copy; {{ currentYear }} {{ business.title }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0">
            Powered by verified Google Maps data.
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
