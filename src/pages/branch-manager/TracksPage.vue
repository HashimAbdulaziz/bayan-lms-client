<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import dayjs from 'dayjs'
import { useTracks } from '@/composables/useTracks'
import TrackHistoryModal from '@/components/branch-manager/TrackHistoryModal.vue'
import type { ActiveCohort, Track } from '@/types/cohort.types'

const router = useRouter()
const {
    tracks,
    loading,
    error,
    totalStudents,
    activeCohortsCount,
    hasClosedCohorts,
    fetchTracks,
    fetchTrackHistory,
} = useTracks()

const historyOpen = ref(false)
const historyLoading = ref(false)
const historyTrackName = ref('')
const historyCohorts = ref<ActiveCohort[]>([])

function formatDate(date: string | null | undefined): string {
    if (!date) return '—'
    return dayjs(date).format('MMM D, YYYY')
}

function formatMonthYear(date: string | null): string {
    if (!date) return '—'
    return dayjs(date).format('MMM YYYY')
}

function formatEndDate(cohort: ActiveCohort): string {
    if (!cohort.ended_at) return 'Ongoing'
    return `Ends ${formatDate(cohort.ended_at)}`
}

function pastCohortsLabel(track: Track): string {
    const past = track.cohorts_count - (track.active_cohort ? 1 : 0)
    if (past <= 0) return ''
    return past === 1 ? '1 previous cohort' : `${past} previous cohorts`
}

function goToNewCohort(): void {
    router.push({ name: 'branch-manager-cohorts' })
}

function goToCohortDetail(cohortId: number): void {
    router.push({ name: 'branch-manager-cohort-detail', params: { cohortId } })
}

async function openHistory(track: Track): Promise<void> {
    historyTrackName.value = track.name
    historyCohorts.value = []
    historyOpen.value = true
    historyLoading.value = true
    try {
        historyCohorts.value = await fetchTrackHistory(track.id)
    } finally {
        historyLoading.value = false
    }
}

function closeHistory(): void {
    historyOpen.value = false
}

onMounted(() => fetchTracks())
</script>

<template>
    <div class="max-w-7xl mx-auto pb-10">

        <!-- Page header -->
        <header class="mb-8">
            <div class="flex flex-wrap items-start justify-between gap-4">
                <div>
                    <p class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase mb-2">
                        Branch overview
                    </p>
                    <h1 class="font-serif text-[36px] text-[#1A0000] leading-tight">Tracks &amp; Cohorts</h1>
                </div>
                <button
                    type="button"
                    class="h-9.5 px-4 rounded-[6px] bg-[#940002] text-white font-sans text-[13px] font-medium hover:bg-[#7a0002] transition-colors"
                    @click="goToNewCohort"
                >
                    + New Cohort
                </button>
            </div>
            <hr class="border-[#C9BDB8] mt-4" />
        </header>

        <!-- Error -->
        <div
            v-if="error && !loading"
            class="mb-6 p-4 rounded-[10px] border border-[#991B1B] bg-[#FEE2E2] text-[#991B1B] font-sans text-[14px] flex flex-wrap items-center justify-between gap-3"
        >
            <span>{{ error }}</span>
            <button
                type="button"
                class="h-8.5 px-3 text-[13px] font-medium border border-[#991B1B] rounded-[6px] hover:bg-white transition-colors"
                @click="fetchTracks"
            >
                Retry
            </button>
        </div>

        <!-- Summary stats -->
        <div v-if="!loading && !error" class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
            <div class="bg-white rounded-[10px] border border-[#C9BDB8] p-6">
                <p class="font-sans text-[32px] font-medium text-[#1A0000] tabular-nums leading-none">{{ tracks.length }}</p>
                <p class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase mt-2">Total Tracks</p>
            </div>
            <div class="bg-white rounded-[10px] border border-[#C9BDB8] p-6">
                <p class="font-sans text-[32px] font-medium text-[#1A0000] tabular-nums leading-none">{{ activeCohortsCount }}</p>
                <p class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase mt-2">Active Cohorts</p>
            </div>
            <div class="bg-white rounded-[10px] border border-[#C9BDB8] p-6">
                <p class="font-sans text-[32px] font-medium text-[#1A0000] tabular-nums leading-none">{{ totalStudents }}</p>
                <p class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase mt-2">Total Students</p>
            </div>
        </div>

        <!-- Loading skeleton -->
        <div v-if="loading" class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div
                v-for="n in 4"
                :key="n"
                class="bg-white rounded-[10px] border border-[#C9BDB8] p-6 animate-pulse"
            >
                <div class="h-5 bg-[#E6DDD4] rounded w-2/3 mb-4" />
                <div class="h-3.5 bg-[#E6DDD4] rounded w-1/4 mb-6" />
                <div class="space-y-3">
                    <div class="h-3.5 bg-[#E6DDD4] rounded w-full" />
                    <div class="h-3.5 bg-[#E6DDD4] rounded w-3/4" />
                    <div class="h-3.5 bg-[#E6DDD4] rounded w-1/2" />
                </div>
                <div class="h-8 bg-[#E6DDD4] rounded-[6px] w-28 mt-6" />
            </div>
        </div>

        <!-- Empty -->
        <div
            v-else-if="!error && tracks.length === 0"
            class="bg-white rounded-[10px] border border-[#C9BDB8] p-16 text-center"
        >
            <p class="font-serif text-[22px] text-[#1A0000] mb-2">No tracks configured yet</p>
            <p class="font-sans text-[14px] text-[#888888]">Contact your system administrator to set up tracks.</p>
        </div>

        <!-- Tracks grid -->
        <div v-else-if="!error" class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <article
                v-for="track in tracks"
                :key="track.id"
                class="bg-white rounded-[10px] border border-[#C9BDB8] p-6 flex flex-col hover:border-[#C9B8B0] transition-colors"
            >
                <!-- Track name + status badge -->
                <div class="flex flex-wrap items-start justify-between gap-2 mb-5">
                    <h2 class="font-display text-[17px] font-semibold text-[#1A0000] leading-snug">{{ track.name }}</h2>
                    <span
                        v-if="track.active_cohort"
                        class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full font-sans text-[11px] font-semibold tracking-wider uppercase bg-[#D1FAE5] text-[#2D6A4F] shrink-0"
                    >
                        <span class="w-1.5 h-1.5 rounded-full bg-[#2D6A4F]" aria-hidden="true" />
                        Active
                    </span>
                    <span
                        v-else
                        class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full font-sans text-[11px] font-semibold tracking-wider uppercase bg-[#F0EBE6] text-[#888888] shrink-0"
                    >
                        <span class="w-1.5 h-1.5 rounded-full bg-[#BBBBBB]" aria-hidden="true" />
                        No active cohort
                    </span>
                </div>

                <!-- Active cohort details -->
                <div v-if="track.active_cohort" class="flex-1 space-y-2 mb-6">
                    <p class="font-sans text-[11px] text-[#888888] tracking-[1.5px] uppercase mb-2">Current cohort</p>
                    <p class="font-sans text-[15px] font-semibold text-[#1A0000]">{{ track.active_cohort.name }}</p>
                    <div class="flex flex-wrap items-center gap-x-4 gap-y-1 mt-2">
                        <span class="font-sans text-[13px] text-[#666666]">
                            {{ track.active_cohort.students_count }} student{{ track.active_cohort.students_count !== 1 ? 's' : '' }}
                        </span>
                        <span class="text-[#C9BDB8]">·</span>
                        <span class="font-sans text-[13px] text-[#666666]">
                            Started {{ formatDate(track.active_cohort.started_at) }}
                        </span>
                        <span class="text-[#C9BDB8]">·</span>
                        <span class="font-sans text-[13px] text-[#666666]">
                            {{ formatEndDate(track.active_cohort) }}
                        </span>
                    </div>
                </div>

                <!-- No active cohort state -->
                <div v-else class="flex-1 mb-6">
                    <p class="font-sans text-[14px] text-[#888888] italic">No active cohort running</p>
                    <p v-if="pastCohortsLabel(track)" class="font-sans text-[13px] text-[#AAAAAA] mt-1.5">
                        {{ pastCohortsLabel(track) }}
                    </p>
                </div>

                <!-- Actions -->
                <div class="flex flex-wrap items-center gap-2 pt-4 border-t border-[#E6DDD4]">
                    <button
                        v-if="track.active_cohort"
                        type="button"
                        class="h-8.5 px-4 rounded-[6px] bg-[#940002] text-white font-sans text-[13px] font-medium hover:bg-[#7a0002] transition-colors"
                        @click="goToCohortDetail(track.active_cohort!.id)"
                    >
                        View Cohort →
                    </button>
                    <button
                        type="button"
                        class="h-8.5 px-4 rounded-[6px] border border-[#C9BDB8] text-[#1A0000] font-sans text-[13px] font-medium hover:border-[#940002] hover:text-[#940002] transition-colors"
                        @click="goToNewCohort"
                    >
                        Create Cohort
                    </button>
                    <button
                        v-if="track.cohorts_count > 0"
                        type="button"
                        class="h-8.5 px-3 font-sans text-[13px] text-[#888888] hover:text-[#1A0000] transition-colors"
                        @click="openHistory(track)"
                    >
                        View History
                    </button>
                </div>
            </article>
        </div>

        <p
            v-if="!loading && !error && tracks.length > 0 && !hasClosedCohorts"
            class="mt-8 font-sans text-[13px] text-[#AAAAAA] text-center"
        >
            No closed cohorts yet
        </p>

        <TrackHistoryModal
            :open="historyOpen"
            :track-name="historyTrackName"
            :cohorts="historyCohorts"
            :loading="historyLoading"
            :format-month-year="formatMonthYear"
            @close="closeHistory"
        />
    </div>
</template>
