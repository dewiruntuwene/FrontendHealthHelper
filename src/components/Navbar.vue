<template>
  <div>
    <nav class="fixed top-0 z-50 w-full border-b border-slate-200/60 bg-white/80 shadow-sm backdrop-blur dark:border-gray-800/60 dark:bg-gray-900/70">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4">
        <!-- Mobile -->
        <div class="p-1 sm:hidden">
          <button @click="toggleSidebar" id="hamburgerButton" class="inline-flex items-center justify-center rounded-lg p-2 text-slate-600 hover:bg-slate-100 focus:outline-none dark:text-slate-300 dark:hover:bg-gray-800" aria-label="Open menu">
            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
          </button>
        </div>

        <!-- Sidebar -->
        <div :class="['fixed top-0 left-0 z-50 h-full w-64 transform border-r border-slate-200 bg-white p-4 shadow transition-transform dark:border-gray-800 dark:bg-gray-900', isSidebarOpen ? 'translate-x-0' : '-translate-x-full']">
          <div class="mb-4 flex items-center justify-between">
            <span class="text-base font-semibold text-slate-800 dark:text-slate-200">Menu</span>
            <button @click="toggleSidebar" class="rounded p-1 text-slate-500 hover:bg-slate-100 focus:outline-none dark:text-slate-400 dark:hover:bg-gray-800" aria-label="Close menu">
              <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
          <nav aria-label="Sidebar navigation" class="space-y-2">
            <button class="text-left text-blue-600 hover:underline" @click="logout">Logout</button>
          </nav>
        </div>

        <!-- Brand -->
        <div class="flex-shrink-0">
          <router-link to="/" class="text-xl font-bold text-slate-900 hover:opacity-90 dark:text-slate-100">Health Checker</router-link>
        </div>

        <!-- Links -->
        <div class="hidden md:block">
          <div class="ml-10 flex items-baseline space-x-6">
            <router-link to="/Planner" class="text-slate-700 hover:text-slate-900 dark:text-slate-300 dark:hover:text-white">Dashboard</router-link>
            <router-link to="/Chat" class="text-slate-700 hover:text-slate-900 dark:text-slate-300 dark:hover:text-white">Konsultasi</router-link>
            <router-link to="/Profile" class="text-slate-700 hover:text-slate-900 dark:text-slate-300 dark:hover:text-white">Account</router-link>
            <button @click="logout" class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm text-slate-700 hover:bg-slate-100 dark:border-gray-700 dark:text-slate-200 dark:hover:bg-gray-800">Logout</button>
          </div>
        </div>

        <div class="flex items-center md:hidden">
          <button @click="logout" class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm text-slate-700 hover:bg-slate-100 dark:border-gray-700 dark:text-slate-200 dark:hover:bg-gray-800">Logout</button>
        </div>
      </div>
    </nav>
  </div>
</template>

<script setup lang="ts">
import axios from "axios";
import { ref } from "vue";

const isSidebarOpen = ref(false);
const apiUrl = import.meta.env.VITE_API_URL;

const toggleSidebar = () => {
  isSidebarOpen.value = !isSidebarOpen.value;
};

const logout = async () => {
  const token = localStorage.getItem("token");
  if (!token) return;
  try {
    const response = await axios.delete(`${apiUrl}/logout`, {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (response.status === 200) {
      localStorage.removeItem("token");
      window.location.href = "/";
    }
  } catch (error) {
    console.error("Logout error:", error);
  }
};
</script>

<style scoped>
</style>
