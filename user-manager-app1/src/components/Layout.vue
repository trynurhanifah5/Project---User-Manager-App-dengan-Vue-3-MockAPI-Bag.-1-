<template>
  <div class="min-h-screen bg-gray-100">
    <header class="bg-blue-600 text-white shadow">
      <div class="max-w-6xl mx-auto flex justify-between items-center p-4">
        <h1 class="text-2xl font-bold">User Manager</h1>

        <nav class="space-x-6">
          <RouterLink
            to="/"
            class="hover:underline"
          >
            Daftar User
          </RouterLink>

          <RouterLink
            to="/add"
            class="hover:underline"
          >
            + Tambah User
          </RouterLink>
        </nav>
      </div>
    </header>

    <main class="max-w-6xl mx-auto p-6">
      <slot />
    </main>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>