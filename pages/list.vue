<script setup lang="ts">
import { onMounted, ref, computed } from 'vue'
import { useNuxtApp } from '#app'

const { $supabase } = useNuxtApp()

const todos = ref<any[]>([])
const name = ref('')
const email = ref('')
const member = ref(false)

async function fetchTodos() {
  const { data, error } = await $supabase
    .from('guests')
    .select('*')
    .order('created_at', { ascending: false })

  if (!error && data) todos.value = data
}

async function addTodo() {
  if (!name.value) return
  await $supabase
    .from('guests')
    .insert([{ name: name.value, email: email.value, member: member.value }])

  fetchTodos()
  name.value = ''
  email.value = ''
  member.value = false
}

async function deleteTodo(id: number | string) {
  if (!id) return
  const ok = confirm('Delete this guest? This action cannot be undone.')
  if (!ok) return
  await $supabase
    .from('guests')
    .delete()
    .eq('id', id)

  fetchTodos()
}

const todosByDate = computed(() => {
  const grouped: Record<string, any[]> = {}
  todos.value.forEach(todo => {
    const dateObj = new Date(todo.created_at)
    const date = dateObj.toLocaleDateString(undefined, { weekday: 'short', month: '2-digit', day: '2-digit', year: 'numeric' })
    if (!grouped[date]) grouped[date] = []
    grouped[date].push(todo)
  })
  return grouped
})

onMounted(fetchTodos)
</script>

<template>
  <main class="min-h-screen py-8 md:py-16 bg-gradient-to-b from-slate-900 via-slate-800 to-black text-slate-100">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <section class="max-w-xl sm:max-w-2xl md:max-w-4xl mx-auto">
        <header class="mb-6 md:mb-8 text-center">
          <p class="inline-block text-sm px-3 py-1 rounded-full bg-transparent border border-white/8 text-slate-200 font-medium tracking-wide">Exclusive</p>
          <h1 class="mt-4 font-serif font-semibold text-2xl sm:text-3xl md:text-4xl lg:text-5xl text-white tracking-tight">Curated Guests</h1>
          <p class="mt-2 text-slate-300">A refined list of invited guests — minimal, elegant, thoughtfully arranged.</p>
        </header>

        <div class="relative bg-white/3 backdrop-blur-md border border-white/10 rounded-2xl shadow-2xl overflow-hidden">
          <div class="p-4 sm:p-6 md:p-8 lg:p-10">
            <form @submit.prevent="addTodo" class="grid grid-cols-1 md:grid-cols-3 gap-3 md:gap-4 items-end">
              <div class="md:col-span-1">
                <label class="block text-sm text-slate-300 mb-1">Name</label>
                <input v-model="name" name="name" autocomplete="name" placeholder="Full name" class="w-full rounded-lg bg-white/5 border border-white/8 text-white placeholder:text-slate-400 px-3 py-2 sm:px-4 sm:py-3 outline-none focus:ring-2 focus:ring-amber-200 transition" />
              </div>

              <div class="md:col-span-1">
                <label class="block text-sm text-slate-300 mb-1">Email</label>
                <input v-model="email" type="email" placeholder="email@example.com" class="w-full rounded-lg bg-white/5 border border-white/8 text-white placeholder:text-slate-400 px-3 py-2 sm:px-4 sm:py-3 outline-none focus:ring-2 focus:ring-amber-200 transition" />
              </div>

              <div class="md:col-span-1 flex flex-col md:flex-row items-stretch md:items-center justify-end gap-3">
                <label class="flex items-center gap-2 text-sm text-slate-300">
                  <input type="checkbox" v-model="member" class="w-4 h-4 accent-amber-200" />
                  <span>Member</span>
                </label>

                <button type="submit" class="w-full md:w-auto inline-flex items-center justify-center gap-2 bg-transparent border border-white/10 text-white font-medium px-3 py-2 rounded-lg hover:bg-white/5 disabled:opacity-60">Add guest</button>
              </div>
            </form>

            <section class="mt-8">
              <div class="space-y-4">
                <div v-for="(todos, date) in todosByDate" :key="date" class="divide-y divide-white/6 bg-white/2 rounded-lg overflow-hidden">
                  <div class="px-4 py-3 bg-white/2">
                    <h2 class="text-xs sm:text-sm md:text-sm text-amber-200 font-medium">{{ date }}</h2>
                  </div>
                  <ul class="px-4 py-2">
                    <li v-for="todo in todos" :key="todo.id" class="py-3 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 sm:gap-0">
                      <div>
                        <div class="font-medium text-white text-base sm:text-lg">{{ todo.name }}</div>
                        <div class="text-sm text-slate-300 truncate">{{ todo.email }}</div>
                      </div>
                      <div class="flex items-center gap-3 mt-2 sm:mt-0">
                        <div class="text-sm text-amber-200">{{ todo.member ? 'Member' : '' }}</div>
                        <button @click="deleteTodo(todo.id)" aria-label="Delete guest" class="text-slate-300 hover:text-slate-100 text-xs sm:text-sm font-medium">Delete</button>
                      </div>
                    </li>
                  </ul>
                </div>
              </div>
            </section>
          </div>
        </div>
      </section>
    </div>
  </main>
</template>

<style scoped>
.font-serif { font-family: ui-serif, Georgia, 'Times New Roman', serif; }
:root {
  --gold-100: #fbbf24;
}

/* subtle card highlight for very high-end look */
.shadow-2xl { box-shadow: 0 10px 30px rgba(2,6,23,0.65); }

/* make inputs a touch more translucent for contrast */
input::placeholder { opacity: 0.8; }
</style>
