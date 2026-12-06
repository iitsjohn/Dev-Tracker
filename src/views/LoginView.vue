<script setup lang="ts">
import { ref } from "vue";

const email = ref("");
const password = ref("");
const message = ref("");

function handleSubmit() {
  message.value = "Sign-in is not connected yet. Please check back soon.";
}
</script>

<template>
  <main class="grid min-h-[65vh] place-items-center bg-slate-50 px-5 py-12">
    <section class="w-full max-w-md rounded-2xl border border-slate-200 bg-white p-7 shadow-sm sm:p-9">
      <RouterLink to="/" class="mb-8 flex w-fit items-center gap-3" aria-label="Sync home">
        <span class="grid size-10 place-items-center rounded-xl bg-blue-700 text-xl font-bold text-white" aria-hidden="true">S</span>
        <span class="text-2xl font-bold text-blue-800">Sync</span>
      </RouterLink>
      <p class="text-sm font-semibold text-blue-700">WELCOME BACK</p>
      <h1 class="mt-2 text-3xl font-bold text-slate-900">Sign in to Sync</h1>
      <p class="mt-2 text-slate-600">Manage your projects and keep your team in step.</p>
      <form class="mt-8 space-y-5" @submit.prevent="handleSubmit">
        <div>
          <label for="email" class="mb-2 block text-sm font-medium text-slate-700">Email</label>
          <input id="email" v-model="email" type="email" autocomplete="email" required class="w-full rounded-lg border border-slate-300 px-3 py-3 outline-none focus:border-blue-600 focus:ring-2 focus:ring-blue-100" placeholder="you@example.com" />
        </div>
        <div>
          <label for="password" class="mb-2 block text-sm font-medium text-slate-700">Password</label>
          <input id="password" v-model="password" type="password" autocomplete="current-password" required class="w-full rounded-lg border border-slate-300 px-3 py-3 outline-none focus:border-blue-600 focus:ring-2 focus:ring-blue-100" placeholder="Enter your password" />
        </div>
        <button type="submit" class="w-full rounded-lg bg-blue-700 px-4 py-3 font-semibold text-white hover:bg-blue-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-700">Sign in</button>
        <p v-if="message" role="status" class="text-sm text-slate-600">{{ message }}</p>
      </form>
      <p class="mt-6 text-center text-xs text-slate-500">Demo sign-in page · Authentication is not enabled</p>
    </section>
  </main>
</template>
