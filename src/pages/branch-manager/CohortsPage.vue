<script setup lang="ts">
import { ref, reactive, onMounted, computed } from 'vue'
import dayjs from 'dayjs'
import { useCohorts } from '@/composables/useCohorts'
import ConfirmDialog from '@/components/common/ConfirmDialog.vue'
import TextInput from '@/components/forms/TextInput.vue'
import SubmitButton from '@/components/forms/SubmitButton.vue'

const {
    cohorts,
    tracks,
    trackAdmins,
    loadingCohorts,
    loadingTracks,
    creating,
    closing,
    formError,
    fieldErrors,
    fetchAll,
    createCohort,
    closeCohort,
    trackHasActiveCohort
} = useCohorts()

const form = reactive({
    track_id: null as number | null,
    name: '',
    started_at: dayjs().format('YYYY-MM-DD'),
    ended_at: null as string | null,
    admin_ids: [] as number[],
})

const adminSearch = ref('')
const showAdminDropdown = ref(false)

const filters = reactive({
    search: '',
    trackId: 'all' as number | 'all',
    status: 'all' as 'all' | 'active' | 'closed'
})

const activeWarning = computed(() => {
    if (!form.track_id) return null
    return trackHasActiveCohort(form.track_id) ? '⚠ This track already has an active cohort' : null
})

const filteredTrackAdmins = computed(() => {
    const search = adminSearch.value.toLowerCase()
    return trackAdmins.value.filter(a =>
        !form.admin_ids.includes(a.id) &&
        (a.name.toLowerCase().includes(search) || a.email.toLowerCase().includes(search))
    )
})

const selectedAdminObjects = computed(() =>
    trackAdmins.value.filter(a => form.admin_ids.includes(a.id))
)

const filteredRows = computed(() => {
    return cohorts.value.filter(c => {
        const matchesSearch = c.name.toLowerCase().includes(filters.search.toLowerCase())
        const matchesTrack = filters.trackId === 'all' || c.track.id === filters.trackId
        const matchesStatus = filters.status === 'all' || c.status === filters.status
        return matchesSearch && matchesTrack && matchesStatus
    })
})

const isFormValid = computed(() => {
    return !!form.track_id &&
           form.name.length >= 3 &&
           !!form.started_at &&
           form.admin_ids.length > 0 &&
           (!form.ended_at || dayjs(form.ended_at).isAfter(dayjs(form.started_at)))
})

async function handleCreate() {
    if (!isFormValid.value || form.track_id === null) return
    try {
        await createCohort({
            ...form,
            track_id: form.track_id as number,
            ended_at: form.ended_at || null
        })
        Object.assign(form, {
            track_id: null,
            name: '',
            started_at: dayjs().format('YYYY-MM-DD'),
            ended_at: null,
            admin_ids: []
        })
        document.getElementById('cohorts-table')?.scrollIntoView({ behavior: 'smooth' })
    } catch {
        // error handled in composable
    }
}

interface ClosableCohort { id: number; name?: string }
const cohortToClose = ref<ClosableCohort | null>(null)

function confirmClose(cohort: ClosableCohort) {
    cohortToClose.value = cohort
}

async function handleClose() {
    if (!cohortToClose.value) return
    try {
        await closeCohort(cohortToClose.value.id)
        cohortToClose.value = null
    } catch {
        // handled by composable
    }
}

function removeAdmin(id: number) {
    form.admin_ids = form.admin_ids.filter(aid => aid !== id)
}

function selectAdmin(id: number) {
    form.admin_ids.push(id)
    adminSearch.value = ''
    showAdminDropdown.value = false
}

onMounted(fetchAll)
</script>

<template>
    <div class="max-w-7xl mx-auto pb-10">

        <!-- Page header -->
        <header class="mb-8">
            <p class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase mb-2">
                Administration — Cohorts
            </p>
            <h1 class="font-serif text-[36px] text-[#1A0000] leading-tight">Cohorts Setup</h1>
            <hr class="border-[#C9BDB8] mt-4" />
        </header>

        <!-- Create form -->
        <div class="mb-10">
            <div class="bg-white rounded-[10px] border border-[#C9BDB8] p-6">
                <h2 class="font-sans text-[16px] font-semibold text-[#1A0000] mb-6">Create New Cohort</h2>

                <form @submit.prevent="handleCreate" class="space-y-6">

                    <!-- Track + Name -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div class="flex flex-col gap-1.5">
                            <label class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase">
                                Track <span class="text-[#C41E14]">*</span>
                            </label>
                            <div class="relative">
                                <select
                                    v-model="form.track_id"
                                    class="w-full h-10 px-3 rounded-[6px] border border-[#C9BDB8] bg-white font-sans text-[14px] text-[#1A0000] focus:outline-none focus:border-[#940002] appearance-none disabled:opacity-50 transition-colors"
                                    :disabled="loadingTracks"
                                >
                                    <option :value="null" disabled>Select a track</option>
                                    <option v-for="t in tracks" :key="t.id" :value="t.id">{{ t.name }}</option>
                                </select>
                                <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none text-[#888888]">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                                    </svg>
                                </div>
                            </div>
                            <p v-if="activeWarning" class="font-sans text-[12px] text-[#92400E] mt-0.5">{{ activeWarning }}</p>
                        </div>

                        <TextInput
                            v-model="form.name"
                            label="Cohort Name"
                            placeholder="e.g. Web — Intake 46"
                            required
                            :error="fieldErrors.name"
                        />
                    </div>

                    <!-- Dates -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div class="flex flex-col gap-1.5">
                            <label class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase">
                                Start Date <span class="text-[#C41E14]">*</span>
                            </label>
                            <input
                                type="date"
                                v-model="form.started_at"
                                class="h-10 px-3 rounded-[6px] border border-[#C9BDB8] bg-white font-sans text-[14px] text-[#1A0000] focus:outline-none focus:border-[#940002] transition-colors"
                            />
                        </div>
                        <div class="flex flex-col gap-1.5">
                            <label class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase">
                                End Date
                                <span class="text-[#AAAAAA] normal-case tracking-normal ml-1 text-[10px]">(optional)</span>
                            </label>
                            <input
                                type="date"
                                v-model="form.ended_at"
                                class="h-10 px-3 rounded-[6px] border border-[#C9BDB8] bg-white font-sans text-[14px] text-[#1A0000] focus:outline-none focus:border-[#940002] transition-colors"
                            />
                        </div>
                    </div>

                    <!-- Track Admin assignment -->
                    <div class="flex flex-col gap-1.5">
                        <label class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase">
                            Assign Track Admin(s) <span class="text-[#C41E14]">*</span>
                        </label>
                        <div class="relative">
                            <input
                                type="text"
                                v-model="adminSearch"
                                placeholder="Search and select Track Admins…"
                                @focus="showAdminDropdown = true"
                                class="w-full h-10 px-3 rounded-[6px] border border-[#C9BDB8] bg-white font-sans text-[14px] text-[#1A0000] placeholder:text-[#BBBBBB] focus:outline-none focus:border-[#940002] transition-colors"
                            />
                            <div
                                v-if="showAdminDropdown && filteredTrackAdmins.length > 0"
                                class="absolute z-20 w-full mt-1 bg-white border border-[#C9BDB8] rounded-[6px] max-h-48 overflow-y-auto"
                            >
                                <div
                                    v-for="admin in filteredTrackAdmins"
                                    :key="admin.id"
                                    class="px-4 py-3 hover:bg-[#F5EDEA] cursor-pointer transition-colors"
                                    @click="selectAdmin(admin.id)"
                                >
                                    <p class="font-sans text-[14px] font-medium text-[#1A0000]">{{ admin.name }}</p>
                                    <p class="font-sans text-[12px] text-[#888888]">{{ admin.email }}</p>
                                </div>
                            </div>
                        </div>
                        <!-- Selected admin chips -->
                        <div v-if="selectedAdminObjects.length > 0" class="flex flex-wrap gap-2 mt-1">
                            <div
                                v-for="admin in selectedAdminObjects"
                                :key="admin.id"
                                class="flex items-center gap-1.5 bg-[#FEF1F0] border border-[#C41E14]/25 text-[#C41E14] px-2.5 py-1 rounded font-sans text-[12px] font-medium"
                            >
                                {{ admin.name }}
                                <button
                                    type="button"
                                    class="hover:text-[#7a0002] text-[16px] leading-none"
                                    @click="removeAdmin(admin.id)"
                                >
                                    &times;
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Form error -->
                    <div
                        v-if="formError"
                        class="p-3 rounded-[6px] border border-[#C41E14]/20 bg-[#FEE2E2] font-sans text-[13px] text-[#991B1B]"
                    >
                        {{ formError }}
                        <a
                            v-if="formError.includes('active cohort')"
                            href="#cohorts-table"
                            class="ml-2 underline font-medium"
                        >
                            View existing cohorts ↓
                        </a>
                    </div>

                    <SubmitButton
                        text="Create Cohort"
                        :loading="creating"
                        :disabled="!isFormValid || creating"
                        block
                    />
                </form>
            </div>
        </div>

        <!-- Cohorts table -->
        <div id="cohorts-table" class="bg-white rounded-[10px] border border-[#C9BDB8] overflow-hidden">
            <div class="px-6 py-5 border-b border-[#C9BDB8] flex flex-col md:flex-row md:items-center justify-between gap-4">
                <div class="flex items-center gap-3">
                    <h2 class="font-sans text-[16px] font-semibold text-[#1A0000]">All Cohorts</h2>
                    <span class="inline-flex items-center justify-center min-w-5.5 h-5.5 px-1.5 bg-[#F5EDEA] text-[#940002] rounded-full font-sans text-[11px] font-bold tabular-nums">
                        {{ cohorts.length }}
                    </span>
                </div>

                <div class="flex flex-wrap items-center gap-3">
                    <input
                        type="text"
                        v-model="filters.search"
                        placeholder="Search by name…"
                        class="h-9 px-3 rounded-[6px] border border-[#C9BDB8] font-sans text-[13px] text-[#1A0000] placeholder:text-[#BBBBBB] focus:outline-none focus:border-[#940002] w-44 transition-colors"
                    />
                    <div class="relative">
                        <select
                            v-model="filters.trackId"
                            class="h-9 pl-3 pr-8 rounded-[6px] border border-[#C9BDB8] font-sans text-[13px] text-[#1A0000] focus:outline-none focus:border-[#940002] appearance-none bg-white"
                        >
                            <option value="all">All Tracks</option>
                            <option v-for="t in tracks" :key="t.id" :value="t.id">{{ t.name }}</option>
                        </select>
                        <svg class="absolute right-2.5 top-1/2 -translate-y-1/2 pointer-events-none w-3 h-3 text-[#888888]" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                        </svg>
                    </div>
                    <div class="relative">
                        <select
                            v-model="filters.status"
                            class="h-9 pl-3 pr-8 rounded-[6px] border border-[#C9BDB8] font-sans text-[13px] text-[#1A0000] focus:outline-none focus:border-[#940002] appearance-none bg-white"
                        >
                            <option value="all">All Status</option>
                            <option value="active">Active</option>
                            <option value="closed">Closed</option>
                        </select>
                        <svg class="absolute right-2.5 top-1/2 -translate-y-1/2 pointer-events-none w-3 h-3 text-[#888888]" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                        </svg>
                    </div>
                </div>
            </div>

            <div class="overflow-x-auto">
                <table class="w-full min-w-195 font-sans border-collapse">
                    <thead>
                        <tr class="border-b border-[#C9BDB8] bg-[#F5EDEA]/50">
                            <th class="px-6 py-3 text-left text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Cohort Name</th>
                            <th class="px-6 py-3 text-left text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Track</th>
                            <th class="px-6 py-3 text-center text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Status</th>
                            <th class="px-6 py-3 text-center text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Students</th>
                            <th class="px-6 py-3 text-left text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Track Admins</th>
                            <th class="px-6 py-3 text-left text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Started</th>
                            <th class="px-6 py-3 text-right text-[11px] font-normal text-[#888888] tracking-[1.5px] uppercase">Actions</th>
                        </tr>
                    </thead>

                    <!-- Loading skeleton -->
                    <tbody v-if="loadingCohorts">
                        <tr v-for="i in 5" :key="i" class="border-b border-[#E6DDD4] animate-pulse">
                            <td class="px-6 py-4"><div class="h-3.5 w-36 bg-[#E6DDD4] rounded" /></td>
                            <td class="px-6 py-4"><div class="h-3.5 w-24 bg-[#E6DDD4] rounded" /></td>
                            <td class="px-6 py-4"><div class="h-5 w-16 mx-auto bg-[#E6DDD4] rounded-full" /></td>
                            <td class="px-6 py-4"><div class="h-3.5 w-8 mx-auto bg-[#E6DDD4] rounded" /></td>
                            <td class="px-6 py-4"><div class="h-3.5 w-28 bg-[#E6DDD4] rounded" /></td>
                            <td class="px-6 py-4"><div class="h-3.5 w-24 bg-[#E6DDD4] rounded" /></td>
                            <td class="px-6 py-4"><div class="h-7 w-16 ml-auto bg-[#E6DDD4] rounded-[6px]" /></td>
                        </tr>
                    </tbody>

                    <!-- Rows -->
                    <tbody v-else>
                        <tr
                            v-for="cohort in filteredRows"
                            :key="cohort.id"
                            class="border-b border-[#E6DDD4] last:border-b-0 hover:bg-[#FAFAFA] transition-colors"
                        >
                            <td class="px-6 py-4 text-[14px] font-medium text-[#1A0000]">{{ cohort.name }}</td>
                            <td class="px-6 py-4 text-[14px] text-[#666666]">{{ cohort.track?.name ?? '—' }}</td>
                            <td class="px-6 py-4 text-center">
                                <span
                                    class="inline-flex items-center px-2.5 py-0.5 rounded-full text-[11px] font-semibold tracking-wider uppercase"
                                    :class="cohort.status === 'active'
                                        ? 'bg-[#D1FAE5] text-[#2D6A4F]'
                                        : 'bg-[#F0EBE6] text-[#888888]'"
                                >
                                    {{ cohort.status }}
                                </span>
                            </td>
                            <td class="px-6 py-4 text-center text-[14px] font-medium tabular-nums text-[#1A0000]">
                                {{ cohort.students_count }}
                            </td>
                            <td class="px-6 py-4 text-[13px] text-[#666666] max-w-40 truncate">
                                {{ (cohort.track_admins ?? []).map((a: { name: string }) => a.name).slice(0, 2).join(', ') }}
                                <span v-if="(cohort.track_admins ?? []).length > 2" class="text-[11px] font-bold text-[#940002] ml-1">
                                    +{{ cohort.track_admins.length - 2 }} more
                                </span>
                            </td>
                            <td class="px-6 py-4 text-[13px] text-[#666666] tabular-nums">
                                {{ dayjs(cohort.started_at).format('MMM D, YYYY') }}
                            </td>
                            <td class="px-6 py-4 text-right">
                                <div class="flex items-center justify-end gap-2">
                                    <RouterLink
                                        :to="{ name: 'branch-manager-cohort-detail', params: { cohortId: cohort.id } }"
                                        class="h-7.5 px-3 inline-flex items-center text-[12px] font-medium rounded-[6px] text-[#666666] hover:text-[#1A0000] hover:bg-[#F0EBE6] transition-colors"
                                    >
                                        View
                                    </RouterLink>
                                    <button
                                        v-if="cohort.status === 'active'"
                                        type="button"
                                        class="h-7.5 px-3 text-[12px] font-medium rounded-[6px] border border-[#940002] text-[#940002] hover:bg-[#F5EDEA] transition-colors"
                                        @click="confirmClose(cohort)"
                                    >
                                        Close
                                    </button>
                                </div>
                            </td>
                        </tr>

                        <!-- Empty: no cohorts -->
                        <tr v-if="cohorts.length === 0">
                            <td colspan="7" class="px-6 py-16 text-center">
                                <p class="font-serif text-[20px] text-[#1A0000] mb-1">No cohorts yet</p>
                                <p class="font-sans text-[14px] text-[#888888]">Create your first cohort using the form above.</p>
                            </td>
                        </tr>
                        <!-- Empty: filtered -->
                        <tr v-else-if="filteredRows.length === 0">
                            <td colspan="7" class="px-6 py-12 text-center">
                                <p class="font-sans text-[14px] text-[#888888]">No cohorts match your filters.</p>
                                <button
                                    type="button"
                                    class="mt-2 font-sans text-[13px] text-[#940002] hover:underline"
                                    @click="Object.assign(filters, { search: '', trackId: 'all', status: 'all' })"
                                >
                                    Clear filters
                                </button>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Confirm close dialog -->
        <ConfirmDialog
            v-if="cohortToClose"
            :open="!!cohortToClose"
            :title="'Close ' + cohortToClose.name"
            :message="'Are you sure you want to close \'' + cohortToClose.name + '\'? Students will lose access and this cannot be undone.'"
            confirm-label="Close Cohort"
            :loading="closing"
            @confirm="handleClose"
            @cancel="cohortToClose = null"
        />
    </div>
</template>
