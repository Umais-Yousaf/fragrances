<template>
  <section class="relative overflow-hidden p-4 md:p-8">
    <!-- Carousel -->
    <div
      class="flex gap-6 transition-transform duration-700 ease-in-out"
      :class="isMobile ? 'flex-col' : 'flex-row'"
      :style="{
        transform: isMobile
          ? 'none'
          : `translateX(-${activeIndex * (100 / visibleCards)}%)`,
      }"
    >
      <!-- Slides -->
      <div
        v-for="(card, index) in cards"
        :key="index"
        class="min-w-full md:min-w-[50%] lg:min-w-[33.333%] relative group overflow-hidden rounded-xl shadow-lg"
      >
        <img
          :src="card.image"
          :alt="card.title"
          class="w-full h-[400px] md:h-[550px] object-cover transition-transform duration-500 group-hover:scale-105"
          loading="lazy"
        />

        <!-- Overlay -->
        <div
          class="absolute inset-0 bg-black/50 flex flex-col justify-center items-center opacity-100 md:opacity-0 group-hover:opacity-100 transition-opacity duration-500 p-4"
        >
          <h2
            class="text-white text-xl md:text-2xl font-semibold mb-3 text-center animate-fadeInUp"
          >
            {{ card.title }}
          </h2>

          <router-link
            :to="`/gallery/${card.slug}`"
            class="border border-white text-white px-4 py-2 uppercase tracking-wider hover:bg-white hover:text-black transition"
          >
            More Photos
          </router-link>
        </div>
      </div>
    </div>

    <!-- Navigation -->
    <button
      @click="prevSlide"
      class="hidden md:flex absolute top-1/2 left-3 -translate-y-1/2 bg-coffee/40 text-white rounded-full p-3 hover:bg-coffee/70 transition"
    >
      <ChevronLeftIcon class="w-6 h-6" />
    </button>

    <button
      @click="nextSlide"
      class="hidden md:flex absolute top-1/2 right-3 -translate-y-1/2 bg-coffee/40 text-white rounded-full p-3 hover:bg-coffee/70 transition"
    >
      <ChevronRightIcon class="w-6 h-6" />
    </button>

    <!-- Dots -->
    <div class="hidden md:flex justify-center gap-2 mt-6">
      <button
        v-for="i in Math.ceil(totalSlides / visibleCards)"
        :key="i"
        @click="goToSlide(i - 1)"
        class="w-3 h-3 rounded-full"
        :class="i - 1 === currentDot ? 'bg-coffee' : 'bg-gray-300'"
      ></button>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from "vue";
import { ChevronLeftIcon, ChevronRightIcon } from "lucide-vue-next";

// ✅ Reactive state
const activeIndex = ref(0);
const visibleCards = 3;
const isMobile = ref(false);

// ✅ Import images correctly using Vite alias (~ or @)
const natureImg = new URL("../assets/images/i (1).webp", import.meta.url).href;
const portraitImg = new URL("../assets/images/i (2).webp", import.meta.url).href;
const peopleImg = new URL("../assets/images/i (3).webp", import.meta.url).href;
const animalsImg = new URL("../assets/images/i (4).webp", import.meta.url).href;
const travelImg = new URL("../assets/images/i (5).webp", import.meta.url).href;
const architectureImg = new URL("../assets/images/i.webp", import.meta.url).href;

// ✅ Cards array
const cards = [
  { title: "Nature", slug: "nature", image: natureImg },
  { title: "Portrait", slug: "portrait", image: portraitImg },
  { title: "People", slug: "people", image: peopleImg },
  { title: "Animals", slug: "animals", image: animalsImg },
  { title: "Travel", slug: "travel", image: travelImg },
  { title: "Architecture", slug: "architecture", image: architectureImg },
];

// ✅ Computed
const totalSlides = computed(() => cards.length);
const currentDot = computed(() => Math.floor(activeIndex.value / visibleCards));

// ✅ Carousel controls
function nextSlide() {
  activeIndex.value =
    activeIndex.value < totalSlides.value - visibleCards
      ? activeIndex.value + 1
      : 0;
}

function prevSlide() {
  activeIndex.value =
    activeIndex.value > 0
      ? activeIndex.value - 1
      : totalSlides.value - visibleCards;
}

function goToSlide(index) {
  activeIndex.value = index * visibleCards;
}

// ✅ Detect mobile
onMounted(() => {
  const checkScreen = () => {
    isMobile.value = window.innerWidth <= 768;
  };
  checkScreen();
  window.addEventListener("resize", checkScreen);

  onBeforeUnmount(() => {
    window.removeEventListener("resize", checkScreen);
  });
});
</script>

<style scoped>
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fadeInUp {
  animation: fadeInUp 0.6s ease-in-out;
}

/* Always show overlay on mobile */
@media (max-width: 768px) {
  .group-hover\:opacity-100 {
    opacity: 1 !important;
  }
}
</style>
