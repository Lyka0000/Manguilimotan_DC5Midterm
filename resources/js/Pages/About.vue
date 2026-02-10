<script setup>
import { Head, Link } from '@inertiajs/vue3';
import GuestLayout from '@/Layouts/GuestLayout.vue';
</script>

<template>
    <Head title="About - Library Book Borrowing System" />

    <GuestLayout>
        <div class="min-h-screen bg-gradient-to-br from-blue-50 via-white to-indigo-50 py-12 px-4 sm:px-6 lg:px-8">
            <div class="mx-auto max-w-4xl">
                <!-- Header -->
                <div class="mb-12 text-center">
                    <h1 class="mb-4 text-4xl font-bold text-gray-900 sm:text-5xl">
                        About Our Library System
                    </h1>
                    <p class="text-lg text-gray-700">
                        A modern solution for managing library books efficiently
                    </p>
                </div>

                <!-- Main Content -->
                <div class="space-y-8">
                    <!-- Overview -->
                    <div class="rounded-xl bg-white p-8 shadow-lg">
                        <div class="mb-4 flex items-center gap-3">
                            <div class="rounded-lg bg-blue-100 p-3">
                                <svg class="h-6 w-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C6.5 6.253 2 10.753 2 16.5S6.5 26.753 12 26.753s10-4.5 10-10.253S17.5 6.253 12 6.253z" />
                                </svg>
                            </div>
                            <h2 class="text-2xl font-bold text-gray-900">Overview</h2>
                        </div>
                        <p class="text-gray-700 leading-relaxed">
                            The Library Book Borrowing System is a comprehensive web-based application designed to help 
                            libraries and book collectors manage their collection efficiently. It provides a user-friendly 
                            interface for organizing books, tracking borrowing status, and maintaining a complete inventory 
                            of available resources.
                        </p>
                    </div>

                    <!-- Key Features -->
                    <div class="rounded-xl bg-white p-8 shadow-lg">
                        <div class="mb-4 flex items-center gap-3">
                            <div class="rounded-lg bg-green-100 p-3">
                                <svg class="h-6 w-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m7 0a9 9 0 11-18 0 9 9 0 0118 0z" />
                                </svg>
                            </div>
                            <h2 class="text-2xl font-bold text-gray-900">Key Features</h2>
                        </div>
                        <ul class="space-y-3 text-gray-700">
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-green-600">✓</span>
                                <span><strong>User Authentication:</strong> Secure login and registration system to protect library data</span>
                            </li>
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-green-600">✓</span>
                                <span><strong>Book Management:</strong> Add, view, and organize books with detailed information</span>
                            </li>
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-green-600">✓</span>
                                <span><strong>Borrow Tracking:</strong> Keep track of available and borrowed books at a glance</span>
                            </li>
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-green-600">✓</span>
                                <span><strong>Responsive Design:</strong> Works seamlessly on desktop, tablet, and mobile devices</span>
                            </li>
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-green-600">✓</span>
                                <span><strong>Modern UI:</strong> Clean and intuitive interface built with latest web technologies</span>
                            </li>
                        </ul>
                    </div>

                    <!-- Technology Stack -->
                    <div class="rounded-xl bg-white p-8 shadow-lg">
                        <div class="mb-4 flex items-center gap-3">
                            <div class="rounded-lg bg-purple-100 p-3">
                                <svg class="h-6 w-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4" />
                                </svg>
                            </div>
                            <h2 class="text-2xl font-bold text-gray-900">Technology Stack</h2>
                        </div>
                        <div class="grid gap-4 md:grid-cols-2">
                            <div class="rounded-lg bg-gray-50 p-4">
                                <h3 class="mb-2 font-semibold text-gray-900">Backend</h3>
                                <ul class="space-y-1 text-sm text-gray-700">
                                    <li>• Laravel framework</li>
                                    <li>• PHP 8.x</li>
                                    <li>• MySQL database</li>
                                    <li>• RESTful API architecture</li>
                                </ul>
                            </div>
                            <div class="rounded-lg bg-gray-50 p-4">
                                <h3 class="mb-2 font-semibold text-gray-900">Frontend</h3>
                                <ul class="space-y-1 text-sm text-gray-700">
                                    <li>• Vue.js 3</li>
                                    <li>• Inertia.js</li>
                                    <li>• Tailwind CSS</li>
                                    <li>• Modern responsive design</li>
                                </ul>
                            </div>
                        </div>
                    </div>

                    <!-- User Access -->
                    <div class="rounded-xl bg-white p-8 shadow-lg">
                        <div class="mb-4 flex items-center gap-3">
                            <div class="rounded-lg bg-indigo-100 p-3">
                                <svg class="h-6 w-6 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                                </svg>
                            </div>
                            <h2 class="text-2xl font-bold text-gray-900">User Access</h2>
                        </div>
                        <p class="mb-4 text-gray-700">
                            To access the full functionality of the Library Book Borrowing System, users must first 
                            <Link
                                :href="route('register')"
                                class="font-semibold text-blue-600 hover:text-blue-700"
                            >
                                register
                            </Link>
                            and then
                            <Link
                                :href="route('login')"
                                class="ml-1 font-semibold text-blue-600 hover:text-blue-700"
                            >
                                log in
                            </Link>.
                            Once authenticated, users can access their personal dashboard where they can:
                        </p>
                        <ul class="space-y-2 text-gray-700">
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-indigo-600">→</span>
                                <span>View all books in the library collection</span>
                            </li>
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-indigo-600">→</span>
                                <span>Add new books with ISBN, title, and author information</span>
                            </li>
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-indigo-600">→</span>
                                <span>Track borrowing status of each book</span>
                            </li>
                            <li class="flex gap-3">
                                <span class="flex-shrink-0 text-indigo-600">→</span>
                                <span>Manage their user profile and preferences</span>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Call to Action -->
                <div class="mt-12 rounded-xl bg-gradient-to-r from-blue-600 to-indigo-600 p-8 text-center text-white shadow-lg">
                    <h3 class="mb-4 text-2xl font-bold">Ready to Get Started?</h3>
                    <p class="mb-6 text-blue-100">Join our library system and start managing your books today.</p>
                    <Link
                        :href="route('register')"
                        class="inline-block rounded-lg bg-white px-8 py-3 font-semibold text-blue-600 transition hover:bg-blue-50"
                    >
                        Create Account
                    </Link>
                </div>

                <!-- Back Button -->
                <div class="mt-8 text-center">
                    <Link
                        href="/"
                        class="inline-flex items-center gap-2 rounded-lg px-4 py-2 text-gray-600 transition hover:text-gray-900"
                    >
                        ← Back to Home
                    </Link>
                </div>
            </div>
        </div>
    </GuestLayout>
</template>
