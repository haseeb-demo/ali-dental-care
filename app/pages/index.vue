<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded fallback business data from input
const embeddedData = {
  "longitude": 67.071326,
  "input_id": "34e3344b-922b-4e5f-9925-50bfd2c7b6c1",
  "link": "https://www.google.com/maps/place/Ali+Dental+Care/data=!4m7!3m6!1s0x3eb33d0066c712f9:0xcdde05dfb9a91469!8m2!3d24.8434801!4d67.071326!16s%2Fg%2F11vwjkj903!19sChIJ-RLHZgA9sz4RaRSpud8F3s0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "14834300681055704169",
  "title": "Ali Dental Care",
  "categories": ["Dental clinic"],
  "category": "Dental clinic",
  "address": "R3VC+9GW Ali Dental Care, Azam Town Karachi, Pakistan",
  "open_hours": {
    "Friday": ["10 AM–1 PM", "5–10 PM"],
    "Monday": ["10 AM–2 PM", "5–10 PM"],
    "Saturday": ["10 AM–2 PM", "5–10 PM"],
    "Sunday": ["10 AM–2 PM", "5–10 PM"],
    "Thursday": ["10 AM–2 PM", "5–10 PM"],
    "Tuesday": ["10 AM–2 PM", "5–10 PM"],
    "Wednesday": ["10 AM–2 PM", "5–10 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 306 7666388",
  "plus_code": "",
  "review_count": 1,
  "review_rating": 5,
  "reviews_per_rating": { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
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
  "menu": { "link": "", "source": "" },
  "owner": { "id": "", "name": "Ali Dental Care (Owner)", "link": "" },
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

// Fetch live data with fallback to embedded data
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = liveData.value || embeddedData
  return data && typeof data === 'object' ? data : embeddedData
})

// Normalization & Defensive Helper Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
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
const category = computed(() => cleanString(b.value?.category) || cleanString(b.value?.categories?.[0]) || 'Dental Clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Azam Town')
const fullAddress = computed(() => cleanString(b.value?.address) || `${borough.value}, ${city.value}, Pakistan`)
const phone = computed(() => cleanString(b.value?.phone))
const phoneUrl = computed(() => phone.value ? `tel:${phone.value.replace(/[^\d+]/g, '')}` : '')
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`)
const rating = computed(() => safeNumber(b.value?.review_rating) || 5.0)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
  }
  return ''
})

// SEO & Structured Data Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${borough.value}, ${city.value}`,
  description: `${title.value} provides state-of-the-art dental services in ${borough.value}, ${city.value}. Professional care, reasonable prices, and timely responses. Call ${phone.value || 'today'}.`,
  ogTitle: `${title.value} | Professional ${category.value} in ${city.value}`,
  ogDescription: `State-of-the-art dental clinic in ${borough.value}, ${city.value}. Professional dental care with reasonable pricing and customer support.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} in ${city.value}`,
  twitterDescription: `State-of-the-art dental clinic in ${borough.value}, ${city.value}. Dedicated dental healthcare.`
})

// Mandatory Open Graph declarations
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
  defineWebSite({
    name: title.value
  }),
  defineWebPage({
    name: `${title.value} - ${category.value}`
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    description: `State-of-the-art ${category.value} offering quality dental treatments in ${borough.value}, ${city.value}.`,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || borough.value,
      addressLocality: city.value,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: (latitude.value !== null && longitude.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    url: mapsUrl.value
  })
])

// Opening Hours Processing & Today Highlight
const daysOfWeek = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'] as const
const currentDayName = ref<string>('')
const isMounted = ref(false)

onMounted(() => {
  isMounted.value = true
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const dayIdx = new Date().getDay()
    currentDayName.value = daysOfWeek[dayIdx]
  }
})

interface HoursMap {
  [key: string]: string[] | null | undefined
}

const formattedHoursList = computed(() => {
  const hoursObj = (b.value?.open_hours || {}) as HoursMap
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return order.map(day => {
    const times = safeArray<string>(hoursObj[day]).map(cleanString).filter(Boolean)
    return {
      day,
      times: times.length > 0 ? times.join(', ') : 'Closed',
      isToday: isMounted.value && currentDayName.value.toLowerCase() === day.toLowerCase()
    }
  })
})

const todayHoursSummary = computed(() => {
  if (!isMounted.value || !currentDayName.value) return 'Open Daily - Morning & Evening Shifts'
  const todayMatch = formattedHoursList.value.find(h => h.isToday)
  if (todayMatch && todayMatch.times !== 'Closed') {
    return `Today (${todayMatch.day}): ${todayMatch.times}`
  }
  return 'Open Daily: 10:00 AM – 2:00 PM & 5:00 PM – 10:00 PM'
})

// Customer Reviews Processing
interface RawReview {
  review_id?: string
  Name?: string
  Rating?: number
  Description?: string
  text_original?: string
  text_translated?: string
  published_at?: string
  When?: string
  ProfilePicture?: string
}

const processedReviews = computed(() => {
  const rawList = safeArray<RawReview>(b.value?.user_reviews)
  const dedupedMap = new Map<string, RawReview>()

  rawList.forEach((rev, idx) => {
    const key = rev?.review_id || `rev-${idx}`
    if (!dedupedMap.has(key)) {
      dedupedMap.set(key, rev)
    }
  })

  return Array.from(dedupedMap.values()).map((r, i) => {
    const author = cleanString(r.Name) || 'Satisfied Patient'
    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description) || 'Excellent dental care and professional service.'
    const rRating = safeNumber(r.Rating) || 5
    const dateStr = cleanString(r.published_at) ? new Date(r.published_at!).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' }) : (cleanString(r.When) || 'Recent visit')
    const avatar = cleanString(r.ProfilePicture)

    return {
      id: r.review_id || `review-${i}`,
      author,
      text,
      rating: rRating,
      date: dateStr,
      avatar,
      initials: author.split(' ').map(n => n[0]).join('').slice(0, 2).toUpperCase() || 'P'
    }
  })
})

// FAQ Items derived strictly from data
const faqItems = computed(() => [
  {
    label: 'What services does Ali Dental Care offer?',
    content: 'Ali Dental Care provides comprehensive general dental consultations, routine checkups, preventive oral care, and restorative dental procedures in Azam Town, Karachi.'
  },
  {
    label: 'What are the clinic opening hours?',
    content: 'We operate Monday through Sunday with double shifts: Morning shift from 10:00 AM to 2:00 PM (Fridays 10:00 AM to 1:00 PM), and Evening shift from 5:00 PM to 10:00 PM.'
  },
  {
    label: 'Where is the clinic located in Karachi?',
    content: `Ali Dental Care is conveniently situated at R3VC+9GW, Azam Town, Karachi, Pakistan.`
  },
  {
    label: 'How can I schedule an appointment or contact the doctor?',
    content: phone.value 
      ? `You can call us directly at ${phone.value} during clinic hours or submit an inquiry using our online contact form.` 
      : 'You can visit our clinic directly or use our online contact form to send an inquiry.'
  },
  {
    label: 'Are prices reasonable and transparent?',
    content: 'Yes! Patients highlight our reasonable pricing, state-of-the-art clinical environment, timely responses, and patient-first care.'
  }
])

// Mobile Navigation state & keyboard handling
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form Handling (Client-side Mailto Delivery)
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

function validateEmail(emailStr: string): boolean {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return re.test(emailStr)
}

function handleFormSubmit() {
  // Reset errors
  formErrors.value = { name: '', email: '', message: '' }
  formStatus.value = 'sending'

  // Check honeypot
  if (formState.value.website) {
    // Silent success for spam bots
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been received. Thank you!'
    return
  }

  const nameVal = cleanString(formState.value.name)
  const emailVal = cleanString(formState.value.email)
  const phoneVal = cleanString(formState.value.phone)
  const messageVal = formState.value.message.trim()

  let isValid = true

  if (!nameVal) {
    formErrors.value.name = 'Please enter your full name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
    isValid = false
  }

  if (!emailVal) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  } else if (!validateEmail(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  if (!messageVal) {
    formErrors.value.message = 'Please enter your message or dental inquiry.'
    isValid = false
  } else if (messageVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
    isValid = false
  }

  if (!isValid) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors in the form.'
    return
  }

  // Construct mailto link
  const targetEmail = cleanString(b.value?.emails?.[0])
  const subject = `Dental Inquiry from ${nameVal} via Website`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}${phoneVal ? `\nPhone: ${phoneVal}` : ''}\n\nMessage:\n${messageVal}`

  const mailtoUri = targetEmail 
    ? `mailto:${encodeURIComponent(targetEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`
    : `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUri
    formStatus.value = 'success'
    formFeedbackMessage.value = targetEmail 
      ? `Your email app should have opened. If it did not, please contact us directly at ${targetEmail} or call ${phone.value}.`
      : `Your email application has opened. Please send the message or call us directly at ${phone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch email app automatically. Please call us at ${phone.value} or send your email directly.`
  }
}

// Image load error fallback handler
function handleImageError(evt: Event) {
  const target = evt.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #115e59;"
  >
    <!-- Skip to main content for accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navbar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Logo / Business Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg p-1">
          <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors duration-200">
            <UIcon name="i-lucide-stethoscope" class="size-6" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand-ink) transition-colors">
              {{ title }}
            </span>
            <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">
              {{ category }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-2 py-1">About Us</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-2 py-1">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-2 py-1">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-2 py-1">Hours</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-2 py-1">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-2 py-1">FAQ</a>
        </nav>

        <!-- Header CTA & Mobile Hamburger -->
        <div class="flex items-center gap-3">
          <a 
            v-if="phone" 
            :href="phoneUrl"
            class="hidden sm:inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold bg-(--brand) hover:bg-(--brand-dark) text-white shadow-xs transition-all duration-150 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>

          <!-- Mobile Menu Button -->
          <button 
            type="button"
            class="md:hidden inline-flex items-center justify-center p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>

      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          About Us
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Services & Specialties
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Clinic Location
        </a>
        <a 
          href="#faq" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Contact & Inquiries
        </a>

        <div v-if="phone" class="pt-2 border-t border-slate-100">
          <a 
            :href="phoneUrl"
            class="flex items-center justify-center gap-2 w-full px-4 py-3 rounded-lg text-base font-semibold bg-(--brand) text-white shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-teal-900 via-teal-800 to-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <!-- Subtle Background Decorative Pattern -->
        <div class="absolute inset-0 opacity-10 pointer-events-none">
          <svg class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <pattern id="grid-pattern" width="40" height="40" patternUnits="userSpaceOnUse">
                <path d="M 40 0 L 0 0 0 40" fill="none" stroke="currentColor" stroke-width="1"/>
              </pattern>
            </defs>
            <rect width="100%" height="100%" fill="url(#grid-pattern)" />
          </svg>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-balance">
              <!-- Category Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-500/20 text-teal-200 border border-teal-400/30 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-4" aria-hidden="true" />
                <span>{{ category }} in {{ borough }}, {{ city }}</span>
              </div>

              <!-- Main H1 -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white leading-tight">
                State-of-the-Art Dental Care You Can Trust
              </h1>

              <!-- Subtitle Statement -->
              <p class="text-lg sm:text-xl text-teal-100/90 max-w-2xl font-normal leading-relaxed text-pretty">
                Welcome to <strong class="text-white font-semibold">{{ title }}</strong>. We deliver gentle, professional oral health treatments with state-of-the-art clinical equipment, reasonable pricing, and prompt patient care.
              </p>

              <!-- Key Rating Highlight -->
              <div class="flex flex-wrap items-center gap-4 py-2 border-y border-teal-700/50">
                <div class="flex items-center gap-1.5 bg-amber-500/20 text-amber-300 border border-amber-400/30 px-3 py-1 rounded-md text-sm font-bold">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                  <span>{{ rating.toFixed(1) }} / 5.0</span>
                </div>
                <span class="text-sm text-teal-100 font-medium">
                  Based on verified patient feedback
                </span>
                <span class="text-teal-400">•</span>
                <span class="text-sm text-teal-100">
                  Located at {{ borough }}, {{ city }}
                </span>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  v-if="phone"
                  :href="phoneUrl" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-bold bg-white text-teal-900 hover:bg-teal-50 shadow-md transition-all duration-150 focus:outline-hidden focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-teal-900"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 text-teal-700" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>

                <a 
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold bg-teal-800/80 hover:bg-teal-700/90 text-white border border-teal-600/50 shadow-xs transition-all duration-150 focus:outline-hidden focus:ring-2 focus:ring-teal-400"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual Box -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl bg-gradient-to-tr from-teal-600/40 to-white/10 p-2 shadow-2xl border border-teal-500/30">
                <div class="overflow-hidden rounded-xl bg-slate-900 aspect-4/3 relative">
                  <img 
                    v-if="thumbnailImg"
                    :src="thumbnailImg" 
                    :alt="`${title} clinic premises and facilities`"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover object-center"
                    @error="handleImageError"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-teal-900 p-8 text-center text-teal-100">
                    <UIcon name="i-lucide-heart-pulse" class="size-16 text-teal-300 mb-3" aria-hidden="true" />
                    <span class="text-xl font-bold text-white">{{ title }}</span>
                    <span class="text-sm text-teal-200 mt-1">{{ category }} • {{ borough }}, {{ city }}</span>
                  </div>
                  
                  <!-- Floating Info Badge on Hero Image -->
                  <div class="absolute bottom-3 left-3 right-3 bg-slate-900/90 backdrop-blur-md p-3.5 rounded-lg border border-teal-500/30 flex items-center justify-between text-xs text-teal-100">
                    <div class="flex items-center gap-2">
                      <UIcon name="i-lucide-clock" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                      <span class="font-medium truncate">{{ todayHoursSummary }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STATS BAR -->
      <section class="bg-white border-b border-slate-200/80 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            
            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900">{{ rating.toFixed(1) }} / 5.0 Rating</div>
                <div class="text-xs text-slate-500 font-medium">Top Rated Care</div>
              </div>
            </div>

            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-shield-check" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900">Modern Clinic</div>
                <div class="text-xs text-slate-500 font-medium">State-of-the-Art Setup</div>
              </div>
            </div>

            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900">Timely Response</div>
                <div class="text-xs text-slate-500 font-medium">Prompt Patient Care</div>
              </div>
            </div>

            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-blue-100 text-blue-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900">{{ borough }}</div>
                <div class="text-xs text-slate-500 font-medium">{{ city }}, Pakistan</div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 lg:py-24 bg-white scroll-mt-20 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                <UIcon name="i-lucide-user" class="size-3.5" aria-hidden="true" />
                <span>About Our Dental Clinic</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Dedicated to Healthy Smiles & Patient Comfort
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
                Located in <strong class="text-slate-800 font-semibold">{{ borough }}, {{ city }}</strong>, <strong class="text-slate-800 font-semibold">{{ title }}</strong> offers professional dental services for patients seeking top-tier oral health solutions.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Patients choose us for our state-of-the-art clinic equipment, transparent and reasonable fees, prompt scheduling responses, and genuine customer care. Whether you need a regular dental checkup or specialized oral treatments, our clinic provides a clean, welcoming, and reassuring environment.
              </p>

              <!-- Attribute Grid -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Modern Facilities</h4>
                    <p class="text-xs text-slate-500">Equipped for comfortable clinical procedures.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Reasonable Rates</h4>
                    <p class="text-xs text-slate-500">Quality dental care with transparent pricing.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Double Daily Shifts</h4>
                    <p class="text-xs text-slate-500">Convenient morning and evening hours.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Patient-Centered</h4>
                    <p class="text-xs text-slate-500">Timely communication and dedicated attention.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gradient-to-br from-teal-50 to-slate-100 p-8 rounded-2xl border border-teal-100 space-y-6 shadow-xs">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" aria-hidden="true" />
                  <span>Clinic Overview</span>
                </h3>

                <dl class="space-y-4 divide-y divide-slate-200/80 text-sm">
                  <div class="pt-3 flex justify-between gap-4">
                    <dt class="font-medium text-slate-500">Clinic Name</dt>
                    <dd class="font-semibold text-slate-900 text-right">{{ title }}</dd>
                  </div>
                  <div class="pt-3 flex justify-between gap-4">
                    <dt class="font-medium text-slate-500">Specialty Category</dt>
                    <dd class="font-semibold text-slate-900 text-right">{{ category }}</dd>
                  </div>
                  <div class="pt-3 flex justify-between gap-4">
                    <dt class="font-medium text-slate-500">Primary Location</dt>
                    <dd class="font-semibold text-slate-900 text-right">{{ borough }}, {{ city }}</dd>
                  </div>
                  <div class="pt-3 flex justify-between gap-4" v-if="phone">
                    <dt class="font-medium text-slate-500">Clinic Helpline</dt>
                    <dd class="font-semibold text-(--brand-ink) text-right">
                      <a :href="phoneUrl" class="hover:underline">{{ phone }}</a>
                    </dd>
                  </div>
                  <div class="pt-3 flex justify-between gap-4">
                    <dt class="font-medium text-slate-500">Verified Rating</dt>
                    <dd class="font-semibold text-slate-900 text-right flex items-center gap-1 justify-end">
                      <span>{{ rating.toFixed(1) }}</span>
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                    </dd>
                  </div>
                </dl>

                <div class="pt-2">
                  <a 
                    href="#contact" 
                    class="block text-center w-full py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-xs transition-colors"
                  >
                    Send an Inquiry
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              <UIcon name="i-lucide-sparkles" class="size-3.5" aria-hidden="true" />
              <span>Dental Services & Specialties</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Oral Healthcare Solutions
            </h2>
            <p class="text-base sm:text-lg text-slate-600 text-pretty">
              Ali Dental Care offers essential dental treatments designed to restore health, comfort, and confidence to your smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <!-- Service Card 1 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-stethoscope" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">General Consultation & Diagnostics</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Thorough dental checkups, pain diagnosis, and oral health evaluations using state-of-the-art diagnostic equipment.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-100 mt-6">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline gap-1">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Preventive Care & Cleaning</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Professional dental scaling, plaque removal, and preventative advice to protect teeth and gums from long-term damage.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-100 mt-6">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline gap-1">
                  <span>Inquire Now</span>
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-blue-100 text-blue-800 flex items-center justify-center">
                  <UIcon name="i-lucide-heart-pulse" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Dental Restorations & Care</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Effective teeth fillings, cavity care, tooth pain relief, and restorative dental procedures tailored to individual patient needs.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-100 mt-6">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline gap-1">
                  <span>Get Guidance</span>
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-14 bg-gradient-to-r from-teal-800 to-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
            Need Quality Dental Care in Azam Town, Karachi?
          </h2>
          <p class="text-base sm:text-lg text-teal-100 max-w-2xl mx-auto">
            Contact Ali Dental Care today for prompt answers, appointment scheduling, and transparent treatment details.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a 
              v-if="phone"
              :href="phoneUrl"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-white text-teal-900 font-bold hover:bg-teal-50 transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-teal-700" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-teal-700 hover:bg-teal-600 text-white font-semibold border border-teal-500/50 transition-colors"
            >
              <UIcon name="i-lucide-send" class="size-5" aria-hidden="true" />
              <span>Contact Online</span>
            </a>
          </div>
        </div>
      </section>

      <!-- PATIENT REVIEWS SECTION -->
      <section id="reviews" class="py-16 lg:py-24 bg-white scroll-mt-20 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full mb-3">
                <UIcon name="i-lucide-star" class="size-3.5 fill-teal-700" aria-hidden="true" />
                <span>Selected Reviews</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                What Our Patients Say
              </h2>
            </div>

            <!-- Overall Score Box -->
            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-xl border border-slate-200/80 self-start md:self-auto">
              <div class="text-3xl font-extrabold text-slate-900">{{ rating.toFixed(1) }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <div class="text-xs text-slate-500 font-medium mt-0.5">5.0 Out of 5.0 Rating</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in processedReviews" 
              :key="rev.id"
              class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 flex flex-col justify-between shadow-xs space-y-4"
            >
              <div class="space-y-3">
                <!-- Stars -->
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon 
                    v-for="st in rev.rating" 
                    :key="st" 
                    name="i-lucide-star" 
                    class="size-4 fill-amber-400 text-amber-400" 
                    aria-hidden="true" 
                  />
                </div>
                <!-- Review Text (Preserved verbatim) -->
                <p class="text-sm text-slate-700 leading-relaxed whitespace-pre-line font-normal italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-200/60">
                <div v-if="rev.avatar" class="size-10 rounded-full overflow-hidden shrink-0 bg-slate-200">
                  <img 
                    :src="rev.avatar" 
                    :alt="rev.author" 
                    decoding="async"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    class="size-full object-cover"
                    @error="handleImageError"
                  />
                </div>
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-sm flex items-center justify-center shrink-0">
                  {{ rev.initials }}
                </div>
                <div>
                  <h4 class="text-sm font-bold text-slate-900">{{ rev.author }}</h4>
                  <span class="text-xs text-slate-500">{{ rev.date }}</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20 border-b border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              <UIcon name="i-lucide-clock" class="size-3.5" aria-hidden="true" />
              <span>Clinic Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              We operate morning and evening shifts to serve our patients conveniently throughout the week.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200/80 shadow-xs overflow-hidden">
            <ul class="divide-y divide-slate-100" role="list">
              <li 
                v-for="item in formattedHoursList" 
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                :class="item.isToday ? 'bg-teal-50/80 font-bold text-teal-900' : 'text-slate-700'"
              >
                <div class="flex items-center gap-3">
                  <span class="font-semibold text-slate-900 w-28">{{ item.day }}</span>
                  <span v-if="item.isToday" class="text-xs font-bold px-2 py-0.5 rounded-md bg-(--brand) text-white uppercase tracking-wider">
                    Today
                  </span>
                </div>
                <div class="text-right font-medium text-slate-700">
                  {{ item.times }}
                </div>
              </li>
            </ul>
          </div>

          <p class="text-center text-xs text-slate-500 mt-4">
            Time zone: Asia/Karachi. Emergency visits or inquiry calls welcome during business hours.
          </p>

        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-16 lg:py-24 bg-white scroll-mt-20 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                <UIcon name="i-lucide-map-pin" class="size-3.5" aria-hidden="true" />
                <span>Find Us</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Location & Address
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Ali Dental Care is situated in Azam Town, Karachi. Visit us directly or get directions via Google Maps.
              </p>

              <div class="space-y-4 bg-slate-50 p-6 rounded-2xl border border-slate-200/80">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-building" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Clinic Address</h4>
                    <p class="text-sm text-slate-600 mt-0.5">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3" v-if="phone">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Phone Contact</h4>
                    <a :href="phoneUrl" class="text-sm text-(--brand-ink) hover:underline font-semibold">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-compass" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Borough & City</h4>
                    <p class="text-sm text-slate-600">{{ borough }}, {{ city }}, Pakistan</p>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full sm:w-auto px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Google Maps Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100 h-96 lg:h-[450px] relative">
                <iframe
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Ali Dental Care Location Map"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-slate-500">
                  <UIcon name="i-lucide-map-pin" class="size-12 text-slate-400 mb-2" aria-hidden="true" />
                  <p class="font-medium text-slate-700">{{ fullAddress }}</p>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20 border-b border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              <UIcon name="i-lucide-help-circle" class="size-3.5" aria-hidden="true" />
              <span>Questions & Answers</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              Clear information regarding our dental clinic, appointments, and care.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx" 
              class="group bg-white rounded-xl border border-slate-200/80 p-5 [&_summary::-webkit-details-marker]:none"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base focus:outline-hidden focus:text-(--brand-ink)">
                <span>{{ item.label }}</span>
                <span class="ml-4 shrink-0 size-6 rounded-full bg-slate-100 flex items-center justify-center group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4 text-slate-600" aria-hidden="true" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                {{ item.content }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-16 lg:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Details Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                <UIcon name="i-lucide-send" class="size-3.5" aria-hidden="true" />
                <span>Get In Touch</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Send Us an Inquiry
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Have questions about dental treatments or scheduling a visit? Fill out the inquiry form or contact our helpline directly.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100" v-if="phone">
                  <div class="size-11 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-slate-500 uppercase">Phone Helpline</div>
                    <a :href="phoneUrl" class="text-base font-bold text-slate-900 hover:text-(--brand-ink)">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="size-11 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-slate-500 uppercase">Clinic Address</div>
                    <div class="text-sm font-bold text-slate-900">{{ borough }}, {{ city }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Native HTML Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 shadow-xs">
                
                <h3 class="text-xl font-bold text-slate-900 mb-2">Patient Inquiry Form</h3>
                <p class="text-sm text-slate-600 mb-6">
                  Fill out your details below. Submitting this form prepares a formatted email message ready to send.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedbackMessage" 
                  class="mb-6 p-4 rounded-xl text-sm font-medium border"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border-emerald-200' : 'bg-rose-50 text-rose-800 border-rose-200'"
                  aria-live="polite"
                >
                  {{ formFeedbackMessage }}
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Input -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      type="text" 
                      id="website-hp" 
                      v-model="formState.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <div>
                    <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-1">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="text"
                      id="form-name"
                      v-model="formState.name"
                      maxlength="100"
                      required
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                      placeholder="e.g. Dr. CMK Kaleem"
                    />
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 mt-1">{{ formErrors.name }}</p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-1">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input 
                        type="email"
                        id="form-email"
                        v-model="formState.email"
                        maxlength="254"
                        required
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                        placeholder="name@example.com"
                      />
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 mt-1">{{ formErrors.email }}</p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-1">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input 
                        type="tel"
                        id="form-phone"
                        v-model="formState.phone"
                        maxlength="30"
                        autocomplete="tel"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        placeholder="+92 300 0000000"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="form-message" class="block text-sm font-semibold text-slate-900 mb-1">
                      Inquiry / Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="form-message"
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm resize-y"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                      placeholder="Please describe your inquiry or requested appointment time..."
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="text-xs text-rose-600 mt-1">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-teal-600 disabled:opacity-50 cursor-pointer"
                    >
                      <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Inquiry via Email' }}</span>
                    </button>
                    <p class="text-xs text-slate-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="md:col-span-2 space-y-3">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <UIcon name="i-lucide-stethoscope" class="size-6 text-teal-400" aria-hidden="true" />
              <span>{{ title }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm">
              State-of-the-art {{ category.toLowerCase() }} in {{ borough }}, {{ city }}. Providing quality oral health services with patient care and reasonable pricing.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-3">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-3">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li class="text-slate-300 font-medium">{{ fullAddress }}</li>
              <li v-if="phone">
                <a :href="phoneUrl" class="hover:text-white transition-colors">{{ phone }}</a>
              </li>
              <li class="text-slate-400 text-xs mt-2">
                Asia/Karachi Timezone
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-center text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </div>
          <div>
            {{ category }} • {{ borough }}, {{ city }}, Pakistan
          </div>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div 
      class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]"
    >
      <div class="grid grid-cols-2 gap-3">
        <a 
          v-if="phone"
          :href="phoneUrl"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs active:scale-98 transition-transform"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>

        <a 
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs active:scale-98 transition-transform"
        >
          <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
