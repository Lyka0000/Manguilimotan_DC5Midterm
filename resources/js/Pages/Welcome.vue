<script setup>
import { Head, Link } from '@inertiajs/vue3';

defineProps({
    canLogin: {
        type: Boolean,
    },
    canRegister: {
        type: Boolean,
    },
    laravelVersion: {
        type: String,
        required: true,
    },
    phpVersion: {
        type: String,
        required: true,
    },
});
</script>

<template>
    <Head title="Library System - Home" />
    <div class="min-h-screen bg-gradient-to-br from-blue-50 via-white to-indigo-50">
        <!-- Navigation Bar -->
        <nav class="bg-white shadow-sm">
            <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
                <div class="flex h-16 justify-between items-center">
                    <Link href="/" class="flex items-center gap-2 font-bold text-xl text-blue-600">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M4 6h16a2 2 0 012 2v10a2 2 0 01-2 2H4a2 2 0 01-2-2V8a2 2 0 012-2z"/>
                            <path d="M6 8v10M18 8v10M9 8v10M12 8v10M15 8v10"/>
                        </svg>
                        Library System
                    </Link>
                    <div class="flex items-center gap-4">
                        <Link href="/about" class="text-gray-600 hover:text-blue-600 transition font-medium">
                            About
                        </Link>
                        <nav v-if="canLogin" class="flex items-center gap-3">
                            <Link
                                v-if="$page.props.auth.user"
                                :href="route('dashboard')"
                                class="rounded-md px-4 py-2 bg-blue-600 text-white hover:bg-blue-700 transition"
                            >
                                Dashboard
                            </Link>
                            <template v-else>
                                <Link
                                    :href="route('login')"
                                    class="text-gray-600 hover:text-blue-600 transition"
                                >
                                    Log in
                                </Link>
                                <Link
                                    v-if="canRegister"
                                    :href="route('register')"
                                    class="rounded-md px-4 py-2 bg-blue-600 text-white hover:bg-blue-700 transition"
                                >
                                    Register
                                </Link>
                            </template>
                        </nav>
                    </div>
                </div>
            </div>
        </nav>

        <!-- Hero Section -->
        <div class="relative flex min-h-[calc(100vh-64px)] flex-col items-center justify-center px-6">
            <div class="text-center max-w-3xl mx-auto">
                <div class="mb-8 flex justify-center">
                    <div class="rounded-2xl bg-gradient-to-br from-blue-100 to-indigo-100 p-6">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 text-blue-600 mx-auto" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M4 6h16a2 2 0 012 2v10a2 2 0 01-2 2H4a2 2 0 01-2-2V8a2 2 0 012-2z"/>
                            <path d="M6 8v10M18 8v10M9 8v10M12 8v10M15 8v10"/>
                        </svg>
                    </div>
                </div>
                <h1 class="text-5xl font-bold text-gray-900 mb-4">
                    Welcome to Your Library
                </h1>
                <p class="text-xl text-gray-700 mb-8">
                    A modern, efficient way to manage and borrow books from our library collection.
                </p>
                <div class="flex gap-4 justify-center flex-wrap">
                    <Link 
                        href="/about"
                        class="rounded-lg bg-blue-600 px-6 py-3 text-white font-semibold hover:bg-blue-700 transition shadow-lg"
                    >
                        Learn More
                    </Link>
                    <Link
                        v-if="canLogin && !$page.props.auth.user"
                        :href="route('register')"
                        class="rounded-lg border-2 border-blue-600 px-6 py-3 text-blue-600 font-semibold hover:bg-blue-50 transition"
                    >
                        Get Started
                    </Link>
                    <Link
                        v-else-if="$page.props.auth.user"
                        :href="route('dashboard')"
                        class="rounded-lg border-2 border-blue-600 px-6 py-3 text-blue-600 font-semibold hover:bg-blue-50 transition"
                    >
                        View Library
                    </Link>
                </div>
            </div>
        </div>

        <!-- Features Section -->
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
            <div class="mb-12 text-center">
                <h2 class="text-3xl font-bold text-gray-900 mb-4">Key Features</h2>
                <p class="text-lg text-gray-600">Everything you need to manage your library efficiently</p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Book Management -->
                <div class="rounded-xl bg-white p-8 shadow-lg hover:shadow-xl transition">
                    <div class="rounded-lg bg-blue-100 p-3 w-fit mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M4 6h16a2 2 0 012 2v10a2 2 0 01-2 2H4a2 2 0 01-2-2V8a2 2 0 012-2z"/>
                            <path d="M6 8v10M18 8v10M9 8v10M12 8v10M15 8v10"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Book Management</h3>
                    <p class="text-gray-700">Add, organize, and maintain your entire book collection with detailed information and categorization.</p>
                </div>

                <!-- Borrowing System -->
                <div class="rounded-xl bg-white p-8 shadow-lg hover:shadow-xl transition">
                    <div class="rounded-lg bg-green-100 p-3 w-fit mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-green-600" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M5 5a2 2 0 012-2h6a2 2 0 012 2v14a2 2 0 01-2 2H7a2 2 0 01-2-2V5z"/>
                            <path d="M13 5h4a2 2 0 012 2v10a2 2 0 01-2 2h-4"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Borrow Tracking</h3>
                    <p class="text-gray-700">Keep track of who borrowed which books and manage return dates effortlessly.</p>
                </div>

                <!-- User Authentication -->
                <div class="rounded-xl bg-white p-8 shadow-lg hover:shadow-xl transition">
                    <div class="rounded-lg bg-purple-100 p-3 w-fit mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-purple-600" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12 12a3 3 0 100-6 3 3 0 000 6z"/>
                            <path fill-rule="evenodd" d="M12 2C6.477 2 2 6.477 2 12s4.477 10 10 10 10-4.477 10-10S17.523 2 12 2zM12 4a8 8 0 100 16 8 8 0 000-16z"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Secure Auth</h3>
                    <p class="text-gray-700">Secure login and registration system to protect your library data and user accounts.</p>
                </div>

                <!-- Inventory -->
                <div class="rounded-xl bg-white p-8 shadow-lg hover:shadow-xl transition">
                    <div class="rounded-lg bg-indigo-100 p-3 w-fit mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-indigo-600" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M9 3a1 1 0 011 1v2h4V4a1 1 0 111 1v2h2a2 2 0 012 2v10a2 2 0 01-2 2H8a2 2 0 01-2-2V9a2 2 0 012-2h2V4a1 1 0 011-1z"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Real-time Inventory</h3>
                    <p class="text-gray-700">See availability status of all books in real-time and manage stock efficiently.</p>
                </div>

                <!-- Reports -->
                <div class="rounded-xl bg-white p-8 shadow-lg hover:shadow-xl transition">
                    <div class="rounded-lg bg-yellow-100 p-3 w-fit mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-yellow-600" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M3 13h2v8H3z"/>
                            <path d="M17 8h2v13h-2z"/>
                            <path d="M10 3h2v18h-2z"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Analytics</h3>
                    <p class="text-gray-700">Get insights with detailed reports on borrowing patterns and library usage.</p>
                </div>

                <!-- Responsive -->
                <div class="rounded-xl bg-white p-8 shadow-lg hover:shadow-xl transition">
                    <div class="rounded-lg bg-red-100 p-3 w-fit mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-red-600" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M3 5a2 2 0 012-2h3.28a1 1 0 00.948-.684l1.498-4.493a1 1 0 111.502.684l-1.498 4.493a1 1 0 00.948.684H19a2 2 0 012 2v2a2 2 0 01-2 2H5a2 2 0 01-2-2V5z"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Mobile Friendly</h3>
                    <p class="text-gray-700">Access your library from any device with our fully responsive design.</p>
                </div>
            </div>
        </div>

        <!-- CTA Section -->
        <div class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white py-16 px-4 sm:px-6 lg:px-8">
            <div class="mx-auto max-w-3xl text-center">
                <h2 class="text-3xl font-bold mb-4">Ready to Get Started?</h2>
                <p class="text-lg mb-8 opacity-90">Join our library system and start managing books efficiently today.</p>
                <div class="flex gap-4 justify-center flex-wrap">
                    <Link 
                        href="/about"
                        class="bg-white text-blue-600 px-6 py-3 rounded-lg font-semibold hover:bg-gray-100 transition"
                    >
                        Learn More
                    </Link>
                    <Link
                        v-if="canLogin && !$page.props.auth.user"
                        :href="route('register')"
                        class="border-2 border-white px-6 py-3 rounded-lg font-semibold hover:bg-white hover:text-blue-600 transition"
                    >
                        Sign Up Now
                    </Link>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <footer class="bg-gray-900 text-gray-400 py-8 px-4 sm:px-6 lg:px-8">
            <div class="mx-auto max-w-7xl text-center">
                <p class="mb-2">© 2026 Library Management System. All rights reserved.</p>
                <p class="text-sm">Built with Laravel, Vue.js, and Tailwind CSS</p>
            </div>
        </footer>
    </div>
</template>
