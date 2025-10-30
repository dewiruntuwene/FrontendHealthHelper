<script setup lang="ts">
import { ref } from "vue";
import axios from "axios";

const username = ref("");
const email = ref("");
const password = ref("");
const confpassword = ref("");
const registrationSuccess = ref(false);
const userExists = ref(false);
const errorMessage = ref("");
const isSubmitting = ref(false);
const showPassword = ref(false);
const showConfPassword = ref(false);

const apiUrl = import.meta.env.VITE_API_URL;

const register = async () => {
  errorMessage.value = "";
  registrationSuccess.value = false;
  userExists.value = false;
  isSubmitting.value = true;
  try {
    const data = {
      username: username.value,
      email: email.value,
      password: password.value,
      confpassword: confpassword.value,
    };

    const response = await axios.post(`${apiUrl}/register`, data);
    console.log("Response:", response.data);

    registrationSuccess.value = true;
  } catch (error: any) {
    console.error("Error:", error);
    if (axios.isAxiosError(error) && error.response) {
      if (error.response.status === 409) {
        userExists.value = true;
        errorMessage.value = "Pengguna sudah terdaftar.";
      } else {
        errorMessage.value = "Terjadi kesalahan saat registrasi.";
      }
    } else {
      errorMessage.value = "Terjadi kesalahan pada aplikasi.";
    }
  } finally {
    isSubmitting.value = false;
  }
};
</script>

<template>
  <div class="relative min-h-screen isolate bg-gradient-to-br from-slate-50 via-slate-100 to-slate-200 dark:from-gray-950 dark:via-gray-900 dark:to-black">
    <div aria-hidden="true" class="pointer-events-none absolute inset-0 overflow-hidden">
      <div class="absolute -top-20 -left-16 h-72 w-72 rounded-full bg-blue-500/10 blur-3xl"></div>
      <div class="absolute -bottom-24 -right-16 h-80 w-80 rounded-full bg-indigo-500/10 blur-3xl"></div>
    </div>

    <div class="relative z-10 flex min-h-screen items-center justify-center px-4 py-12">
      <div class="w-full max-w-md">
        <div class="rounded-2xl border border-slate-200/60 bg-white/90 p-8 shadow-xl backdrop-blur dark:border-gray-800/60 dark:bg-gray-900/80">
          <div class="mb-8 text-center">
            <div class="mx-auto mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-gradient-to-br from-blue-600 to-indigo-600 text-white shadow-lg">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-6 w-6">
                <path d="M12 2a10 10 0 1 0 10 10A10.011 10.011 0 0 0 12 2Zm1 14.59-3.3-3.3 1.41-1.41L13 13.76l3.89-3.89 1.41 1.41Z" />
              </svg>
            </div>
            <h1 class="text-2xl font-semibold text-slate-900 dark:text-slate-100">Create your account</h1>
            <p class="mt-1 text-sm text-slate-600 dark:text-slate-400">Join us to get started</p>
          </div>

          <div v-if="errorMessage || userExists" class="mb-6 rounded-lg border border-red-200 bg-red-50 p-3 text-sm text-red-700 dark:border-red-900/50 dark:bg-red-950/40 dark:text-red-300" role="alert" aria-live="polite">
            {{ errorMessage || 'Pengguna sudah terdaftar.' }}
          </div>

          <div v-if="registrationSuccess" class="mb-6 rounded-lg border border-emerald-200 bg-emerald-50 p-3 text-sm text-emerald-700 dark:border-emerald-900/50 dark:bg-emerald-950/40 dark:text-emerald-300" role="status" aria-live="polite">
            Registrasi berhasil! Silakan <router-link to="/Login" class="underline">login</router-link>.
          </div>

          <form class="space-y-5" action="#" @submit.prevent="register" novalidate>
            <div>
              <label for="username" class="mb-2 block text-sm font-medium text-slate-700 dark:text-slate-300">Username</label>
              <input
                type="text"
                name="username"
                id="username"
                v-model="username"
                autocomplete="username"
                required
                class="block w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-slate-900 placeholder-slate-400 shadow-sm outline-none transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-100"
                placeholder="yourname"
              />
            </div>

            <div>
              <label for="email" class="mb-2 block text-sm font-medium text-slate-700 dark:text-slate-300">Email</label>
              <input
                type="email"
                name="email"
                id="email"
                v-model="email"
                autocomplete="email"
                required
                class="block w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-slate-900 placeholder-slate-400 shadow-sm outline-none transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-100"
                placeholder="you@example.com"
              />
            </div>

            <div>
              <div class="mb-2 flex items-center justify-between">
                <label for="password" class="block text-sm font-medium text-slate-700 dark:text-slate-300">Password</label>
                <button type="button" class="text-xs font-medium text-blue-600 hover:text-blue-700 hover:underline focus:outline-none focus:underline dark:text-blue-400" @click="showPassword = !showPassword" aria-pressed="showPassword">
                  {{ showPassword ? 'Hide' : 'Show' }}
                </button>
              </div>
              <input
                :type="showPassword ? 'text' : 'password'"
                name="password"
                id="password"
                v-model="password"
                autocomplete="new-password"
                required
                class="block w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-slate-900 placeholder-slate-400 shadow-sm outline-none transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-100"
                placeholder="••••••••"
              />
            </div>

            <div>
              <div class="mb-2 flex items-center justify-between">
                <label for="confpassword" class="block text-sm font-medium text-slate-700 dark:text-slate-300">Confirm password</label>
                <button type="button" class="text-xs font-medium text-blue-600 hover:text-blue-700 hover:underline focus:outline-none focus:underline dark:text-blue-400" @click="showConfPassword = !showConfPassword" aria-pressed="showConfPassword">
                  {{ showConfPassword ? 'Hide' : 'Show' }}
                </button>
              </div>
              <input
                :type="showConfPassword ? 'text' : 'password'"
                name="confpassword"
                id="confpassword"
                v-model="confpassword"
                autocomplete="new-password"
                required
                class="block w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-slate-900 placeholder-slate-400 shadow-sm outline-none transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-100"
                placeholder="••••••••"
              />
            </div>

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
              <span>Create account</span>
            </button>

            <p class="text-center text-sm text-slate-600 dark:text-slate-400">
              Have an account?
              <router-link to="/Login" class="font-medium text-blue-600 hover:text-blue-700 hover:underline dark:text-blue-400">Login</router-link>
            </p>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
</style>
