<template>
  <div class="min-h-screen bg-gradient-to-r from-indigo-600 to-purple-600 flex items-center justify-center">
    <div class="bg-white p-10 rounded-xl shadow-xl text-center max-w-md">
      <h1 class="text-3xl font-bold mb-4">📚 Library Book Borrowing System</h1>
      <p class="text-gray-600 mb-6">
        Borrow books easily. Track availability. Simple & fast.
      </p>
      <Link href="/login" class="bg-indigo-600 text-white px-6 py-2 rounded hover:bg-indigo-700">
        Login
      </Link>
    </div>
  </div>
</template>

<script setup>
import { Link } from '@inertiajs/vue3'
</script>
