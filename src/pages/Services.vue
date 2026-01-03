<template>
  <div>
    <Navbar />
  </div>

  <section class="bg-white py-16">
    <div class="max-w-6xl mx-auto px-6 text-center">
      <!-- Title -->
      <h2 class="text-4xl font-semibold mb-4">
        <span class="border-b-2 border-coffee pb-1">Services</span>
      </h2>

     

      <!-- Services Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-10">
        <div
          v-for="service in services"
          :key="service.title"
          class="bg-gray-50 rounded-lg p-8 shadow-sm hover:shadow-md hover:scale-[1.02] transition-transform duration-300"
        >
          <component
            :is="service.icon"
            class="w-12 h-12 mx-auto text-coffee mb-4"
          />
          <h3 class="text-lg font-semibold text-gray-800 mb-2">
            {{ service.title }}
          </h3>
          <p class="text-gray-500 text-sm mb-4">
            {{ service.description }}
          </p>
          <span class="text-coffee font-semibold block">${{ service.price }}</span>
        </div>
      </div>
    </div>
  </section>

  <div>
    <Footer />
  </div>
</template>

<script setup>
import Navbar from "../components/Navbar.vue";
import Footer from "../components/Footer.vue";
import * as LucideIcons from "lucide-vue-next";

// Perfume-related services
const services = [
  {
    title: "Custom Perfume",
    icon: LucideIcons.Droplet,
    price: 50,
    description: "Create your own signature scent with expert perfumers."
  },
  {
    title: "Luxury Collection",
    icon: LucideIcons.Star,
    price: 120,
    description: "Explore our premium and rare perfume collections."
  },
  {
    title: "Gift Sets",
    icon: LucideIcons.Package,
    price: 80,
    description: "Beautifully packaged perfumes perfect for gifting."
  },
  {
    title: "Perfume Testing",
    icon: LucideIcons.TestTube,
    price: 20,
    description: "Test fragrances before buying with our in-store sampling service."
  },
  {
    title: "Online Delivery",
    icon: LucideIcons.ShoppingCart,
    price: 10,
    description: "Get your favorite perfumes delivered right to your door."
  },
  {
    title: "Custom Blending",
    icon: LucideIcons.Settings,
    price: 60,
    description: "Blend multiple fragrances into a unique personalized perfume."
  },
];
</script>

<style scoped>
section {
  font-family: "Poppins", sans-serif;
}

/* Coffee color classes */
.border-coffee {
  border-color: #6f4e37;
}
.text-coffee {
  color: #6f4e37;
}
.bg-coffee {
  background-color: #6f4e37;
}

/* Responsive underline below heading */
@media (max-width: 640px) {
  h2 span {
    font-size: 2xl;
  }
  div.w-24 {
    width: 16rem; /* make line smaller on small screens */
    margin-bottom: 6 !important;
  }
}
</style>
