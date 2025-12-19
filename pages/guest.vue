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

async function registerGuest() {
  if (!name.value) {
    alert('Please enter a name')
    return
  }

  loading.value = true
  const { data, error } = await $supabase
    .from('guests')
    .insert([{ name: name.value, email: email.value || null, member: false }])

  loading.value = false
  if (error) {
    console.error('Insert error', error)
    alert('Failed to register guest')
    return
  }

  // reset and navigate
  name.value = ''
  email.value = ''
  await router.push('/welcome')
}
</script>

<template>
  <main class="min-h-screen py-8 md:py-20 bg-gradient-to-b from-slate-900 via-gray-900 to-black text-slate-100 w-full flex items-center justify-center">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <section class="max-w-xl sm:max-w-2xl md:max-w-3xl mx-auto">
        <header class="mb-6 md:mb-10 text-center px-4">
          <p class="inline-block text-xs px-2 py-1 rounded-full bg-transparent border border-white/8 text-slate-200 font-medium tracking-wide">Guests</p>
          <h1 class="mt-3 font-serif font-semibold text-2xl sm:text-3xl md:text-5xl lg:text-6xl text-white tracking-tight leading-tight">Guest Registration</h1>
          <p class="mt-2 text-slate-300 max-w-lg mx-auto text-xs sm:text-sm">Quick registration for walk‑in guests.</p>
        </header>

        <div class="relative bg-white/3 backdrop-blur-md border border-white/8 rounded-3xl shadow-2xl overflow-hidden">
          <div class="p-4 sm:p-6 md:p-12 lg:p-16">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5 items-start">
              <form @submit.prevent="registerGuest" class="grid grid-cols-1 gap-3">
                <div>
                  <label for="name" class="block text-sm text-slate-300 mb-1">Full name</label>
                  <input v-model="name" id="name" type="text" name="name" required autocomplete="name" placeholder="First Last" class="w-full rounded-lg bg-white/5 border border-white/10 text-white placeholder:text-slate-400 px-3 py-2 outline-none focus:ring-2 focus:ring-amber-200 transition" />
                </div>

                <div>
                  <label for="email" class="block text-sm text-slate-300 mb-1">Email</label>
                  <input v-model="email" id="email" type="email" name="email" autocomplete="email" placeholder="guest@example.com" class="w-full rounded-lg bg-white/5 border border-white/10 text-white placeholder:text-slate-400 px-3 py-2 outline-none focus:ring-2 focus:ring-amber-200 transition" />
                </div>

                <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
                  <div class="text-sm text-slate-300">Guests will be notified via email when available.</div>
                  <button :disabled="loading" type="submit" class="w-full sm:w-auto inline-flex justify-center items-center gap-2 bg-transparent border border-white/10 text-white font-medium px-4 py-2 rounded-lg hover:bg-white/5 disabled:opacity-60">
                    <span v-if="!loading">Register</span>
                    <span v-else>Registering…</span>
                  </button>
                </div>
              </form>

              <div class="flex items-center justify-center">
                <a href="mobilepaydk://send?phone=263460&amount=120&comment=Kinbaku+Lounge+Guest" target="_blank" rel="noopener noreferrer" class="block p-4 bg-white/5 border border-white/10 rounded-2xl hover:bg-white/10 transition">
                  <img src="/img/mobilepay.png" alt="QR" class="w-32 sm:w-40 md:w-48 rounded-lg" />
                </a>
              </div>
            </div>
          </div>
        </div>

        <div class="mt-6 md:mt-10 text-center text-slate-400 text-sm px-4">By registering you agree to the house policies.</div>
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
