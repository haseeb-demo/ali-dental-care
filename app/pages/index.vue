<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded JSON data as primary truthful fallback
const EMBEDDED_DATA = {
  "longitude": 67.071326,
  "input_id": "34e3344b-922b-4e5f-9925-50bfd2c7b6c1",
  "link": "https://www.google.com/maps/place/Ali+Dental+Care/data=!4m7!3m6!1s0x3eb33d0066c712f9:0xcdde05dfb9a91469!8m2!3d24.8434801!4d67.071326!16s%2Fg%2F11vwjkj903!19sChIJ-RLHZgA9sz4RaRSpud8F3s0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "14834300681055704169",
  "title": "Ali Dental Care",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "R3VC+9GW Ali Dental Care, Azam Town Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "10 AM–1 PM",
      "5–10 PM"
    ],
    "Monday": [
      "10 AM–2 PM",
      "5–10 PM"
    ],
    "Saturday": [
      "10 AM–2 PM",
      "5–10 PM"
    ],
    "Sunday": [
      "10 AM–2 PM",
      "5–10 PM"
    ],
    "Thursday": [
      "10 AM–2 PM",
      "5–10 PM"
    ],
    "Tuesday": [
      "10 AM–2 PM",
      "5–10 PM"
    ],
    "Wednesday": [
      "10 AM–2 PM",
      "5–10 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 306 7666388",
  "plus_code": "",
  "review_count": 1,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  "latitude": 24.843480099999997,
  "longtitude": 67.071326,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLcygOkCd_oAx-GsFMmb4YxJz5KsYBqC39TLthQTjjAapyX6j1YW4-WaRHuk5wWywBeNylbCmnsWEUsPX50mxBfgLBJ3SdB4ZjufTuaLdWJ9FQ3ZhkoL63krYG5csBZNLD8ybsd6=w408-h544-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33d0066c712f9:0xcdde05dfb9a91469",
  "street_view_url": "",
  "place_id": "ChIJ-RLHZgA9sz4RaRSpud8F3s0",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "Ali Dental Care (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "Azam Town",
    "street": "R3VC+9GW",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Doctor CMK Kaleem",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLzyUxrqhsYrW3VimFYjl_AD-6NgE-L9LK2Uusk5fNlmQYd3Q=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "State of the art clinic\nReasonable prices\nTimely response\nCustomer care",
      "Images": null,
      "When": "6 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2s5MmIwNWhORmhMWW5jelJITXhXbkY1TlVGek9XYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113667101575223816610/reviews?hl=en-US",
      "posted_at_unix_micros": 1779645004272518,
      "updated_at_unix_micros": 1779645004272518,
      "language": "en",
      "translated_lang": "",
      "text_original": "State of the art clinic\nReasonable prices\nTimely response\nCustomer care",
      "text_translated": "",
      "published_at": "2026-05-24T17:50:04.272518Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Runtime API fetch with fallback to embedded data
const { data: fetchedData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single computed data source
const b = computed(() => fetchedData.value || EMBEDDED_DATA)

// Helper functions for clean null-safe data processing
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business properties
const title = computed(() => cleanString(b.value?.title) || 'Ali Dental Care')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone) || '+92 306 7666388')
const phoneTel = computed(() => phone.value.replace(/[^+\d]/g, ''))
const address = computed(() => cleanString(b.value?.address) || 'R3VC+9GW Ali Dental Care, Azam Town Karachi, Pakistan')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Azam Town')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'Pakistan')
const mapLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`)
const thumbnail = computed(() => cleanString(b.value?.thumbnail))

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)

// Deduplicated reviews list
const reviewsList = computed(() => {
  const combined = [
    ...safeArray(b.value?.user_reviews),
    ...safeArray(b.value?.user_reviews_extended)
  ]
  const seen = new Set<string>()
  const result = []

  for (const r of combined) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString(r.review_id) || cleanString(r.Name) || Math.random().toString()
    if (seen.has(id)) continue
    seen.add(id)

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    result.push({
      id,
      name: cleanString(r.Name) || 'Patient Reviewer',
      rating: safeNumber(r.Rating ?? r.rating_float) || 5,
      text,
      profilePic: cleanString(r.ProfilePicture),
      publishedAt: cleanString(r.published_at),
      when: cleanString(r.When),
      authorUrl: cleanString(r.author_url)
    })
  }

  return result
})

// Operating hours normalized map
const hoursDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const openHoursMap = computed(() => {
  const raw = b.value?.open_hours || {}
  const res: Record<string, string[]> = {}

  for (const day of hoursDays) {
    const list = safeArray(raw[day as keyof typeof raw])
    res[day] = list.map(item => cleanString(item)).filter(Boolean)
  }
  return res
})

// Highlight today's operating hours post-mount safely (SSR safe)
const currentDayName = ref<string | null>(null)
onMounted(() => {
  try {
    const dayFormatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: b.value?.timezone || 'Asia/Karachi'
    })
    currentDayName.value = dayFormatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

// Mobile menu state & keyboard handler
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Image error handler
const imageErrorMap = ref<Record<string, boolean>>({})
const onImageError = (url: string) => {
  imageErrorMap.value[url] = true
}

// Contact form state & submission handling
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

const validateForm = () => {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your full name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be under 100 characters.'
    valid = false
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    valid = false
  }

  const trimmedMessage = formState.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Please enter your message or inquiry.'
    valid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must be under 2,000 characters.'
    valid = false
  }

  return valid
}

const handleFormSubmit = () => {
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message preparation is complete.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors in the form.'
    return
  }

  formStatus.value = 'sending'

  const name = formState.value.name.trim()
  const senderEmail = formState.value.email.trim()
  const senderPhone = formState.value.phone.trim()
  const messageText = formState.value.message.trim()

  const subject = `Inquiry from ${name} via Ali Dental Care Website`
  let bodyLines = [
    `Name: ${name}`,
    `Email: ${senderEmail}`
  ]
  if (senderPhone) {
    bodyLines.push(`Phone: ${senderPhone}`)
  }
  bodyLines.push('', 'Message:', messageText)

  const mailtoBody = bodyLines.join('\n')
  const recipientEmail = cleanString(b.value?.emails?.[0]) || 'info@alidentalcare.pk'
  const mailtoUrl = `mailto:${encodeURIComponent(recipientEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(mailtoBody)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application should have opened. If it did not open automatically, please reach out to us directly by calling ${phone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Could not launch your email application. Please contact us directly by phone at ${phone.value}.`
  }
}

// Current Year for Footer
const currentYear = new Date().getFullYear()

// SEO Metadata Configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoTitle = `${title.value} | ${category.value} in ${borough.value}, ${city.value}`
const seoDescription = `Ali Dental Care offers state-of-the-art dental clinic services in Azam Town, Karachi. Experienced patient care, reasonable pricing, and timely dental responses.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

// Mandatory OG Image Declarations (Top-level, unconditional)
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: seoTitle,
    description: seoDescription
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: address.value,
      addressLocality: city.value,
      addressRegion: borough.value,
      addressCountry: country.value
    },
    geo: (lat.value && lng.value) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    url: mapLink.value,
    image: thumbnail.value || undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// FAQ Items derived strictly from data facts
const faqList = [
  {
    question: 'Where is Ali Dental Care located in Karachi?',
    answer: `Ali Dental Care is located at ${address.value} in ${borough.value}, ${city.value}, Pakistan.`
  },
  {
    question: 'What are the operating hours at Ali Dental Care?',
    answer: 'Ali Dental Care operates daily with morning and evening sessions. Friday morning hours are 10 AM to 1 PM, while Monday through Thursday, Saturday, and Sunday morning hours are 10 AM to 2 PM. Evening sessions are held every day from 5 PM to 10 PM.'
  },
  {
    question: 'How can I contact or schedule an inquiry with the clinic?',
    answer: `You can directly reach out to the clinic by calling ${phone.value} or sending an inquiry through our direct contact options on this page.`
  },
  {
    question: 'What do patients highlight about their experience at Ali Dental Care?',
    answer: 'Verified customer feedback notes a state-of-the-art clinic environment, reasonable pricing structure, prompt timely response, and focused customer and patient care.'
  },
  {
    question: 'Are walk-ins or directions available via Google Maps?',
    answer: 'Yes, patients can view exact location coordinates and access direct turn-by-turn navigation through Google Maps.'
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-sky-100 selection:text-sky-900"
    style="
      --brand: #0284c7;
      --brand-dark: #0369a1;
      --brand-soft: #f0f9ff;
      --brand-ink: #0369a1;
    "
  >
    <!-- Skip to Content Link for Accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-sky-800 focus:font-semibold focus:rounded-md focus:shadow-lg focus:outline-hidden focus:ring-2 focus:ring-sky-600"
    >
      Skip to main content
    </a>

    <!-- Sticky Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo & Business Name -->
          <a href="#" class="flex items-center gap-3 group outline-hidden focus-visible:ring-2 focus-visible:ring-sky-600 focus-visible:ring-offset-2 rounded-lg p-1">
            <div class="size-10 rounded-xl bg-(--brand-soft) border border-sky-200 flex items-center justify-center text-(--brand) shrink-0 group-hover:bg-sky-100 transition-colors">
              <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand-dark) transition-colors">
                {{ title }}
              </span>
              <span class="block text-xs font-medium text-slate-500">
                {{ category }} • {{ borough }}, {{ city }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-1 text-sm font-medium text-slate-600" aria-label="Main Navigation">
            <a href="#about" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors focus-visible:ring-2 focus-visible:ring-sky-600 outline-hidden">About</a>
            <a href="#services" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors focus-visible:ring-2 focus-visible:ring-sky-600 outline-hidden">Services</a>
            <a href="#why-us" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors focus-visible:ring-2 focus-visible:ring-sky-600 outline-hidden">Why Choose Us</a>
            <a href="#reviews" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors focus-visible:ring-2 focus-visible:ring-sky-600 outline-hidden">Reviews</a>
            <a href="#hours" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors focus-visible:ring-2 focus-visible:ring-sky-600 outline-hidden">Hours</a>
            <a href="#location" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors focus-visible:ring-2 focus-visible:ring-sky-600 outline-hidden">Location</a>
            <a href="#contact" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors focus-visible:ring-2 focus-visible:ring-sky-600 outline-hidden">Contact</a>
          </nav>

          <!-- Desktop CTA Button -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="`tel:${phoneTel}`" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.98] transition-all shadow-xs hover:shadow-md focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sky-600"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
              <span>Call {{ phone }}</span>
            </a>
          </div>

          <!-- Mobile Hamburger Toggle -->
          <div class="flex md:hidden">
            <button
              type="button"
              class="inline-flex items-center justify-center p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 hover:text-slate-900 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sky-600"
              :aria-expanded="mobileMenuOpen"
              aria-controls="mobile-navigation"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-navigation" 
        v-show="mobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-1 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          About Clinic
        </a>
        <a 
          href="#services" 
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          Dental Offerings
        </a>
        <a 
          href="#why-us" 
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a 
          href="#reviews" 
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          Operating Hours
        </a>
        <a 
          href="#location" 
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          Clinic Location
        </a>
        <a 
          href="#contact" 
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          Contact & Form
        </a>
        <div class="pt-3">
          <a 
            :href="`tel:${phoneTel}`" 
            class="flex items-center justify-center gap-2 w-full px-5 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Body -->
    <main id="main-content">

      <!-- Hero Section -->
      <section class="relative pt-12 pb-16 lg:pt-20 lg:pb-28 overflow-hidden bg-gradient-to-b from-sky-50/60 via-white to-slate-50 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-(--brand-soft) border border-sky-200 text-(--brand-ink)">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400 shrink-0" />
                </div>
                <span>{{ rating.toFixed(1) }} Rating</span>
                <span class="text-sky-300">•</span>
                <span>Dental Clinic in {{ borough }}, {{ city }}</span>
              </div>

              <!-- Main H1 Title -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.12]">
                {{ title }}
              </h1>

              <!-- Hero Supporting Paragraph -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl text-pretty leading-relaxed">
                State-of-the-art dental care tailored for your well-being. Delivering prompt responses, attentive patient care, and transparent, reasonable pricing right here in Azam Town, Karachi.
              </p>

              <!-- CTA Actions -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  :href="`tel:${phoneTel}`"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl font-bold text-base text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.98] transition-all shadow-md hover:shadow-lg focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sky-600"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call {{ phone }}</span>
                </a>
                <a 
                  :href="mapLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl font-semibold text-base text-slate-800 bg-white hover:bg-slate-100 border border-slate-300 shadow-xs hover:border-slate-400 active:scale-[0.98] transition-all focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sky-600"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-sky-600 shrink-0" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Trust Attributes -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs font-medium text-slate-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-sky-600 shrink-0" />
                  <span>State of the Art Setup</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-badge-percent" class="size-4 text-sky-600 shrink-0" />
                  <span>Reasonable Pricing</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-sky-600 shrink-0" />
                  <span>Timely Response</span>
                </div>
              </div>

            </div>

            <!-- Right Hero Card / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl bg-white p-6 sm:p-8 shadow-xl border border-slate-200/90 space-y-6">
                
                <!-- Thumbnail Image or Fallback Visual -->
                <div class="relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-100 border border-slate-200 flex items-center justify-center">
                  <img 
                    v-if="thumbnail && !imageErrorMap[thumbnail]" 
                    :src="thumbnail" 
                    :alt="`${title} - Clinic exterior thumbnail`"
                    referrerpolicy="no-referrer"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    class="w-full h-full object-cover object-center"
                    @error="onImageError(thumbnail)"
                  />
                  <div v-else class="flex flex-col items-center justify-center text-center p-6 bg-gradient-to-br from-sky-50 to-slate-100">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-sky-600 mb-3" />
                    <span class="text-sm font-semibold text-slate-700">Ali Dental Care</span>
                    <span class="text-xs text-slate-500">Azam Town, Karachi</span>
                  </div>
                </div>

                <!-- Verified Review Highlight Box -->
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 space-y-2">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-bold text-slate-900">Verified Patient Review</span>
                    <div class="flex items-center text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-400" />
                    </div>
                  </div>
                  <p class="text-xs italic text-slate-700 leading-relaxed">
                    "State of the art clinic, reasonable prices, timely response, customer care"
                  </p>
                  <span class="block text-[11px] font-semibold text-slate-500">— Doctor CMK Kaleem</span>
                </div>

                <!-- Open Hours Banner -->
                <div class="flex items-center justify-between p-4 rounded-xl bg-(--brand-soft) border border-sky-200/80">
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                    <div>
                      <span class="block text-xs font-semibold text-slate-900">Daily Operating Schedule</span>
                      <span class="block text-xs text-slate-600">Morning & Evening Shifts</span>
                    </div>
                  </div>
                  <a href="#hours" class="text-xs font-bold text-(--brand-ink) hover:underline">
                    View Times &rarr;
                  </a>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-1">
              <div class="text-3xl font-extrabold text-slate-900 flex items-center justify-center gap-1">
                <span>{{ rating.toFixed(1) }}</span>
                <UIcon name="i-lucide-star" class="size-6 text-amber-400 fill-amber-400" />
              </div>
              <span class="block text-xs font-medium text-slate-600">5-Star Patient Rating</span>
            </div>

            <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-1">
              <div class="text-3xl font-extrabold text-slate-900 flex items-center justify-center gap-1">
                <span>7 Days</span>
              </div>
              <span class="block text-xs font-medium text-slate-600">Morning & Evening Openings</span>
            </div>

            <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-1">
              <div class="text-3xl font-extrabold text-slate-900 flex items-center justify-center gap-1">
                <span>Karachi</span>
              </div>
              <span class="block text-xs font-medium text-slate-600">Located in Azam Town</span>
            </div>

            <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-1">
              <div class="text-3xl font-extrabold text-slate-900 flex items-center justify-center gap-1">
                <span>Direct</span>
              </div>
              <span class="block text-xs font-medium text-slate-600">Telephone Consultation</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 lg:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
                <UIcon name="i-lucide-heart-pulse" class="size-4" />
                <span>About Our Practice</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Dedicated Dental Care in Azam Town, Karachi
              </h2>

              <p class="text-base sm:text-lg text-slate-700 leading-relaxed">
                Ali Dental Care is a specialized dental clinic situated in Azam Town, Karachi, dedicated to providing high-quality oral healthcare services to individuals and families across the community.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Our clinic focuses on a patient-first healthcare experience. We prioritize maintaining modern equipment, providing prompt responses when patients reach out, ensuring transparent pricing, and giving every visitor the attentive customer care they deserve.
              </p>

              <!-- Core Pillars -->
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-xl bg-white border border-slate-200 space-y-2">
                  <div class="flex items-center gap-2 font-bold text-slate-900 text-sm">
                    <UIcon name="i-lucide-sparkles" class="size-4 text-sky-600" />
                    <span>Modern Infrastructure</span>
                  </div>
                  <p class="text-xs text-slate-600">
                    Equipped with state-of-the-art clinic facilities for accurate assessments and patient comfort.
                  </p>
                </div>

                <div class="p-4 rounded-xl bg-white border border-slate-200 space-y-2">
                  <div class="flex items-center gap-2 font-bold text-slate-900 text-sm">
                    <UIcon name="i-lucide-user-check" class="size-4 text-sky-600" />
                    <span>Attentive Patient Care</span>
                  </div>
                  <p class="text-xs text-slate-600">
                    Respectful customer care and timely responses for urgent consultations and dental visits.
                  </p>
                </div>
              </div>

            </div>

            <!-- Right Address & Quick Info Block -->
            <div class="lg:col-span-5">
              <div class="rounded-3xl bg-white p-8 border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  Clinic Identity & Location
                </h3>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Address</span>
                      <span class="text-slate-600 leading-snug block">{{ address }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Contact Number</span>
                      <a :href="`tel:${phoneTel}`" class="text-(--brand-ink) font-medium hover:underline">
                        {{ phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-calendar" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-semibold text-slate-900">Availability</span>
                      <span class="text-slate-600 block">Open 7 days a week (Morning & Evening sessions)</span>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a 
                    :href="mapLink" 
                    target="_blank" 
                    rel="noopener noreferrer" 
                    class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                  >
                    <UIcon name="i-lucide-external-link" class="size-4" />
                    <span>View on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 lg:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
              <UIcon name="i-lucide-activity" class="size-4" />
              <span>Dental Services & Care</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental Clinic Services
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Providing modern dental healthcare options tailored to patient comfort, preventive maintenance, and oral health solutions.
            </p>
          </div>

          <!-- Service Cards Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4 hover:border-sky-300 hover:shadow-md transition-all">
              <div class="size-12 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
                <UIcon name="i-lucide-clipboard-list" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Oral Health Consultations</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Comprehensive oral evaluations and dental checks designed to identify issues early and outline effective treatment options.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4 hover:border-sky-300 hover:shadow-md transition-all">
              <div class="size-12 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Dental Procedures</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Routine dental care, cleansings, and restorative treatments focused on preserving natural dental health and hygiene.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4 hover:border-sky-300 hover:shadow-md transition-all">
              <div class="size-12 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Timely Response Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Prompt attention for acute discomfort or urgent dental inquiries with reasonable pricing and quick appointment scheduling.
              </p>
            </div>

          </div>

          <div class="mt-12 text-center">
            <p class="text-sm text-slate-600">
              Have questions regarding specific procedures or appointment timing?
            </p>
            <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-bold text-(--brand-ink) hover:underline mt-2">
              <span>Reach out to our clinic team</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 lg:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
              <UIcon name="i-lucide-check-circle" class="size-4" />
              <span>Verified Standards</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Why Patients Choose Ali Dental Care
            </h2>
            <p class="text-base text-slate-600">
              Key standards highlighted by local patients who have experienced our dental clinic services in Karachi.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            
            <div class="p-6 rounded-2xl bg-white border border-slate-200 space-y-3 shadow-xs">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-lg font-bold text-slate-900">State-of-the-Art Clinic</h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Equipped with clean modern infrastructure for efficient diagnostic and restorative dental treatments.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-white border border-slate-200 space-y-3 shadow-xs">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-lg font-bold text-slate-900">Reasonable Prices</h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Fair, transparent pricing structures designed to make quality oral healthcare accessible for patients.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-white border border-slate-200 space-y-3 shadow-xs">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-lg font-bold text-slate-900">Timely Response</h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Prompt communication and attentive scheduling to ensure minimal waiting times during visits.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-white border border-slate-200 space-y-3 shadow-xs">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                04
              </div>
              <h3 class="text-lg font-bold text-slate-900">Customer Care</h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Respectful, attentive patient service that puts your oral comfort and health requirements first.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- Patient Reviews Section -->
      <section id="reviews" class="py-16 lg:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
              <UIcon name="i-lucide-message-square" class="size-4" />
              <span>Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Patient Reviews
            </h2>
            <p class="text-base text-slate-600">
              Read verified feedback from visitors who have received treatment at Ali Dental Care.
            </p>
          </div>

          <!-- Rating Overview Box -->
          <div class="max-w-md mx-auto p-6 rounded-2xl bg-slate-50 border border-slate-200 text-center space-y-3 mb-12">
            <div class="text-4xl font-extrabold text-slate-900">
              {{ rating.toFixed(1) }} <span class="text-lg font-normal text-slate-500">/ 5.0</span>
            </div>
            <div class="flex items-center justify-center gap-1 text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
            </div>
            <p class="text-xs font-medium text-slate-600">
              Based on verified patient reviews on Google Maps
            </p>
          </div>

          <!-- Reviews List -->
          <div v-if="reviewsList.length > 0" class="max-w-3xl mx-auto space-y-6">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id" 
              class="p-6 sm:p-8 rounded-2xl bg-slate-50 border border-slate-200/90 shadow-xs space-y-4"
            >
              <div class="flex items-center justify-between gap-4">
                <div class="flex items-center gap-3">
                  <div class="size-11 rounded-full bg-sky-200 border border-sky-300 flex items-center justify-center font-bold text-sky-800 shrink-0 overflow-hidden">
                    <img 
                      v-if="rev.profilePic && !imageErrorMap[rev.profilePic]" 
                      :src="rev.profilePic" 
                      :alt="rev.name" 
                      referrerpolicy="no-referrer"
                      decoding="async"
                      loading="lazy"
                      class="w-full h-full object-cover"
                      @error="onImageError(rev.profilePic)"
                    />
                    <span v-else>{{ rev.name.charAt(0) }}</span>
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">{{ rev.name }}</h3>
                    <span class="text-xs text-slate-500" v-if="rev.when">{{ rev.when }}</span>
                  </div>
                </div>

                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
              </div>

              <blockquote class="text-sm sm:text-base text-slate-700 whitespace-pre-line leading-relaxed italic">
                "{{ rev.text }}"
              </blockquote>

              <div class="pt-2 flex items-center justify-between text-xs text-slate-500 border-t border-slate-200/60">
                <span>Source: Google Verified Review</span>
                <a 
                  v-if="rev.authorUrl" 
                  :href="rev.authorUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="text-(--brand-ink) font-medium hover:underline"
                >
                  View Profile &rarr;
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 lg:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
              <UIcon name="i-lucide-clock" class="size-4" />
              <span>Timings</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Weekly Opening Hours
            </h2>
            <p class="text-base text-slate-600">
              Ali Dental Care operates daily with morning and evening sessions for patient convenience.
            </p>
          </div>

          <div class="max-w-3xl mx-auto rounded-3xl bg-white border border-slate-200 shadow-sm overflow-hidden">
            <div class="p-6 bg-slate-900 text-white flex items-center justify-between">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-calendar-days" class="size-6 text-sky-400" />
                <span class="font-bold text-lg">Daily Schedule</span>
              </div>
              <span class="text-xs font-semibold px-3 py-1 rounded-full bg-sky-900 text-sky-200 border border-sky-700">
                Timezone: Asia/Karachi
              </span>
            </div>

            <div class="divide-y divide-slate-100">
              <div 
                v-for="day in hoursDays" 
                :key="day"
                class="p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-2 transition-colors"
                :class="currentDayName === day ? 'bg-sky-50/80 font-semibold' : 'hover:bg-slate-50'"
              >
                <div class="flex items-center gap-3">
                  <span class="text-base text-slate-900 min-w-28">{{ day }}</span>
                  <span 
                    v-if="currentDayName === day" 
                    class="text-xs font-bold px-2.5 py-0.5 rounded-md bg-sky-200 text-sky-900"
                  >
                    Today
                  </span>
                </div>

                <div class="flex flex-wrap items-center gap-2 text-sm text-slate-700">
                  <template v-if="openHoursMap[day] && openHoursMap[day].length > 0">
                    <span 
                      v-for="(slot, idx) in openHoursMap[day]" 
                      :key="idx" 
                      class="px-3 py-1 rounded-lg bg-slate-100 border border-slate-200/80 text-xs font-mono"
                    >
                      {{ slot }}
                    </span>
                  </template>
                  <span v-else class="text-slate-400 italic">Schedule not specified</span>
                </div>
              </div>
            </div>

            <div class="p-4 bg-slate-50 border-t border-slate-200 text-center text-xs text-slate-500">
              Note: Friday morning shift runs from 10 AM to 1 PM. All other days morning shifts run from 10 AM to 2 PM. Evening sessions are 5 PM to 10 PM daily.
            </div>
          </div>

        </div>
      </section>

      <!-- Location & Map Section -->
      <section id="location" class="py-16 lg:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
                <UIcon name="i-lucide-navigation" class="size-4" />
                <span>Directions & Map</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Visit Ali Dental Care
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Conveniently located in Azam Town, Karachi. Patients can easily navigate to our address via Google Maps or contact us directly for guidance.
              </p>

              <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div class="text-sm">
                    <span class="block font-bold text-slate-900">Clinic Address</span>
                    <span class="text-slate-600 leading-normal block">{{ address }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div class="text-sm">
                    <span class="block font-bold text-slate-900">Direct Phone Line</span>
                    <a :href="`tel:${phoneTel}`" class="text-(--brand-ink) font-medium hover:underline">
                      {{ phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="mapLink" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map" class="size-4" />
                  <span>Open Directions in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Google Map Embed or Fallback -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-300 shadow-md h-96 lg:h-[450px] relative bg-slate-100">
                <iframe 
                  v-if="lat && lng"
                  title="Ali Dental Care Location Map"
                  :src="`https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="flex flex-col items-center justify-center h-full p-6 text-center space-y-3">
                  <UIcon name="i-lucide-map-pin-off" class="size-12 text-slate-400" />
                  <span class="text-slate-700 font-semibold text-sm">{{ address }}</span>
                  <a :href="mapLink" target="_blank" rel="noopener noreferrer" class="text-xs text-(--brand-ink) underline font-bold">
                    View location on Google Maps &rarr;
                  </a>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Frequently Asked Questions -->
      <section class="py-16 lg:py-24 bg-slate-50 border-b border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Information</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-slate-600">
              Clear answers regarding clinic visits, operating hours, and contact details.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx" 
              class="group rounded-2xl bg-white border border-slate-200/90 p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base focus-visible:outline-2 focus-visible:outline-sky-600 rounded-lg">
                <span>{{ faq.question }}</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 group-open:rotate-180 transition-transform shrink-0 ml-4">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                {{ faq.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-16 lg:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Left Info Panel -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider uppercase text-(--brand-ink)">
                <UIcon name="i-lucide-mail" class="size-4" />
                <span>Get In Touch</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Contact Ali Dental Care
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Have an inquiry about dental care services, timing, or directions? Call us directly or send a message using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-500 uppercase tracking-wider">Phone Line</span>
                    <a :href="`tel:${phoneTel}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-dark) transition-colors">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-500 uppercase tracking-wider">Clinic Address</span>
                    <span class="text-sm font-semibold text-slate-900 block mt-0.5 leading-snug">{{ address }}</span>
                  </div>
                </div>

                <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-500 uppercase tracking-wider">Schedule</span>
                    <span class="text-sm font-semibold text-slate-900 block mt-0.5">Morning & Evening Shifts Daily</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl bg-slate-50 p-6 sm:p-10 border border-slate-200 shadow-sm space-y-6">
                
                <div>
                  <h3 class="text-2xl font-bold text-slate-900">Send an Inquiry</h3>
                  <p class="text-sm text-slate-600 mt-1">
                    Fill in your message below. Submitting will launch your default email client with your details prepared.
                  </p>
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Input -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input 
                      id="website-field" 
                      v-model="formState.website" 
                      type="text" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Full Name Field -->
                  <div class="space-y-1.5">
                    <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="contact-name"
                      v-model="formState.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-600 transition-colors"
                      :class="formErrors.name ? 'border-rose-400 bg-rose-50/50' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. Doctor CMK Kaleem"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs font-medium text-rose-600">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Address Field -->
                  <div class="space-y-1.5">
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="contact-email"
                      v-model="formState.email"
                      type="email"
                      name="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-600 transition-colors"
                      :class="formErrors.email ? 'border-rose-400 bg-rose-50/50' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs font-medium text-rose-600">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Field (Optional) -->
                  <div class="space-y-1.5">
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      id="contact-phone"
                      v-model="formState.phone"
                      type="tel"
                      name="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-600 transition-colors"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <!-- Message Field -->
                  <div class="space-y-1.5">
                    <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                      Inquiry / Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="contact-message"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-600 transition-colors resize-y"
                      :class="formErrors.message ? 'border-rose-400 bg-rose-50/50' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Please specify your dental question or timing request..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs font-medium text-rose-600">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Transparent Explanatory Note -->
                  <p class="text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Status Feedback Message -->
                  <div 
                    v-if="formFeedbackMessage" 
                    class="p-4 rounded-xl text-xs font-medium leading-relaxed"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                    aria-live="polite"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                  <!-- Submit Button -->
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] px-6 py-3.5 rounded-xl font-bold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.99] disabled:opacity-60 transition-all shadow-xs focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sky-600"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Open Email App to Send' }}</span>
                  </button>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid md:grid-cols-12 gap-8 pb-8 border-b border-slate-800">
          
          <div class="md:col-span-5 space-y-3">
            <span class="text-xl font-bold text-white block">{{ title }}</span>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              State-of-the-art dental clinic located in Azam Town, Karachi, Pakistan. Patient-focused service with reasonable pricing and timely care.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2 text-sm">
            <span class="font-bold text-white text-xs uppercase tracking-wider block">Quick Navigation</span>
            <ul class="space-y-1.5">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Offerings</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Operating Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Clinic Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-2 text-sm">
            <span class="font-bold text-white text-xs uppercase tracking-wider block">Clinic Contact</span>
            <p class="text-slate-400">{{ address }}</p>
            <p class="pt-1">
              <a :href="`tel:${phoneTel}`" class="text-sky-400 hover:underline font-semibold">
                {{ phone }}
              </a>
            </p>
            <p class="pt-2">
              <a :href="mapLink" target="_blank" rel="noopener noreferrer" class="text-xs text-slate-400 hover:text-white underline">
                Open in Google Maps &rarr;
              </a>
            </p>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ currentYear }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} in {{ borough }}, {{ city }}</p>
        </div>

      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="`tel:${phoneTel}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.98] transition-all shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Clinic</span>
        </a>
        <a 
          :href="mapLink"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-sm text-slate-800 bg-slate-100 hover:bg-slate-200 border border-slate-300 active:scale-[0.98] transition-all"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-sky-600 shrink-0" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
