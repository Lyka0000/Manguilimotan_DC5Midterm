<template>
  <div class="p-6">
    <h1 class="text-2xl font-bold mb-4">📖 Books</h1>

    <form @submit.prevent="submit" class="mb-6 space-y-2">
      <input v-model="form.title" placeholder="Title" class="border p-2 w-full" />
      <input v-model="form.author" placeholder="Author" class="border p-2 w-full" />
      <input v-model="form.quantity" type="number" placeholder="Quantity" class="border p-2 w-full" />
      <button class="bg-green-600 text-white px-4 py-2 rounded">Add Book</button>
    </form>

    <table class="w-full border">
      <tr class="bg-gray-200">
        <th>Title</th><th>Author</th><th>Qty</th>
      </tr>
      <tr v-for="book in books" :key="book.id">
        <td>{{ book.title }}</td>
        <td>{{ book.author }}</td>
        <td>{{ book.quantity }}</td>
      </tr>
    </table>
  </div>
</template>

<script setup>
import { useForm } from '@inertiajs/vue3'

defineProps({ books: Array })

const form = useForm({
  title: '',
  author: '',
  quantity: ''
})

const submit = () => {
  form.post('/books')
}
</script>
