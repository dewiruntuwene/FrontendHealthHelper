<script setup lang="ts">
import axios from "axios";
import { ref } from "vue";
import { useRouter } from "vue-router";
import { JwtPayload, jwtDecode } from "jwt-decode";

const router = useRouter();
const email = ref("");
const password = ref("");
const errorMessage = ref("");
const isSubmitting = ref(false);
const showPassword = ref(false);

interface CustomJwtPayload extends JwtPayload {
  role: string;
}

const apiUrl = import.meta.env.VITE_API_URL;

const checkToken = () => {
  const urlParams = new URLSearchParams(window.location.search);
  const token = urlParams.get("token");

  if (token) {
    try {
      const decodedToken: CustomJwtPayload = jwtDecode(token);

      if (decodedToken.exp && Date.now() >= decodedToken.exp * 1000) {
        return;
      }

      localStorage.setItem("token", token);
    } catch (error) {
      // Silent fail to avoid jarring alerts on load
      console.error("Gagal mendekode token:", error);
    }
  }
};

window.onload = checkToken;

const login = async () => {
  errorMessage.value = "";
  isSubmitting.value = true;
  try {
    const response = await axios.post(`${apiUrl}/login`, {
      email: email.value,
      password: password.value,
    });

    const token = response.data.token;

    localStorage.setItem("token", token);
    axios.defaults.headers.common["Authorization"] = `Bearer ${token}`;

    router.push("/Planner");
  } catch (error) {
    console.error("Error:", error);
    if (axios.isAxiosError(error) && error.response) {
      const status = error.response.status;
      switch (status) {
        case 400:
          errorMessage.value = "Password salah.";
          break;
        case 404:
          errorMessage.value = "Email tidak ditemukan.";
          break;
        default:
          errorMessage.value = "Terjadi kesalahan pada server.";
      }
    } else {
      errorMessage.value = "Terjadi kesalahan pada aplikasi.";
    }
  } finally {
    isSubmitting.value = false;
  }
};

const demoLogin = () => {
  const payload = { sub: 'demo', role: 'user', exp: Math.floor(Date.now() / 1000) + 60 * 60 * 24 };
  const token = `demo.${btoa(JSON.stringify(payload))}`;
  localStorage.setItem('token', token);
  axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;
  router.push('/Planner');
};
</script>

<template>
  <div class="relative min-h-screen isolate bg-gradient-to-br from-slate-50 via-slate-100 to-slate-200 dark:from-gray-950 dark:via-gray-900 dark:to-black">
    <!-- Decorative background shapes -->
    <div aria-hidden="true" class="pointer-events-none absolute inset-0 overflow-hidden">
      <div class="absolute -top-20 -left-16 h-72 w-72 rounded-full bg-blue-500/10 blur-3xl"></div>
      <div class="absolute -bottom-24 -right-16 h-80 w-80 rounded-full bg-indigo-500/10 blur-3xl"></div>
    </div>

    <div class="relative z-10 flex min-h-screen items-center justify-center px-4 py-12">
      <div class="w-full max-w-md">
        <!-- Card -->
        <div class="rounded-2xl border border-slate-200/60 bg-white/90 p-8 shadow-xl backdrop-blur dark:border-gray-800/60 dark:bg-gray-900/80">
          <!-- Brand/Header -->
          <div class="mb-8 text-center">
            <div class="mx-auto mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-gradient-to-br from-blue-600 to-indigo-600 text-white shadow-lg">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-6 w-6">
                <path d="M12 2a10 10 0 1 0 10 10A10.011 10.011 0 0 0 12 2Zm1 14.59-3.3-3.3 1.41-1.41L13 13.76l3.89-3.89 1.41 1.41Z" />
              </svg>
            </div>
            <h1 class="text-2xl font-semibold text-slate-900 dark:text-slate-100">Welcome back</h1>
            <p class="mt-1 text-sm text-slate-600 dark:text-slate-400">Sign in to your account</p>
          </div>

          <!-- Error banner -->
          <div v-if="errorMessage" class="mb-6 rounded-lg border border-red-200 bg-red-50 p-3 text-sm text-red-700 dark:border-red-900/50 dark:bg-red-950/40 dark:text-red-300" role="alert" aria-live="polite">
            {{ errorMessage }}
          </div>

          <form class="space-y-5" action="#" @submit.prevent="login" novalidate>
            <!-- Email -->
            <div>
              <label for="email" class="mb-2 block text-sm font-medium text-slate-700 dark:text-slate-300">Email</label>
              <div class="relative">
                <span class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-5 w-5">
                    <path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2Zm0 4-8 5L4 8V6l8 5 8-5Z" />
                  </svg>
                </span>
                <input
                  type="email"
                  name="email"
                  id="email"
                  v-model="email"
                  autocomplete="email"
                  required
                  class="block w-full rounded-xl border border-slate-300 bg-white px-11 py-2.5 text-slate-900 placeholder-slate-400 shadow-sm outline-none ring-0 transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-100"
                  placeholder="you@example.com"
                  aria-invalid="false"
                />
              </div>
            </div>

            <!-- Password -->
            <div>
              <div class="mb-2 flex items-center justify-between">
                <label for="password" class="block text-sm font-medium text-slate-700 dark:text-slate-300">Password</label>
                <button type="button" class="text-xs font-medium text-blue-600 hover:text-blue-700 hover:underline focus:outline-none focus:underline dark:text-blue-400" @click="showPassword = !showPassword" aria-pressed="showPassword">
                  {{ showPassword ? 'Hide' : 'Show' }}
                </button>
              </div>
              <div class="relative">
                <span class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-5 w-5">
                    <path d="M12 1a5 5 0 0 0-5 5v3H6a2 2 0 0 0-2 2v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8a2 2 0 0 0-2-2h-1V6a5 5 0 0 0-5-5Zm3 8H9V6a3 3 0 1 1 6 0Zm-3 4a2 2 0 1 1-2 2 2 2 0 0 1 2-2Z" />
                  </svg>
                </span>
                <input
                  :type="showPassword ? 'text' : 'password'"
                  name="password"
                  id="password"
                  v-model="password"
                  autocomplete="current-password"
                  required
                  class="block w-full rounded-xl border border-slate-300 bg-white px-11 py-2.5 text-slate-900 placeholder-slate-400 shadow-sm outline-none ring-0 transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-100"
                  placeholder="••••••••"
                  aria-invalid="false"
                />
              </div>
            </div>

            <!-- Submit -->
            <button
              type="submit"
              :disabled="isSubmitting"
              class="group relative inline-flex w-full items-center justify-center overflow-hidden rounded-xl bg-gradient-to-r from-blue-600 to-indigo-600 px-5 py-2.5 font-medium text-white shadow-md transition focus:outline-none focus:ring-2 focus:ring-blue-500/30 disabled:cursor-not-allowed disabled:opacity-70"
            >
              <span class="absolute inset-0 -translate-x-full bg-white/20 transition group-hover:translate-x-0"></span>
              <svg v-if="isSubmitting" class="mr-2 h-4 w-4 animate-spin" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" aria-hidden="true">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 0 1 8-8v4a4 4 0 0 0-4 4H4z"></path>
              </svg>
              <span>Login to your account</span>
            </button>

            <button type="button" @click="demoLogin" class="inline-flex w-full items-center justify-center rounded-xl border border-slate-300 bg-white px-5 py-2.5 text-sm font-medium text-slate-700 shadow-sm transition hover:bg-slate-50 focus:outline-none focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-200 dark:hover:bg-gray-700">Continue as guest</button>

            <!-- Register link -->
            <p class="text-center text-sm text-slate-600 dark:text-slate-400">
              Not registered?
              <router-link to="/Register" class="font-medium text-blue-600 hover:text-blue-700 hover:underline dark:text-blue-400">Register</router-link>
            </p>
          </form>

          <!-- Optional: Google button preserved but hidden in markup as a reference for future enablement -->
          <!--
          <button
            @click="auth"
            aria-label="Sign in with Google"
            class="mt-4 flex items-center rounded-full border border-slate-200 bg-white p-0.5 pr-4 shadow-sm dark:border-gray-700 dark:bg-gray-800"
          >
            <div class="flex h-9 w-9 items-center justify-center rounded-full bg-white">
              ... SVG ...
            </div>
            <span class="ml-2 text-sm tracking-wider text-slate-600 dark:text-slate-300">Sign in with Google</span>
          </button>
          -->
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/***** No global overrides; component-scoped only *****/
</style>
