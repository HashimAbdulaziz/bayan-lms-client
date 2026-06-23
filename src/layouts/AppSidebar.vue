<script setup lang="ts">
import { computed } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useAuthStore } from "@/stores/auth.store";
import { ROLE_NAVIGATION } from "@/constants/navigation";
import { ROLES } from "@/constants/roles";

defineProps<{ open: boolean }>();

const auth = useAuthStore();
const route = useRoute();
const router = useRouter();

const navItems = computed(() => {
  if (!auth.role) return [];
  return ROLE_NAVIGATION[auth.role] ?? [];
});

const roleLabel = computed((): string => {
  const map: Record<string, string> = {
    [ROLES.BRANCH_MANAGER]: "Branch Manager",
    [ROLES.TRACK_ADMIN]:    "Track Admin",
    [ROLES.INSTRUCTOR]:     "Instructor",
    [ROLES.STUDENT]:        "Student",
  };
  return auth.role ? (map[auth.role] ?? "") : "";
});

const userInitials = computed((): string =>
  auth.user?.name
    ? auth.user.name
        .split(" ")
        .slice(0, 2)
        .map((n: string) => n[0])
        .join("")
        .toUpperCase()
    : "?",
);

const isActive = (name: string): boolean => route.name === name;

async function handleLogout(): Promise<void> {
  auth.logout();
  await router.push({ name: "login" });
}
</script>

<template>
  <aside
    class="fixed left-0 top-0 z-sidebar w-sidebar h-screen flex flex-col transition-transform duration-200"
    :class="open ? 'translate-x-0' : '-translate-x-full'"
    style="background-color: var(--sidebar);"
    aria-label="Main navigation"
  >
    <!-- Brand — same height as topbar so it aligns flush with the header -->
    <div
      class="h-topbar flex items-center px-5 shrink-0"
      style="border-bottom: 1px solid var(--sidebar-border);"
    >
      <img
        src="@/assets/images/itiLogo.png"
        alt="Information Technology Institute"
        class="h-9 w-auto object-contain select-none"
        style="filter: brightness(0) invert(1);"
        draggable="false"
      />
    </div>

    <!-- Navigation -->
    <nav class="flex-1 overflow-y-auto py-2 px-2" aria-label="Sidebar navigation">
      <ul role="list" class="space-y-0.5">
        <li v-for="item in navItems" :key="item.name">
          <RouterLink
            :to="{ name: item.name }"
            :aria-current="isActive(item.name) ? 'page' : undefined"
            class="group relative flex items-center gap-3 px-3 py-2.5 rounded-md font-display text-[13.5px] font-medium transition-all duration-150 focus-visible:outline-2"
            :style="
              isActive(item.name)
                ? 'color: #ffffff; background-color: var(--sidebar-accent); outline-color: var(--sidebar-ring);'
                : 'color: rgba(255,255,255,0.55); outline-color: var(--sidebar-ring);'
            "
            :class="isActive(item.name) ? '' : 'hover:bg-[rgba(255,255,255,0.07)] hover:text-white!'"
          >
            <!-- Active left accent bar -->
            <span
              v-if="isActive(item.name)"
              class="absolute left-0 top-1/2 -translate-y-1/2 w-0.5 h-5 rounded-full"
              style="background-color: var(--sidebar-primary);"
              aria-hidden="true"
            />

            <!-- Icon -->
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="w-4.25 h-4.25 shrink-0 transition-colors"
              :style="
                isActive(item.name)
                  ? 'color: var(--sidebar-primary);'
                  : 'color: rgba(255,255,255,0.35);'
              "
              :class="isActive(item.name) ? '' : 'group-hover:text-white/70!'"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="1.75"
              aria-hidden="true"
            >
              <path stroke-linecap="round" stroke-linejoin="round" :d="item.icon" />
            </svg>

            <span class="truncate">{{ item.label }}</span>
          </RouterLink>
        </li>
      </ul>
    </nav>

    <!-- User footer -->
    <div
      class="px-3 py-3"
      style="border-top: 1px solid var(--sidebar-border);"
    >
      <div class="flex items-center gap-3 px-2 py-2 rounded-md group cursor-default">
        <div
          class="w-7 h-7 rounded-full flex items-center justify-center shrink-0 border"
          style="background-color: rgba(196,30,20,0.15); border-color: rgba(196,30,20,0.3);"
        >
          <span
            class="font-display text-[11px] font-semibold select-none"
            style="color: var(--sidebar-primary);"
          >
            {{ userInitials }}
          </span>
        </div>
        <div class="min-w-0 flex-1">
          <p class="font-display text-[13px] font-semibold text-white truncate leading-none">
            {{ auth.user?.name }}
          </p>
          <p
            class="font-sans text-[11px] font-medium truncate mt-0.5"
            style="color: rgba(255,255,255,0.4);"
          >
            {{ roleLabel }}
          </p>
        </div>
        <button
          type="button"
          aria-label="Sign out"
          class="shrink-0 w-7 h-7 flex items-center justify-center rounded-md opacity-0 group-hover:opacity-100 transition-all"
          style="color: rgba(255,255,255,0.4);"
          @mouseenter="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.8)')"
          @mouseleave="(e) => ((e.currentTarget as HTMLElement).style.color = 'rgba(255,255,255,0.4)')"
          @click="handleLogout"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="w-4 h-4"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            stroke-width="1.75"
            aria-hidden="true"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"
            />
          </svg>
        </button>
      </div>
    </div>
  </aside>
</template>
