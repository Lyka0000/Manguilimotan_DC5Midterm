<script setup>
import { useForm } from '@inertiajs/vue3'

defineProps({
    books: Array
})

const form = useForm({
    title: '',
    author: '',
    isbn: ''
})

const submit = () => {
    form.post('/books', {
        onSuccess: () => {
            form.reset()
        }
    })
}
</script>

<template>
    <div class="p-6">
        <h1 class="text-2xl font-bold mb-4">
            Library Books
        </h1>

        <!-- Add Book Form -->
        <form @submit.prevent="submit" class="mb-6 space-y-4 max-w-md">
            <input
                v-model="form.title"
                type="text"
                placeholder="Book Title"
                class="w-full border rounded p-2"
            />

            <input
                v-model="form.author"
                type="text"
                placeholder="Author"
                class="w-full border rounded p-2"
            />

            <input
                v-model="form.isbn"
                type="text"
                placeholder="ISBN"
                class="w-full border rounded p-2"
            />

            <button
                type="submit"
                class="bg-blue-600 text-white px-4 py-2 rounded"
            >
                Add Book
            </button>
        </form>

        <!-- Books Table -->
        <table class="w-full border">
            <thead class="bg-gray-100">
                <tr>
                    <th class="border p-2">Title</th>
                    <th class="border p-2">Author</th>
                    <th class="border p-2">ISBN</th>
                    <th class="border p-2">Status</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="book in books" :key="book.id">
                    <td class="border p-2">{{ book.title }}</td>
                    <td class="border p-2">{{ book.author }}</td>
                    <td class="border p-2">{{ book.isbn }}</td>
                    <td class="border p-2">
                        <span v-if="book.is_borrowed" class="text-red-600">
                            Borrowed
                        </span>
                        <span v-else class="text-green-600">
                            Available
                        </span>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
</template>
