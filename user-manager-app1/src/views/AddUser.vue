<template>
  <Layout>

    <h2 class="text-3xl font-bold mb-6">
      Tambah User
    </h2>

    <form
      @submit.prevent="submitUser"
      class="bg-white shadow rounded p-6 max-w-lg space-y-4"
    >

      <div>
        <label class="block mb-2 font-semibold">
          Nama
        </label>

        <input
          v-model="form.nama"
          type="text"
          class="border w-full p-2 rounded"
          required
        >
      </div>

      <div>
        <label class="block mb-2 font-semibold">
          Email
        </label>

        <input
          v-model="form.email"
          type="email"
          class="border w-full p-2 rounded"
          required
        >
      </div>

      <div>
        <label class="block mb-2 font-semibold">
          Avatar URL
        </label>

        <input
          v-model="form.avatar"
          type="text"
          class="border w-full p-2 rounded"
          placeholder="https://i.pravatar.cc/150?img=1"
          required
        >
      </div>

      <button
        type="submit"
        class="bg-blue-600 text-white px-5 py-2 rounded hover:bg-blue-700"
      >
        Simpan
      </button>

    </form>

  </Layout>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const router = useRouter()

const form = ref({
  nama: '',
  email: '',
  avatar: ''
})

const submitUser = async () => {
  try {
    const response = await fetch(
      'https://6a4b6667f5eab0bb6b62b2ec.mockapi.io/users',
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(form.value)
      }
    )

    if (response.ok) {
      alert('Data berhasil disimpan')
      router.push('/')
    } else {
      alert('Gagal menyimpan data')
    }
  } catch (error) {
    console.log(error)
    alert('Terjadi kesalahan')
  }
}
</script>