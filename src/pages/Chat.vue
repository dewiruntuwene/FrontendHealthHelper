<script setup lang="ts">
import { ref } from 'vue';
import axios from 'axios';
import Navbar from "../components/Navbar.vue";

const messages = ref<{ sender: 'user' | 'bot'; text: string }[]>([
  { sender: 'bot', text: 'Hello! How can I assist you today?' }
]);

const apiUrl = import.meta.env.VITE_API_URL;
const userMessage = ref('');
const isSending = ref(false);

const sendMessage = async () => {
  if (!userMessage.value.trim() || isSending.value) return;

  messages.value.push({ sender: 'user', text: userMessage.value });
  const prompt = userMessage.value;
  userMessage.value = '';
  isSending.value = true;

  try {
    const token = localStorage.getItem("token");
    const response = await axios.post(
      `${apiUrl}/createdataai`,
      { messages: [ { role: 'user', content: prompt } ] },
      { headers: { Authorization: `Bearer ${token}` } }
    );

    const botMessage = response.data.output ?? 'I am here to help!';
    messages.value.push({ sender: 'bot', text: botMessage });
  } catch (error) {
    messages.value.push({ sender: 'bot', text: 'Sorry, something went wrong!' });
  } finally {
    isSending.value = false;
  }
};
</script>

<template>
  <Navbar />
  <div class="min-h-screen bg-gradient-to-b from-slate-50 to-slate-100 px-4 pb-8 pt-24 dark:from-gray-950 dark:to-gray-900">
    <div class="mx-auto w-full max-w-5xl">
      <div class="rounded-2xl border border-slate-200 bg-white/90 shadow-xl backdrop-blur dark:border-gray-800 dark:bg-gray-900/80">
        <!-- Header -->
        <div class="flex items-center justify-between border-b border-slate-200/60 px-6 py-4 dark:border-gray-800/60">
          <div class="flex items-center gap-3">
            <div class="flex h-10 w-10 items-center justify-center rounded-lg bg-gradient-to-br from-blue-600 to-indigo-600 text-white shadow">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-5 w-5"><path d="M12 2a10 10 0 1 0 10 10A10.011 10.011 0 0 0 12 2Zm1 14.59-3.3-3.3 1.41-1.41L13 13.76l3.89-3.89 1.41 1.41Z"/></svg>
            </div>
            <div>
              <h2 class="text-lg font-semibold text-slate-900 dark:text-slate-100">Assistant</h2>
              <p class="text-xs text-slate-500 dark:text-slate-400">Ask anything, get instant answers</p>
            </div>
          </div>
        </div>

        <!-- Messages -->
        <div class="flex h-[65vh] flex-col gap-3 overflow-y-auto px-4 py-4 sm:px-6">
          <div v-for="(message, index) in messages" :key="index" class="flex items-start gap-3" :class="message.sender === 'user' ? 'justify-end' : 'justify-start'">
            <div v-if="message.sender === 'bot'" class="flex h-8 w-8 items-center justify-center rounded-full bg-indigo-100 text-indigo-700 dark:bg-indigo-900/40 dark:text-indigo-200">B</div>
            <div
              class="max-w-[80%] rounded-2xl px-4 py-2 text-sm shadow"
              :class="message.sender === 'user' ? 'bg-blue-600 text-white rounded-br-sm' : 'bg-slate-100 text-slate-800 dark:bg-gray-800 dark:text-slate-100 rounded-bl-sm'"
            >
              {{ message.text }}
            </div>
            <div v-if="message.sender === 'user'" class="flex h-8 w-8 items-center justify-center rounded-full bg-blue-600 text-white">U</div>
          </div>
        </div>

        <!-- Composer -->
        <div class="sticky bottom-0 border-t border-slate-200/60 bg-white/80 px-4 py-3 backdrop-blur sm:px-6 dark:border-gray-800/60 dark:bg-gray-900/80">
          <div class="flex items-center gap-2">
            <input
              v-model="userMessage"
              type="text"
              class="block w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-sm text-slate-900 placeholder-slate-400 shadow-sm outline-none transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800 dark:text-slate-100"
              placeholder="Type your message..."
              @keydown.enter.prevent="sendMessage"
            />
            <button @click="sendMessage" :disabled="isSending" class="inline-flex items-center justify-center rounded-xl bg-gradient-to-r from-blue-600 to-indigo-600 px-4 py-2.5 text-sm font-medium text-white shadow disabled:cursor-not-allowed disabled:opacity-70">
              <svg v-if="isSending" class="mr-2 h-4 w-4 animate-spin" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 0 1 8-8v4a4 4 0 0 0-4 4H4z"/></svg>
              Send
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
</style>
