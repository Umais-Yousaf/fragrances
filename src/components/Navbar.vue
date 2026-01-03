<template>
  <header class="flex justify-between items-center px-8 pb-2 pt-4 md:pb-4 md:pt-8 font-poppins relative">
    <!-- Logo -->
    <h1 class="text-3xl font-semibold text-coffee">
      <router-link to="/">Fragrances</router-link>
    </h1>

    <!-- Desktop Navigation -->
    <nav class="hidden md:flex gap-6 text-base uppercase tracking-wider relative">
      <router-link to="/" class="text-coffee font-medium hover:text-coffee-dark">Home</router-link>
      <router-link to="/services" class="hover:text-coffee-dark">Services</router-link>
      <router-link to="/about" class="hover:text-coffee-dark">About</router-link>
      <router-link to="/contact" class="hover:text-coffee-dark">Contact</router-link>
    </nav>

    <!-- Social Icons -->
    <div class="hidden md:flex gap-4 text-gray-600 text-xl">
      <FaceSmileIcon class="w-6 h-6 hover:text-coffee-dark transition" />
      <ChatBubbleOvalLeftEllipsisIcon class="w-6 h-6 hover:text-coffee-dark transition" />
      <CameraIcon class="w-6 h-6 hover:text-coffee-dark transition" />
      <PlayCircleIcon class="w-6 h-6 hover:text-coffee-dark transition" />
    </div>

    <!-- Mobile Menu Button -->
    <button
      @click="toggleMenu"
      class="md:hidden text-gray-700 text-2xl focus:outline-none"
    >
      <Bars3Icon v-if="!isOpen" class="w-8 h-8" />
      <XMarkIcon v-else class="w-8 h-8" />
    </button>

    <!-- Mobile Dropdown (Slide-in Drawer) -->
    <transition name="slide-fade">
      <div
        v-if="isOpen"
        class="fixed top-0 right-0 h-[400px] sm:h-full w-[40%] sm:w-[70%] md:hidden bg-white shadow-2xl flex flex-col items-start py-6 px-8 space-y-5 z-50 rounded-l-3xl border-l border-coffee/20 overflow-y-auto"
      >
        <!-- Close Button -->
        <button
          @click="toggleMenu"
          class="absolute top-5 right-5 text-gray-600 hover:text-coffee-dark transition"
        >
          <XMarkIcon class="w-8 h-8" />
        </button>

        <!-- Links -->
        <router-link to="/" class="hover:text-coffee-dark text-lg" @click="toggleMenu">Home</router-link>
        <router-link to="/services" class="hover:text-coffee-dark text-lg" @click="toggleMenu">Services</router-link>
        <router-link to="/about" class="hover:text-coffee-dark text-lg" @click="toggleMenu">About</router-link>
        <router-link to="/contact" class="hover:text-coffee-dark text-lg" @click="toggleMenu">Contact</router-link>

        <!-- Social Icons -->
        <div class="flex gap-5 text-gray-600 text-xl pt-6">
          <FaceSmileIcon class="w-6 h-6 hover:text-coffee-dark transition-transform transform hover:scale-110" />
          <ChatBubbleOvalLeftEllipsisIcon class="w-6 h-6 hover:text-coffee-dark transition-transform transform hover:scale-110" />
          <CameraIcon class="w-6 h-6 hover:text-coffee-dark transition-transform transform hover:scale-110" />
          <PlayCircleIcon class="w-6 h-6 hover:text-coffee-dark transition-transform transform hover:scale-110" />
        </div>
      </div>
    </transition>
  </header>

  <hr class="mx-auto my-8 border-0 h-0.5 rounded-full bg-gradient-to-r from-gray-200 via-gray-200 to-gray-200" />
</template>

<script setup>
import { ref } from 'vue'
import {
  Bars3Icon,
  XMarkIcon,
  FaceSmileIcon,
  ChatBubbleOvalLeftEllipsisIcon,
  CameraIcon,
  PlayCircleIcon,
} from '@heroicons/vue/24/solid'

const isOpen = ref(false)
const toggleMenu = () => (isOpen.value = !isOpen.value)
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600&display=swap');

.font-poppins {
  font-family: 'Poppins', sans-serif;
}

/* Slide-fade for mobile drawer */
.slide-fade-enter-active {
  transition: all 0.4s cubic-bezier(0.68, -0.55, 0.27, 1.55);
}
.slide-fade-leave-active {
  transition: all 0.3s ease-in-out;
}
.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateX(100%);
  opacity: 0;
}

/* Coffee color theme */
.text-coffee {
  color: #6f4e37;
}
.text-coffee-dark {
  color: #50382b;
}
</style>
