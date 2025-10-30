<script setup lang="ts">
import Navbar from "../components/Navbar.vue";
import { ref, onMounted, computed } from "vue";
import axios from "axios";

const plannerData = ref<any[]>([]);

const formatText = (text: string): string => {
  let formattedText = text.replace(/###\s([^\n]+)/g, "<h4 class='text-slate-800 dark:text-slate-100 font-semibold mb-1'>$1</h4>");
  formattedText = formattedText.replace(/-\s([^\n]+)/g, "<li class='ml-4 list-disc'>$1</li>");
  formattedText = formattedText.replace(/\n/g, "<br>");
  return formattedText;
};

const fetchPlannerData = async () => {
  const apiUrl = import.meta.env.VITE_API_URL;
  const token = localStorage.getItem("token");

  try {
    const response = await axios.get(`${apiUrl}/getplanner`, {
      headers: { Authorization: `Bearer ${token}` },
    });
    plannerData.value = response.data;
  } catch (error) {
    console.error("Error fetching planner data:", error);
  }
};

const isDemo = computed(() => {
  const token = localStorage.getItem('token') || '';
  return token.startsWith('demo.');
});

onMounted(() => {
  if (!isDemo.value) {
    fetchPlannerData();
  }
});
</script>

<template>
  <Navbar />
  <div class="min-h-screen bg-gradient-to-b from-slate-50 to-slate-100 px-4 pb-10 pt-24 dark:from-gray-950 dark:to-gray-900">
    <div class="mx-auto w-full max-w-6xl">
      <h1 class="mb-6 text-2xl font-semibold text-slate-900 dark:text-slate-100">Your Plans</h1>
      <div v-if="isDemo" class="rounded-xl border border-amber-200 bg-amber-50 p-6 text-amber-800 shadow-sm dark:border-amber-900/50 dark:bg-amber-950/40 dark:text-amber-200">Demo mode: connect backend to view planner data.</div>
      <div v-else-if="plannerData.length === 0" class="rounded-xl border border-slate-200 bg-white/80 p-6 text-slate-600 shadow-sm dark:border-gray-800 dark:bg-gray-900/70 dark:text-slate-300">Loading planner data...</div>
      <div v-else class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
        <div v-for="planner in plannerData" :key="planner.id" class="rounded-2xl border border-slate-200 bg-white/90 p-6 shadow-md transition hover:shadow-lg dark:border-gray-800 dark:bg-gray-900/80">
          <div class="mb-4 flex items-center justify-between">
            <h3 class="text-lg font-bold text-slate-900 dark:text-slate-100">Planner #{{ planner.id }}</h3>
            <span class="rounded-full bg-blue-600/10 px-3 py-1 text-xs font-medium text-blue-700 dark:bg-blue-400/10 dark:text-blue-300">Active</span>
          </div>

          <div class="mb-4">
            <h4 class="mb-2 text-sm font-semibold text-slate-700 dark:text-slate-300">Food Plan</h4>
            <div v-html="formatText(planner.food_plan)" class="text-sm leading-relaxed text-slate-700 dark:text-slate-300"></div>
          </div>

          <div>
            <h4 class="mb-2 text-sm font-semibold text-slate-700 dark:text-slate-300">Exercise Plan</h4>
            <div v-html="formatText(planner.exercise_plan)" class="text-sm leading-relaxed text-slate-700 dark:text-slate-300"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
</style>
