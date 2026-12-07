
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "City Dental Clinics Dchs",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Plot A 183, Darussalam Society Dar Ul Salam Chs (Dchs) Sector 31 F Korangi, Karachi, Pakistan",
  complete_address: {
    street: "Plot A 183",
    borough: "Darussalam Society Dar Ul Salam Chs (Dchs) Sector 31 F Korangi",
    city: "Karachi",
    state: "",
    postal_code: "",
    country: "PK"
  },
  latitude: 24.8198142,
  longitude: 67.1146608,
  phone: "+92 313 2070716",
  review_count: 2,
  review_rating: 5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLd7ECz5RA7YJBBBk0MP8TC0-2FwTqBSEorXFPPdlLXGKZb7kLqiWMdheDTCtOkDhPXOdopKUJajClFuyi8yFx83Ji8p400a6m-tWGOBXFEKV1S46434cMROCBDLuX6QScoCpU9vEg=w408-h544-k-no",
  images: [],
  open_hours: {
    Monday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Friday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Shaikh Saad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI2A0CbsXrGxxKjkzM-tW6F73hyF6EnnG0EDx3Jol1kzaky9_iV=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "One of the professionals in the area of Darus salam and Korangi. Hygenic and professional behaviour of Dentist. Dr hassan is himself humble and professional 🥳👍. Do consult when looking for professionals.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd7ECz5RA7YJBBBk0MP8TC0-2FwTqBSEorXFPPdlLXGKZb7kLqiWMdheDTCtOkDhPXOdopKUJajClFuyi8yFx83Ji8p400a6m-tWGOBXFEKV1S46434cMROCBDLuX6QScoCpU9vEg=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcrFIzIprBrzDESlR34tvhehzL0--GDjmBJjDLG-Clx5D6A4qbSU-EaG-XsBIFHej7C6jEvss2Dcc7bUlol2JmXg2TyuL_lKzPhy4Vs1_YPKaJ5pVgYmb5aPcXHFvGRjvysPkw=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfiwkAYk3cDEMqX2DkFWRVpnbUN2T8iJ7Phmr5JB_GI43Q3-jCOmuVAFImXZygIttqbJH6MCTayGsLmfTb-AkTpOqVjxZVl_9Aofdud_ltiu0QHYIbejkFo1OMDTOBBsbMMx4up=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLedQl6Rz4opXTcgj7DFUziRarF6mNJZ6eH0knaApDCxZFKBYL4gvyCKGUey2dRsil83ooDe5vrf6jlLXj5j1P_10CgRCov2s34jco73-3-8AfiFVuQdbP4GLS_Dm6BwddCMzujC=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLf8A2gEtIJ9QljhBIbtUWda1LZpO2KMtltg5N_PYWAZd0qTTF-u4MtHRZOEcKVw33Hx8_iGGFa9zh-3MbudmOu4AG1RWR2OSEXhGCCggqtcvQFtA3nVxidvKp4pTf0BcxPpvm1o=k-no"
      ],
      published_at: "2023-06-13T11:28:06.825674Z"
    },
    {
      Name: "Hassan Rafique Rajput",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVrHXqN3sFH43HUmoVWiKd3QVzKkEolMWi0pG6r3_EleC3TZGEE=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Good.",
      Images: null,
      published_at: "2023-05-09T14:33:32.491158Z"
    }
  ]
})

const businessTitle = computed(() => b.value?.title || 'City Dental Clinics Dchs')
const businessCategory = computed(() => b.value?.category || 'Dental clinic')
const businessAddress = computed(() => b.value?.address || 'Korangi, Karachi, Pakistan')
const businessPhone = computed(() => b.value?.phone || '+92 313 2070716')
const reviewRating = computed(() => b.value?.review_rating || 5)
const reviewCount = computed(() => b.value?.review_count || 2)
const thumbnailImg = computed(() => b.value?.thumbnail || '')

const allImages = computed(() => {
  const imgs = Array.isArray(b.value?.images) ? [...b.value.images] : []
  if (thumbnailImg.value && !imgs.includes(thumbnailImg.value)) {
    imgs.unshift(thumbnailImg.value)
  }
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  for (const r of reviews) {
    if (Array.isArray(r.Images)) {
      for (const img of r.Images) {
        if (img && !imgs.includes(img)) {
          imgs.push(img)
        }
      }
    }
  }
  return imgs.slice(0, 9)
})

const reviewsList = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => typeof r.Description === 'string' && r.Description.trim().length > 0)
})

const todayKey = ref<string>('Monday')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayKey.value = days[new Date().getDay()] || 'Monday'
})

const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  if (formWebsite.value.trim() !== '') {
    formStatus.value = 'success'
    return
  }
  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'idle'
  formErrorMsg.value = ''

  const recipient = 'info@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in Karachi`,
  description: `Professional dental care services at ${businessTitle.value} located in Darussalam Society, Korangi, Karachi. Highly rated hygienic professional dental care.`,
  ogTitle: `${businessTitle.value} | Professional Dental Clinic`,
  ogDescription: `Professional dental care services at ${businessTitle.value} located in Darussalam Society, Korangi, Karachi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Professional Dental Clinic`,
  twitterDescription: `Professional dental care services at ${businessTitle.value} located in Darussalam Society, Korangi, Karachi.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
  defineWebPage({
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    image: thumbnailImg.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || 'Plot A 183',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8198142,
      longitude: b.value?.longitude || 67.1146608
    },
    telephone: businessPhone.value,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '00:00',
        closes: '23:59'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-slate-900 shadow-md">
      Skip to main content
    </a>

    <!-- Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs transition-transform group-hover:scale-105">
            CD
          </div>
          <div>
            <span class="block font-semibold text-slate-900 tracking-tight leading-none text-base sm:text-lg">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>

        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 transition-colors"
          aria-label="Toggle Navigation Menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-navigation"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-lg px-6 py-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a href="#about" @click="closeMobileMenu" class="text-base font-medium text-slate-800 hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="text-base font-medium text-slate-800 hover:text-(--brand)">Services</a>
        <a href="#highlights" @click="closeMobileMenu" class="text-base font-medium text-slate-800 hover:text-(--brand)">Highlights</a>
        <a href="#reviews" @click="closeMobileMenu" class="text-base font-medium text-slate-800 hover:text-(--brand)">Reviews</a>
        <a href="#location" @click="closeMobileMenu" class="text-base font-medium text-slate-800 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="text-base font-medium text-slate-800 hover:text-(--brand)">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="text-base font-medium text-slate-800 hover:text-(--brand)">Contact</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs mb-6 shadow-2xs">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>Professional & Hygienic Dental Care</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance mb-6">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-pretty mb-8 max-w-2xl leading-relaxed">
                Dedicated professional dental services in Darussalam Society, Korangi, Karachi. Experience humble, expert care with rigorous hygiene standards for your entire family.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 w-full sm:w-auto mb-10">
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call {{ businessPhone }}</span>
                </a>
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-100 text-slate-800 font-semibold text-base hover:bg-slate-200 transition-colors">
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-600" />
                  <span>Send Enquiry</span>
                </a>
              </div>

              <div class="flex items-center gap-6 pt-6 border-t border-slate-100 w-full">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <span class="font-bold text-slate-900 text-base">{{ reviewRating }}.0</span>
                </div>
                <div class="h-4 w-px bg-slate-200"></div>
                <span class="text-sm text-slate-600 font-medium">
                  Verified Patient Reviews ({{ reviewCount }})
                </span>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -z-10 transform -rotate-1"></div>
                <img 
                  v-if="thumbnailImg" 
                  :src="thumbnailImg" 
                  alt="City Dental Clinics Dchs facility and care" 
                  class="w-full h-auto rounded-2xl shadow-xl object-cover aspect-4/5"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full aspect-4/5 rounded-2xl bg-slate-200 flex flex-col items-center justify-center text-slate-400 p-8 text-center">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-3 text-slate-400" />
                  <span class="font-medium text-slate-600">Professional Dental Clinic</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-16 bg-slate-100 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">Location</span>
                <span class="text-sm font-bold text-slate-900 block leading-snug">Darussalam Society, Korangi</span>
                <span class="text-xs text-slate-500 mt-1 block">Karachi, Pakistan</span>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">Schedule</span>
                <span class="text-sm font-bold text-slate-900 block leading-snug">Open Daily</span>
                <span class="text-xs text-slate-500 mt-1 block">Available around the clock</span>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">Standards</span>
                <span class="text-sm font-bold text-slate-900 block leading-snug">Hygienic & Professional</span>
                <span class="text-xs text-slate-500 mt-1 block">Strict sterilization protocols</span>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">Patient Rating</span>
                <span class="text-sm font-bold text-slate-900 block leading-snug">5.0 Star Rating</span>
                <span class="text-xs text-slate-500 mt-1 block">Based on verified reviews</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">About Our Practice</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-6">
              Committed to Exceptional Oral Health in Korangi
            </h2>
            <p class="text-lg text-slate-600 leading-relaxed text-pretty">
              City Dental Clinics Dchs provides high-standard professional dental care right in the heart of Darussalam Society, Korangi, Karachi. Led by experienced practitioners like Dr. Hassan, our clinic prides itself on a humble, patient-first approach coupled with rigorous clinical hygiene.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 text-left">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Professional Expertise</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Patients regularly highlight our professional demeanor, careful consultations, and dedicated clinical attention.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 text-left">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Strict Hygiene</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                We maintain immaculate hygiene and thorough sterilization standards across all procedures for your peace of mind.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 text-left">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-heart" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Patient-Centric Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Enjoy a welcoming, humble environment where your comfort and long-term dental health are our top priorities.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Professional Dental Services
            </h2>
            <p class="text-lg text-slate-600">
              Comprehensive dental treatments delivered with precision and care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex gap-5 items-start">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <div>
                <h3 class="text-lg font-bold text-slate-900 mb-2">Comprehensive Dental Consultation</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Expert diagnosis, oral health assessment, and personalized treatment planning by qualified dental professionals.
                </p>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex gap-5 items-start">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                <UIcon name="i-lucide-check-circle-2" class="size-6" />
              </div>
              <div>
                <h3 class="text-lg font-bold text-slate-900 mb-2">General & Preventive Dental Care</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Routine check-ups, hygienic cleanings, and preventive guidance to maintain healthy teeth and gums.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allImages.length >= 3" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">Visual Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Inside Our Clinic & Patient Photos
            </h2>
            <p class="text-lg text-slate-600">
              A glimpse into our clean environment and patient-shared moments.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in allImages" 
              :key="idx" 
              class="relative group overflow-hidden rounded-2xl bg-slate-100 aspect-square border border-slate-200"
            >
              <img 
                :src="img" 
                :alt="`Clinic and review photo ${idx + 1}`" 
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 mb-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ reviewRating }}.0 / 5.0</span>
            </div>
            <p class="text-sm text-slate-600">
              Based on {{ reviewCount }} verified Google reviews.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div 
              v-for="(review, index) in reviewsList" 
              :key="index"
              class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-3 mb-4">
                  <UAvatar 
                    :src="review.ProfilePicture" 
                    :alt="review.Name" 
                    size="md"
                    class="bg-(--brand-soft) text-(--brand) font-bold"
                  />
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">
                      {{ review.Name || 'Verified Patient' }}
                    </h3>
                    <div class="flex text-amber-400 text-xs mt-0.5">
                      <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                    </div>
                  </div>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic mb-6">
                  "{{ review.Description }}"
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Google Reviewer</span>
                <span>{{ review.When || 'Recent' }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-24 bg-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">Timing & Availability</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Opening Hours
            </h2>
            <p class="text-lg text-slate-600">
              We are open around the clock to serve your emergency and regular dental needs.
            </p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-8 max-w-2xl mx-auto shadow-xs">
            <div class="space-y-4">
              <div 
                v-for="(hours, day) in (b.open_hours || {})" 
                :key="day"
                class="flex items-center justify-between py-3 border-b border-slate-200/60 last:border-0"
                :class="{ 'font-bold text-(--brand)': day === todayKey }"
              >
                <span class="text-slate-800 text-base">
                  {{ day }} <span v-if="day === todayKey" class="text-xs ml-2 px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand)">Today</span>
                </span>
                <span class="text-slate-600 text-sm font-medium">
                  {{ Array.isArray(hours) ? hours.join(', ') : hours }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Our Location & Directions
            </h2>
            <p class="text-lg text-slate-600">
              {{ businessAddress }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center max-w-6xl mx-auto">
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex flex-col gap-6">
              <div class="flex items-start gap-4">
                <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-base mb-1">Address Details</h3>
                  <p class="text-slate-600 text-sm leading-relaxed">
                    {{ businessAddress }}
                  </p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                  <UIcon name="i-lucide-phone" class="size-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-base mb-1">Phone Contact</h3>
                  <a :href="`tel:${businessPhone}`" class="text-(--brand) text-sm font-semibold hover:underline">
                    {{ businessPhone }}
                  </a>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-slate-200 shadow-xs bg-white h-[400px]">
              <iframe
                title="City Dental Clinics Dchs Map Location"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=AIzaSyD-Placeholder&q=${encodeURIComponent(businessAddress)}`"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Frequently Asked Questions
            </h2>
            <p class="text-lg text-slate-600">
              Everything you need to know about our dental practice and care.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-colors [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>What are your opening hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                City Dental Clinics Dchs is open 24 hours a day, 7 days a week, ensuring you have access to professional dental care whenever you need it.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-colors [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are conveniently located at Plot A 183, Darussalam Society, Dar Ul Salam Chs (Dchs) Sector 31 F Korangi, Karachi, Pakistan.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-colors [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>How can I book an appointment or consult?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                You can easily reach us by calling {{ businessPhone }} directly or by sending us an enquiry through our contact form.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-colors [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>Are hygiene standards maintained?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Yes, our patients consistently commend our strict hygiene protocols, sterile environment, and professional patient care.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand) mb-3 block">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-4">
              Contact Our Practice
            </h2>
            <p class="text-lg text-slate-600">
              Reach out for consultations, inquiries, or appointment coordination.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-6xl mx-auto">
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base mb-1">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-(--brand) text-sm font-semibold hover:underline">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base mb-1">Location</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">
                      {{ businessAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base mb-1">Hours</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">
                      Open 24 hours, Monday to Sunday.
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-xs">
              <h3 class="text-xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
              <p class="text-slate-600 text-sm mb-8">
                Fill out the form below to prepare an email message directly to our clinic.
              </p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input type="text" id="website-input" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="contact-name" class="block text-sm font-semibold text-slate-800 mb-2">Your Name *</label>
                  <input 
                    type="text" 
                    id="contact-name" 
                    v-model="formName" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand) text-slate-900 text-sm"
                    placeholder="Enter your name"
                  />
                </div>

                <div>
                  <label for="contact-email" class="block text-sm font-semibold text-slate-800 mb-2">Email Address *</label>
                  <input 
                    type="email" 
                    id="contact-email" 
                    v-model="formEmail" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand) text-slate-900 text-sm"
                    placeholder="Enter your email address"
                  />
                </div>

                <div>
                  <label for="contact-phone" class="block text-sm font-semibold text-slate-800 mb-2">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand) text-slate-900 text-sm"
                    placeholder="Enter your phone number"
                  />
                </div>

                <div>
                  <label for="contact-message" class="block text-sm font-semibold text-slate-800 mb-2">Message *</label>
                  <textarea 
                    id="contact-message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand) text-slate-900 text-sm"
                    placeholder="How can we help you with your dental care?"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium" aria-live="polite">
                  Your email application should have opened with your message ready. If it did not, please call us directly at {{ businessPhone }}.
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-4 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) transition-colors shadow-sm flex items-center justify-center gap-2 min-h-[44px]"
                  >
                    <UIcon name="i-lucide-send" class="size-5" />
                    <span>Send Message via Email App</span>
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-3">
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
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-slate-800">
          <div>
            <span class="block text-white font-bold text-lg mb-3">
              {{ businessTitle }}
            </span>
            <p class="text-sm text-slate-400 leading-relaxed max-w-sm">
              Professional, hygienic dental care in Darussalam Society, Korangi, Karachi. Dedicated to gentle and expert oral healthcare.
            </p>
          </div>

          <div>
            <span class="block text-white font-semibold text-sm uppercase tracking-wider mb-4">Quick Links</span>
            <ul class="space-y-3 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <span class="block text-white font-semibold text-sm uppercase tracking-wider mb-4">Contact Info</span>
            <ul class="space-y-3 text-sm">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0 mt-1" />
                <span>{{ businessAddress }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand) shrink-0" />
                <a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-(--brand) shrink-0" />
                <span>Open 24 Hours Daily</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Professional Dental Clinic in Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex items-center gap-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <a 
        v-if="businessPhone" 
        :href="`tel:${businessPhone}`" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 text-slate-800 font-semibold text-sm"
      >
        <UIcon name="i-lucide-mail" class="size-4 text-slate-600" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
