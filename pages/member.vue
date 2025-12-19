<script lang="ts" setup>
import { ref } from 'vue'
import { useNuxtApp, useRouter } from '#app'

const { awesome } = useAppConfig()
definePageMeta({ layout: 'page' })
useHead({ titleTemplate: '', title: awesome?.name || 'Kinbaku Lounge' })

const { $supabase } = useNuxtApp()
const router = useRouter()

const name = ref('')
const email = ref('')
const loading = ref(false)

async function registerMember() {
  if (!name.value) {
    alert('Please enter a name')
    return
  }

  loading.value = true
  const { data, error } = await $supabase
    .from('guests')
    .insert([{ name: name.value, email: email.value || null, member: true }])

  loading.value = false
  if (error) {
    console.error('Insert error', error)
    alert('Failed to register member')
    return
  }

  name.value = ''
  email.value = ''
  await router.push('/welcome')
}
</script>

<template>
  <main class="py-12 md:py-10 bg-gradient-to-b from-slate-900 via-gray-900 to-black text-slate-100 w-full flex items-center justify-center">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <section class="max-w-2xl md:max-w-3xl mx-auto">
        <header class="mb-8 md:mb-10 text-center px-4">
          <p class="inline-block text-xs px-3 py-1 rounded-full bg-transparent border border-white/8 text-slate-200 font-medium tracking-wide">VIP</p>
          <h1 class="mt-4 font-serif font-semibold text-3xl sm:text-4xl md:text-5xl lg:text-6xl text-white tracking-tight leading-tight">Member Check‑in</h1>
          <p class="mt-2 text-slate-300 max-w-xl mx-auto text-sm sm:text-base">Welcome back. Please confirm your identity to complete check‑in.</p>
        </header>

        <div class="relative bg-white/3 backdrop-blur-md border border-white/8 rounded-3xl shadow-2xl overflow-hidden">
          <div class="p-6 sm:p-8 md:p-12 lg:p-16">
            <form @submit.prevent="registerMember" class="grid grid-cols-1 gap-4">
              <div>
                <label for="name" class="block text-sm text-slate-300 mb-2">Full name</label>
                <input v-model="name" id="name" type="text" name="name" required autocomplete="name" placeholder="Aiko Nakamura" class="w-full rounded-lg sm:rounded-xl bg-white/5 border border-white/10 text-white placeholder:text-slate-400 px-3 sm:px-4 py-2 sm:py-3 outline-none focus:ring-2 focus:ring-amber-200 transition" />
              </div>

              <div>
                <label for="email" class="block text-sm text-slate-300 mb-2">Email</label>
                <input v-model="email" id="email" type="email" name="email" autocomplete="email" placeholder="aiko@example.com" class="w-full rounded-lg sm:rounded-xl bg-white/5 border border-white/10 text-white placeholder:text-slate-400 px-3 sm:px-4 py-2 sm:py-3 outline-none focus:ring-2 focus:ring-amber-200 transition" />
              </div>

              <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
                <div class="text-sm text-slate-300">Members receive priority seating and complimentary sake.</div>
                <button :disabled="loading" type="submit" class="w-full sm:w-auto inline-flex justify-center items-center gap-3 bg-transparent border border-white/10 text-white font-medium px-5 py-2 rounded-lg hover:bg-white/5 disabled:opacity-60">
                  <span v-if="!loading">Check‑in</span>
                  <span v-else>Checking…</span>
                </button>
              </div>
            </form>
          </div>
        </div>

        <div class="mt-8 md:mt-10 text-center text-slate-400 text-sm px-4">By checking in you agree to the house policies.</div>
      </section>
    </div>
  </main>
</template>

<style scoped>
.font-serif { font-family: ui-serif, Georgia, 'Times New Roman', serif; }
.shadow-2xl { box-shadow: 0 18px 50px rgba(2,6,23,0.7); }
input::placeholder { opacity: 0.8; }
:root { --gold: #f59e0b; }
</style>
