<template>
  <Layout>

    <div class="mb-6">
      <h2 class="text-3xl font-bold">
        Daftar User
      </h2>
    </div>

    <div v-if="loading" class="text-center">
      Loading...
    </div>

    <div v-else class="overflow-x-auto">

      <table class="w-full bg-white shadow rounded">

        <thead class="bg-blue-600 text-white">
          <tr>
            <th class="p-3">Avatar</th>
            <th class="p-3">Nama</th>
            <th class="p-3">Email</th>
          </tr>
        </thead>

        <tbody>

          <tr
            v-for="user in users"
            :key="user.id"
            class="border-t text-center hover:bg-gray-100"
          >

            <td class="p-3">
              <img
                :src="user.avatar"
                class="w-14 h-14 rounded-full mx-auto"
                alt="Avatar"
              />
            </td>

            <td class="p-3">{{ user.nama }}</td>

            <td class="p-3">{{ user.email }}</td>

          </tr>

        </tbody>

      </table>

    </div>

  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'
import Layout from '../components/Layout.vue'

const users = ref([])
const loading = ref(true)

const loadUsers = async () => {
  try {
    const response = await fetch(
      'https://6a4b6667f5eab0bb6b62b2ec.mockapi.io/users'
    )

    users.value = await response.json()
  } catch (error) {
    console.log(error)
  } finally {
    loading.value = false
  }
}

onMounted(loadUsers)
</script>