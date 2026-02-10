<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import PrimaryButton from '@/Components/PrimaryButton.vue';
import InputLabel from '@/Components/InputLabel.vue';
import TextInput from '@/Components/TextInput.vue';
import InputError from '@/Components/InputError.vue';
import { useForm } from '@inertiajs/vue3';
import { Head } from '@inertiajs/vue3';

defineProps({
    books: Array,
});

const form = useForm({
    title: '',
    author: '',
    isbn: '',
});

const submitBook = () => {
    form.post(route('books.store'), {
        preserveScroll: true,
        onSuccess: () => {
            form.reset();
        },
    });
};
</script>

<template>
    <Head title="Dashboard" />

    <AuthenticatedLayout>
        <template #header>
            <h2 class="text-xl font-semibold leading-tight text-gray-800">
                Dashboard
            </h2>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <!-- User Info Section -->
                <div class="mb-8 overflow-hidden bg-white shadow-sm sm:rounded-lg">
                    <div class="border-b border-gray-200 bg-gradient-to-r from-blue-50 to-indigo-50 p-6">
                        <h3 class="mb-4 text-lg font-semibold text-gray-900">Welcome Back! 👋</h3>
                        <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
                            <div>
                                <p class="text-sm font-medium text-gray-600">Name</p>
                                <p class="text-lg font-semibold text-gray-900">{{ $page.props.auth.user.name }}</p>
                            </div>
                            <div>
                                <p class="text-sm font-medium text-gray-600">Email</p>
                                <p class="text-lg font-semibold text-gray-900">{{ $page.props.auth.user.email }}</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Add New Book Section -->
                <div class="mb-8 overflow-hidden bg-white shadow-sm sm:rounded-lg">
                    <div class="border-b border-gray-200 bg-gradient-to-r from-green-50 to-emerald-50 p-6">
                        <h3 class="mb-6 text-lg font-semibold text-gray-900">📚 Add New Book</h3>
                        <form @submit.prevent="submitBook" class="space-y-6">
                            <div class="grid grid-cols-1 gap-6 md:grid-cols-3">
                                <div>
                                    <InputLabel for="title" value="Book Title" />
                                    <TextInput
                                        id="title"
                                        v-model="form.title"
                                        type="text"
                                        class="mt-1 block w-full"
                                        placeholder="Enter book title"
                                        required
                                    />
                                    <InputError :message="form.errors.title" class="mt-2" />
                                </div>

                                <div>
                                    <InputLabel for="author" value="Author" />
                                    <TextInput
                                        id="author"
                                        v-model="form.author"
                                        type="text"
                                        class="mt-1 block w-full"
                                        placeholder="Enter author name"
                                        required
                                    />
                                    <InputError :message="form.errors.author" class="mt-2" />
                                </div>

                                <div>
                                    <InputLabel for="isbn" value="ISBN" />
                                    <TextInput
                                        id="isbn"
                                        v-model="form.isbn"
                                        type="text"
                                        class="mt-1 block w-full"
                                        placeholder="Enter ISBN"
                                        required
                                    />
                                    <InputError :message="form.errors.isbn" class="mt-2" />
                                </div>
                            </div>

                            <div class="flex justify-end">
                                <PrimaryButton :disabled="form.processing">
                                    {{ form.processing ? 'Adding...' : 'Add Book' }}
                                </PrimaryButton>
                            </div>
                        </form>
                    </div>
                </div>

                <!-- Books List Section -->
                <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
                    <div class="border-b border-gray-200 bg-gradient-to-r from-purple-50 to-pink-50 p-6">
                        <h3 class="mb-6 text-lg font-semibold text-gray-900">Books in Library</h3>
                        
                        <div v-if="books && books.length > 0" class="overflow-x-auto">
                            <table class="w-full text-left text-sm">
                                <thead class="border-b border-gray-300 bg-gray-100">
                                    <tr>
                                        <th class="px-4 py-3 font-semibold text-gray-900">Title</th>
                                        <th class="px-4 py-3 font-semibold text-gray-900">Author</th>
                                        <th class="px-4 py-3 font-semibold text-gray-900">ISBN</th>
                                        <th class="px-4 py-3 font-semibold text-gray-900">Status</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-gray-200">
                                    <tr 
                                        v-for="book in books" 
                                        :key="book.id"
                                        class="hover:bg-gray-50 transition-colors"
                                    >
                                        <td class="px-4 py-3 font-medium text-gray-900">{{ book.title }}</td>
                                        <td class="px-4 py-3 text-gray-700">{{ book.author }}</td>
                                        <td class="px-4 py-3 text-gray-700">{{ book.isbn }}</td>
                                        <td class="px-4 py-3">
                                            <span 
                                                :class="[
                                                    'inline-flex items-center px-3 py-1 rounded-full text-sm font-medium',
                                                    book.is_borrowed 
                                                        ? 'bg-red-100 text-red-800' 
                                                        : 'bg-green-100 text-green-800'
                                                ]"
                                            >
                                                {{ book.is_borrowed ? 'Borrowed' : 'Available' }}
                                            </span>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>

                        <div v-else class="rounded-lg bg-gray-100 p-6 text-center">
                            <p class="text-gray-600">No books added yet. Create one to get started!</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
