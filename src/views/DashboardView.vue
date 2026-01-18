<template>
  <div class="min-h-screen bg-gray-50">
    <Header />
    
    <main class="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
      <div class="px-4 py-6 sm:px-0">
        <!-- Page Header -->
        <div class="mb-8">
          <h1 class="text-3xl font-bold text-gray-900">
            Dashboard
          </h1>
          <p class="mt-2 text-gray-600">
            Manage your {{ tenantConfigStore.config.displayName }} workspace
          </p>
        </div>

        <!-- Stats Grid -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
          <div class="card">
            <div class="flex items-center">
              <div class="flex-shrink-0">
                <div class="w-8 h-8 bg-primary-100 rounded-lg flex items-center justify-center">
                  <svg class="w-5 h-5 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z" />
                  </svg>
                </div>
              </div>
              <div class="ml-4">
                <h3 class="text-lg font-medium text-gray-900">{{ tenantStore.users.length }}</h3>
                <p class="text-sm text-gray-500">Total Users</p>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="flex items-center">
              <div class="flex-shrink-0">
                <div class="w-8 h-8 bg-green-100 rounded-lg flex items-center justify-center">
                  <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
              </div>
              <div class="ml-4">
                <h3 class="text-lg font-medium text-gray-900">Active</h3>
                <p class="text-sm text-gray-500">System Status</p>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="flex items-center">
              <div class="flex-shrink-0">
                <div class="w-8 h-8 bg-blue-100 rounded-lg flex items-center justify-center">
                  <svg class="w-5 h-5 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                  </svg>
                </div>
              </div>
              <div class="ml-4">
                <h3 class="text-lg font-medium text-gray-900">{{ tenantConfigStore.config.tenantName?.toUpperCase() || 'LOADING' }}</h3>
                <p class="text-sm text-gray-500">Tenant ID</p>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Welcome Card -->
        <div class="card mb-8">
          <div class="flex items-start space-x-4">
            <div class="flex-shrink-0">
              <div class="w-12 h-12 bg-primary-600 rounded-full flex items-center justify-center">
                <span class="text-lg font-semibold text-white">
                  {{ (authStore.user?.username ? authStore.user.username.charAt(0).toUpperCase() : '?') }}
                </span>
              </div>
            </div>
            <div class="flex-1">
              <h3 class="text-xl font-semibold text-gray-900">
                Welcome back, {{ authStore.user?.username }}!
              </h3>
              <p class="mt-1 text-gray-600">
                You are logged in as <span class="font-medium text-primary-600">{{ authStore.user?.role }}</span> for {{ tenantConfigStore.config.displayName }}.
              </p>
              <div class="mt-4 flex items-center space-x-4">
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800">
                  Online
                </span>
                <span class="text-sm text-gray-500">
                  Last login: Today
                </span>
              </div>
            </div>
          </div>
        </div>

        <!-- Legacy API Card -->
        <div class="card mb-8">
          <div class="flex items-start space-x-4">
            <div class="flex-shrink-0">
              <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center">
                <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14M5 12a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v4a2 2 0 01-2 2M5 12a2 2 0 00-2 2v4a2 2 0 002 2h14a2 2 0 002-2v-4a2 2 0 00-2-2m-2-4h.01M17 16h.01" />
                </svg>
              </div>
            </div>
            <div class="flex-1">
              <h3 class="text-xl font-semibold text-gray-900">
                Legacy System Integration
              </h3>
              <p class="mt-1 text-gray-600">
                Response from .NET Framework 4.8 API (Windows Container)
              </p>
              <div class="mt-4 p-4 bg-gray-50 rounded-lg">
                <div v-if="legacyLoading" class="flex items-center text-gray-500">
                  <svg class="animate-spin -ml-1 mr-3 h-5 w-5 text-purple-600" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                  </svg>
                  Loading...
                </div>
                <div v-else-if="legacyError" class="text-red-600">
                  <span class="font-medium">Error:</span> {{ legacyError }}
                </div>
                <div v-else-if="legacyGreeting" class="space-y-2">
                  <p class="text-lg font-medium text-purple-700">{{ legacyGreeting.message }}</p>
                  <p class="text-sm text-gray-500">
                    <span class="font-medium">Source:</span> {{ legacyGreeting.source }}
                  </p>
                  <p class="text-sm text-gray-500">
                    <span class="font-medium">Timestamp:</span> {{ new Date(legacyGreeting.timestamp).toLocaleString() }}
                  </p>
                </div>
              </div>
              <button
                @click="fetchLegacyGreeting"
                class="mt-4 inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md shadow-sm text-white bg-purple-600 hover:bg-purple-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-purple-500"
                :disabled="legacyLoading"
              >
                <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                </svg>
                Refresh
              </button>
            </div>
          </div>
        </div>
        
        <!-- User List -->
        <UserList />
      </div>
    </main>
  </div>
</template>

<script setup>
import Header from '../components/common/AppHeader.vue'
import UserList from '../components/tenant/UserList.vue'
import { useAuthStore } from '../stores/auth.js'
import { useTenantStore } from '../stores/tenant.js'
import { useTenantConfigStore } from '../stores/tenantConfig.js'
import { useDocumentTitle } from '../composables/useDocumentTitle.js'
import { getLegacyApi } from '../utils/api.js'
import { onMounted, ref } from 'vue'

const authStore = useAuthStore()
const tenantStore = useTenantStore()
const tenantConfigStore = useTenantConfigStore()

// Legacy API state
const legacyGreeting = ref(null)
const legacyLoading = ref(false)
const legacyError = ref(null)

// Use the document title composable
useDocumentTitle()

// Fetch greeting from Legacy API
const fetchLegacyGreeting = async () => {
  legacyLoading.value = true
  legacyError.value = null

  try {
    const legacyApi = await getLegacyApi()
    const response = await legacyApi.get('/api/greet')
    legacyGreeting.value = response
  } catch (err) {
    legacyError.value = err.message || 'Failed to connect to Legacy API'
    console.error('Legacy API error:', err)
  } finally {
    legacyLoading.value = false
  }
}

onMounted(async () => {
  // Tenant config should already be loaded by main.js
  // Only load if not already initialized (shouldn't happen normally)
  if (!tenantConfigStore.initialized) {
    try {
      await tenantConfigStore.loadTenantConfig()
    } catch (error) {
      // Error is already handled in the store
    }
  }

  // Fetch legacy greeting on mount
  await fetchLegacyGreeting()
})
</script>