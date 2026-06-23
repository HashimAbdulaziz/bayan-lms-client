<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import TextInput from '@/components/forms/TextInput.vue'
import SelectInput from '@/components/forms/SelectInput.vue'
import RoleBadge from '@/components/shared/RoleBadge.vue'
import AccountFormModal from '@/components/forms/AccountFormModal.vue'
import api from '@/api/axios'

interface UserAccount {
    id: number
    name: string
    email: string
    role: string
    expiry_date?: string
}

const users = ref<UserAccount[]>([])
const cohorts = ref<{ label: string; value: number }[]>([])
const isLoading = ref(true)

const searchQuery = ref('')
const roleFilter = ref('')

const isModalOpen = ref(false)
const selectedUser = ref<UserAccount | null>(null)
const successMessage = ref('')

const roleOptions = [
    { label: 'Student', value: 'student' },
    { label: 'Instructor', value: 'instructor' },
    { label: 'Track Admin', value: 'track_admin' },
    { label: 'Branch Manager', value: 'branch_manager' }
]

const filteredUsers = computed(() =>
    users.value.filter(user => {
        const matchesSearch =
            user.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
            user.email.toLowerCase().includes(searchQuery.value.toLowerCase())
        const matchesRole = roleFilter.value ? user.role === roleFilter.value : true
        return matchesSearch && matchesRole
    })
)

async function fetchData(): Promise<void> {
    isLoading.value = true
    try {
        const userRes = await api.get('/v1/auth/users')
        users.value = userRes.data?.data || userRes.data || []

        const cohortRes = await api.get('/v1/cohorts')
        const rawCohorts = cohortRes.data?.data || cohortRes.data || []
        cohorts.value = rawCohorts.map((c: { name: string; id: number }) => ({ label: c.name, value: c.id }))
    } catch (error) {
        console.error('Failed to fetch platform data', error)
    } finally {
        isLoading.value = false
    }
}

function openCreate(): void {
    selectedUser.value = null
    isModalOpen.value = true
}

function openEdit(user: UserAccount): void {
    selectedUser.value = user
    isModalOpen.value = true
}

async function onModalSuccess(message: string): Promise<void> {
    isModalOpen.value = false
    successMessage.value = message
    setTimeout(() => { successMessage.value = '' }, 3000)
    await fetchData()
}

onMounted(() => fetchData())
</script>

<template>
    <div class="max-w-7xl mx-auto pb-10">

        <!-- Page header -->
        <header class="mb-8">
            <div class="flex flex-wrap items-start justify-between gap-4">
                <div>
                    <p class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase mb-2">
                        Administration
                    </p>
                    <h1 class="font-serif text-[36px] text-[#1A0000] leading-tight">Account Management</h1>
                    <p class="font-sans text-[14px] text-[#888888] mt-1">Provision and manage platform access.</p>
                </div>
                <button
                    type="button"
                    class="h-9.5 px-4 font-sans text-[13px] font-medium rounded-[6px] bg-[#940002] text-white hover:bg-[#7a0002] transition-colors"
                    @click="openCreate"
                >
                    + Provision Account
                </button>
            </div>
            <hr class="border-[#C9BDB8] mt-4" />
        </header>

        <!-- Filters -->
        <div class="flex flex-col sm:flex-row gap-4 mb-6 bg-white p-4 rounded-[10px] border border-[#C9BDB8]">
            <div class="flex-1">
                <TextInput v-model="searchQuery" label="Search Accounts" placeholder="Search by name or email…" />
            </div>
            <div class="w-full sm:w-64">
                <SelectInput v-model="roleFilter" label="Filter by Role" :options="roleOptions" placeholder="All Roles" />
            </div>
        </div>

        <!-- Table -->
        <div class="bg-white rounded-[10px] border border-[#C9BDB8] overflow-hidden">
            <table class="w-full text-left font-sans">
                <thead class="bg-[#F5EDEA]/50 border-b border-[#C9BDB8]">
                    <tr>
                        <th class="px-6 py-3 text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Name</th>
                        <th class="px-6 py-3 text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Email</th>
                        <th class="px-6 py-3 text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Role</th>
                        <th class="px-6 py-3 text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase text-right">Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- Loading skeleton -->
                    <template v-if="isLoading">
                        <tr v-for="n in 6" :key="n" class="border-b border-[#E6DDD4] animate-pulse">
                            <td class="px-6 py-4"><div class="h-3.5 w-32 bg-[#E6DDD4] rounded" /></td>
                            <td class="px-6 py-4"><div class="h-3.5 w-44 bg-[#E6DDD4] rounded" /></td>
                            <td class="px-6 py-4"><div class="h-5 w-24 bg-[#E6DDD4] rounded-full" /></td>
                            <td class="px-6 py-4"><div class="h-3.5 w-10 ml-auto bg-[#E6DDD4] rounded" /></td>
                        </tr>
                    </template>

                    <!-- Empty -->
                    <tr v-else-if="filteredUsers.length === 0">
                        <td colspan="4" class="px-6 py-16 text-center">
                            <p class="font-serif text-[20px] text-[#1A0000] mb-1">No accounts found</p>
                            <p class="font-sans text-[14px] text-[#888888]">Try adjusting your search or filter.</p>
                        </td>
                    </tr>

                    <!-- Rows -->
                    <tr
                        v-else
                        v-for="user in filteredUsers"
                        :key="user.id"
                        class="border-b border-[#E6DDD4] last:border-b-0 hover:bg-[#FAFAFA] transition-colors"
                    >
                        <td class="px-6 py-4 text-[14px] font-medium text-[#1A0000]">{{ user.name }}</td>
                        <td class="px-6 py-4 text-[14px] text-[#666666]">{{ user.email }}</td>
                        <td class="px-6 py-4"><RoleBadge :role="user.role" /></td>
                        <td class="px-6 py-4 text-right">
                            <button
                                type="button"
                                class="text-[13px] font-medium text-[#940002] hover:underline"
                                @click="openEdit(user)"
                            >
                                Edit
                            </button>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

        <AccountFormModal
            :is-open="isModalOpen"
            :edit-user="selectedUser"
            :cohorts="cohorts"
            @close="isModalOpen = false"
            @success="onModalSuccess"
        />

        <Teleport to="body">
            <Transition name="toast">
                <div
                    v-if="successMessage"
                    class="fixed top-6 right-6 z-200 flex items-center gap-3 bg-white border border-[#C9BDB8] px-4 py-3 rounded-[10px]"
                >
                    <svg class="w-5 h-5 text-[#2D6A4F] shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                    </svg>
                    <p class="font-sans font-medium text-[14px] text-[#1A0000]">{{ successMessage }}</p>
                </div>
            </Transition>
        </Teleport>
    </div>
</template>

<style scoped>
.toast-enter-active,
.toast-leave-active { transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1); }
.toast-enter-from { opacity: 0; transform: translateY(-8px) scale(0.97); }
.toast-leave-to { opacity: 0; transform: translateY(-8px) scale(0.97); }
</style>
