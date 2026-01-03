<template>
  <div>
    <Navbar />

    <section class="font-poppins text-gray-800 bg-white py-20 px-6">
      <!-- Heading -->
      <div class="text-center mb-16">
        <h2 class="text-4xl font-semibold mb-2">About Us</h2>
        <div class="w-20 h-1 bg-coffee mx-auto"></div>
      </div>

      <!-- Mission Section -->
      <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-10 items-center mb-20">
        <!-- Image -->
        <div class="flex justify-center">
          <img
            :src="missionImage"
            alt="Our Mission"
            class="w-full max-w-md h-auto object-contain rounded-lg shadow-md"
          />
        </div>

        <!-- Text -->
        <div>
          <h3 class="text-2xl font-semibold mb-4">Our Mission</h3>
          <p class="text-gray-600 leading-relaxed">
            At PerfumeCo, our mission is to craft unforgettable fragrances that capture
            emotions and memories. We carefully select premium ingredients and blend
            them with artistry and precision to create unique perfumes for every personality.
            From signature scents to luxurious gift collections, we bring the world of fragrance
            to life in every bottle.
          </p>
        </div>
      </div>

      <!-- Team Section -->
      <div class="max-w-5xl mx-auto text-center md:mt-12">
        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-12">
          <div
            v-for="(member, index) in team"
            :key="index"
            class="flex flex-col items-center"
          >
            <img
              :src="member.image"
              :alt="member.name"
              class="w-40 h-40 object-cover rounded-full mb-5 shadow-md"
            />
            <h4 class="text-lg font-semibold mb-2">{{ member.name }}</h4>
            <p class="text-gray-600 text-sm mb-4 leading-relaxed max-w-xs">
              {{ member.bio }}
            </p>
            <div class="flex gap-4">
              <a
                v-for="(icon, i) in member.social"
                :key="i"
                :href="icon.link"
                class="text-coffee hover:text-coffee-dark transition-colors"
              >
                <component :is="icon.icon" class="w-5 h-5" />
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <Footer />
  </div>
</template>

<script setup>
import Navbar from "../components/Navbar.vue";
import Footer from "../components/Footer.vue";
import { TwitterIcon, FacebookIcon, InstagramIcon } from "lucide-vue-next";

// ✅ Use Vite-compatible imports for images in src/assets
const missionImage = new URL("../assets/people1.png", import.meta.url).href;
const jean = new URL("../assets/jean.jpg", import.meta.url).href;
const claire = new URL("../assets/claire.jpg", import.meta.url).href;
const john = new URL("../assets/john.jpg", import.meta.url).href;

// Team data
const team = [
  {
    name: "Jean Smith",
    bio: "Jean is our master perfumer, creating unique fragrances that tell a story.",
    image: jean,
    social: [
      { icon: TwitterIcon, link: "#" },
      { icon: FacebookIcon, link: "#" },
      { icon: InstagramIcon, link: "#" },
    ],
  },
  {
    name: "Claire Smith",
    bio: "Claire manages our perfume collections and ensures the highest quality products.",
    image: claire,
    social: [
      { icon: TwitterIcon, link: "#" },
      { icon: FacebookIcon, link: "#" },
      { icon: InstagramIcon, link: "#" },
    ],
  },
  {
    name: "John Smith",
    bio: "John specializes in blending scents and developing exclusive perfume lines.",
    image: john,
    social: [
      { icon: TwitterIcon, link: "#" },
      { icon: FacebookIcon, link: "#" },
      { icon: InstagramIcon, link: "#" },
    ],
  },
];
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600&display=swap");

.font-poppins {
  font-family: "Poppins", sans-serif;
}

/* Coffee color theme */
.bg-coffee {
  background-color: #6f4e37;
}
.text-coffee {
  color: #6f4e37;
}
.text-coffee-dark {
  color: #50382b;
}
</style>
