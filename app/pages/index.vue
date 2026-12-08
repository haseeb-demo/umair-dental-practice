<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => info.value || {})

useSeoMeta({
  title: 'Umair Dental Practice | Dental clinic in Karachi',
  description: 'Professional dental clinic in Malir City, Karachi offering expert dental care, extractions, and treatments with a 4.8 star rating.',
  ogTitle: 'Umair Dental Practice | Dental clinic in Karachi',
  ogDescription: 'Professional dental clinic in Malir City, Karachi offering expert dental care, extractions, and treatments with a 4.8 star rating.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Umair Dental Practice | Dental clinic in Karachi',
  twitterDescription: 'Professional dental clinic in Malir City, Karachi offering expert dental care, extractions, and treatments with a 4.8 star rating.'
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

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'umair@dentalpractice.local' // fallback or general email if none
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoLink

  formStatus.value = 'success'
  formMessage.value = 'Your email app should have opened. If it did not, please call us directly.'
}

const currentDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  currentDayName.value = days[d.getDay()]
})

const reviewsList = computed(() => {
  const revs = b.value?.user_reviews || []
  return Array.isArray(revs) ? revs.filter(r => r && (r.Description || r.text_original)) : []
})

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    imgs.push(...b.value.images)
  }
  for (const r of reviewsList.value) {
    if (Array.isArray(r.Images)) {
      imgs.push(...r.Images)
    }
  }
  return Array.from(new Set(imgs)).slice(0, 9)
})

const hasLocation = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude ?? b.value?.longtitude
  return lat && lon && Number.isFinite(Number(lat)) && Number.isFinite(Number(lon))
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude ?? b.value?.longtitude
  if (!lat || !lon) return ''
  return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
})

const mapExternalUrl = computed(() => {
  return b.value?.link || 'https://maps.google.com'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-neutral-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-semibold">U</span>
          <span>{{ b?.title || 'Umair Dental Practice' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a v-if="galleryImages.length >= 3" href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours & Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 hover:text-(--brand)">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-neutral-600 hover:text-neutral-900 hover:bg-neutral-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Services</a>
        <a v-if="galleryImages.length >= 3" @click="mobileMenuOpen = false" href="#gallery" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Gallery</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Hours & Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">FAQ</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Contact</a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-base font-semibold text-neutral-900">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="w-full text-center py-3 rounded-lg bg-(--brand) text-white font-medium text-sm">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-(--brand-soft) py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ b?.category || 'Professional Dental Clinic' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ b?.title || 'Umair Dental Practice' }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl">
                Providing exceptional dental care with professional clinical skills, hardworking expertise, and a patient-first environment in Karachi.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-sm">
                  Schedule an Appointment
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-6 py-3.5 rounded-xl bg-white text-neutral-800 border border-neutral-200 font-semibold text-sm hover:bg-neutral-50 transition-colors inline-flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>

              <div v-if="b?.review_rating" class="pt-6 flex items-center gap-4 border-t border-neutral-200/60 max-w-md">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
                </div>
                <div>
                  <div class="text-sm font-bold text-neutral-900">
                    {{ b.review_rating }} out of 5 stars
                  </div>
                  <div class="text-xs text-neutral-500">
                    Based on {{ b.review_count || reviewsList.length }} verified patient reviews
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-neutral-100 border border-neutral-200">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="Umair Dental Practice clinic environment" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center text-neutral-400 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-2 text-(--brand)" />
                    <span class="text-sm font-medium">Professional Dental Care</span>
                  </div>
                </div>
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-lg border border-neutral-100 hidden sm:flex items-center gap-3">
                  <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                    ✓
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-neutral-900">Zero-Pain Procedures</div>
                    <div class="text-xs text-neutral-500">Trusted patient experiences</div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-neutral-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-neutral-100">
            <div class="px-2">
              <div class="text-2xl font-bold text-neutral-900">4.8 / 5.0</div>
              <div class="text-xs text-neutral-500 mt-1">Patient Satisfaction</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold text-neutral-900">Professional</div>
              <div class="text-xs text-neutral-500 mt-1">Clinical Standards</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold text-neutral-900">Malir City</div>
              <div class="text-xs text-neutral-500 mt-1">Karachi Location</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold text-neutral-900">Evening Hours</div>
              <div class="text-xs text-neutral-500 mt-1">5:00 PM – 8:00 PM</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider text-(--brand) uppercase">
                About the Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Dedicated to your oral health and comfortable treatments
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Located in Popular Plaza, opposite the session court in Popular Villas, Malir City, Karachi, Umair Dental Practice is committed to providing reliable dental treatments in a professional and friendly environment.
              </p>
              <p class="text-neutral-600 text-base leading-relaxed">
                Patients consistently highlight the hardworking approach, skilled clinical execution, and modern instrumentation that ensures comfortable procedures such as extractions and routine care.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <div class="text-sm font-medium text-neutral-800">Skilled Clinical Care</div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <div class="text-sm font-medium text-neutral-800">Friendly Environment</div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <div class="text-sm font-medium text-neutral-800">Quality Instrumentation</div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <div class="text-sm font-medium text-neutral-800">Convenient Location</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 p-8 rounded-2xl border border-neutral-100 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Quick Practice Facts</h3>
                <ul class="space-y-4 text-sm text-neutral-600">
                  <li class="flex items-center justify-between pb-3 border-b border-neutral-200/60">
                    <span class="font-medium text-neutral-700">Category</span>
                    <span class="text-neutral-900">{{ b?.category || 'Dental Clinic' }}</span>
                  </li>
                  <li class="flex items-center justify-between pb-3 border-b border-neutral-200/60">
                    <span class="font-medium text-neutral-700">Area</span>
                    <span class="text-neutral-900">{{ b?.complete_address?.borough || 'Malir City, Karachi' }}</span>
                  </li>
                  <li class="flex items-center justify-between pb-3 border-b border-neutral-200/60">
                    <span class="font-medium text-neutral-700">Phone</span>
                    <span class="text-neutral-900">{{ b?.phone || 'Available on request' }}</span>
                  </li>
                  <li class="flex items-center justify-between pb-3 border-b border-neutral-200/60">
                    <span class="font-medium text-neutral-700">Operating Hours</span>
                    <span class="text-neutral-900">Mon–Wed, Thu, Sat (5 PM – 8 PM)</span>
                  </li>
                </ul>
                <div class="pt-2">
                  <a href="#contact" class="block w-full py-3 text-center rounded-xl bg-neutral-900 text-white font-medium text-sm hover:bg-neutral-800 transition-colors">
                    Get in Touch
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Our Dental Services
            </h2>
            <p class="text-neutral-600 text-base">
              Comprehensive dental treatments focused on patient comfort, precision, and reliable oral health maintenance.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Tooth Extractions</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Expert and careful tooth extractions performed with a focus on zero pain and optimal post-treatment recovery, as highlighted by our patients.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Routine Checkups & Scaling</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Comprehensive dental examinations, professional cleaning, and preventive guidance to keep your smile bright and healthy.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Clinical Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional diagnosis and personalized treatment planning utilizing quality dental instrumentation in a friendly clinical environment.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Practice Gallery
            </h2>
            <p class="text-neutral-600 text-base">
              A glimpse of our clinic environment and patient-shared moments.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-4/3 rounded-xl overflow-hidden bg-neutral-100 border border-neutral-200">
              <img 
                :src="img" 
                alt="Clinic or review photo" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold">
              Verified Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h2>
            <p class="text-neutral-600 text-base">
              Read what our patients have to say about their experience at Umair Dental Practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviewsList" :key="review.review_id" class="bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ review.When || 'Recent' }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-100">
                <div class="size-9 rounded-full bg-neutral-200 overflow-hidden flex items-center justify-center text-xs font-bold text-neutral-700">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" alt="Reviewer avatar" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (review.Name || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <div class="text-sm font-semibold text-neutral-900">{{ review.Name || 'Patient' }}</div>
                  <div class="text-xs text-neutral-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Hours & Location
            </h2>
            <p class="text-neutral-600 text-base">
              Visit our clinic in Malir City, Karachi during our operating hours.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <div class="lg:col-span-5 bg-neutral-50 p-8 rounded-2xl border border-neutral-200/60 space-y-6">
              <h3 class="text-xl font-bold text-neutral-900 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                <span>Operating Hours</span>
              </h3>

              <div class="space-y-3 text-sm">
                <div v-for="(times, day) in (b?.open_hours || {})" :key="day" class="flex items-center justify-between py-2 border-b border-neutral-200/60" :class="{ 'font-semibold text-(--brand)': day === currentDayName }">
                  <span class="text-neutral-700">{{ day }}</span>
                  <span class="text-neutral-900">
                    <template v-if="Array.isArray(times)">
                      {{ times.join(', ') }}
                    </template>
                    <template v-else>
                      {{ times }}
                    </template>
                  </span>
                </div>
              </div>

              <div class="pt-4 border-t border-neutral-200/60 space-y-2 text-sm text-neutral-600">
                <div class="flex items-start gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0 mt-0.5" />
                  <span>{{ b?.address || 'Shop Number 11, Popular Plaza, opposite session court, Popular Villas malir city, Karachi, 75050, Pakistan' }}</span>
                </div>
                <div v-if="b?.phone" class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand) shrink-0" />
                  <a :href="`tel:${b.phone}`" class="hover:underline text-neutral-900 font-medium">{{ b.phone }}</a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/10 rounded-2xl overflow-hidden border border-neutral-200 shadow-sm bg-neutral-100">
                <iframe 
                  v-if="hasLocation"
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Umair Dental Practice Location"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-neutral-500">
                  <UIcon name="i-lucide-map-pin" class="size-12 mb-2 text-(--brand)" />
                  <p class="text-sm">Malir City, Karachi, Pakistan</p>
                  <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center gap-1 text-sm font-semibold text-(--brand) hover:underline">
                    <span>View on Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Common questions about our practice, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open Monday through Wednesday, Thursday, and Saturday from 5:00 PM to 8:00 PM. We are closed on Friday and Sunday.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our clinic is located at Shop Number 11, Popular Plaza, opposite session court, Popular Villas Malir City, Karachi, Pakistan.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can reach us directly by phone at {{ b?.phone || '+92 331 2351078' }} or use the contact form on this page to send us an enquiry.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>What treatments do you offer?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We offer professional dental consultations, extractions, scaling, and general dental care using quality clinical instrumentation.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider text-(--brand) uppercase">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact Umair Dental Practice
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to us via phone or fill out the form, and your email application will open with your message ready to send.
              </p>

              <div class="space-y-4 pt-4 text-sm">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-neutral-900">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-neutral-600 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-neutral-900">Location</div>
                    <div class="text-neutral-600">Popular Plaza, Malir City, Karachi</div>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-neutral-900">Hours</div>
                    <div class="text-neutral-600">Mon–Wed, Thu, Sat: 5 PM – 8 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 rounded-2xl border border-neutral-200/60 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Muhammad Ali" 
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="muhammad@example.com" 
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 1234567" 
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-neutral-900">Your Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4" 
                    placeholder="I would like to inquire about booking a checkup..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  ></textarea>
                </div>

                <div class="space-y-4">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-sm disabled:opacity-50"
                  >
                    Send Enquiry via Email App
                  </button>

                  <p class="text-xs text-neutral-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm font-medium" :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-teal-50 text-teal-800 border border-teal-200'">
                    {{ formMessage }}
                  </div>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="space-y-4 md:col-span-2">
            <div class="text-lg font-bold text-white flex items-center gap-2">
              <span class="size-7 rounded-md bg-(--brand) text-white flex items-center justify-center text-xs">U</span>
              <span>{{ b?.title || 'Umair Dental Practice' }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental clinic in Malir City, Karachi offering expert treatments, extractions, and reliable oral care.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white tracking-wider uppercase">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white tracking-wider uppercase">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></li>
              <li>Karachi, Pakistan</li>
              <li>Hours: Mon–Wed, Thu, Sat (5 PM – 8 PM)</li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Umair Dental Practice' }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0">
            Professional Dental Clinic
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 flex items-center gap-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 py-3 px-4 rounded-xl bg-neutral-100 text-neutral-900 font-semibold text-center text-sm flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-center text-sm flex items-center justify-center gap-2 shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>

  </div>
</template>
