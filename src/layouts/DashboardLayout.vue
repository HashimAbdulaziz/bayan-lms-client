<script setup lang="ts">
import { ref } from 'vue'
import AppHeader  from '@/layouts/AppHeader.vue'
import AppSidebar from '@/layouts/AppSidebar.vue'
import AppFooter  from '@/layouts/AppFooter.vue'
import StudentProfile from '@/components/shared/StudentProfile.vue'

const sidebarOpen = ref<boolean>(true)
</script>

<template>
  <div class="min-h-screen bg-background flex flex-col">
    <AppHeader
      :sidebar-open="sidebarOpen"
      @toggle-sidebar="sidebarOpen = !sidebarOpen"
    />

    <div class="flex flex-1">
      <AppSidebar :open="sidebarOpen" />

      <main
        class="flex-1 flex flex-col min-h-[calc(100vh-56px)] transition-all duration-200"
        :class="sidebarOpen ? 'ml-[240px]' : 'ml-0'"
      >
        <div class="flex-1 px-8 py-8 w-full">
          <slot>
            <RouterView />
          </slot>
        </div>
        <AppFooter />
      </main>
    </div>
    
    <StudentProfile />
  </div>
</template>
