<script setup lang="ts">
import { ref, computed } from "vue";
import { useRouter } from "vue-router";
import { useAuthStore } from "@/stores/auth.store";
import { useRole } from "@/composables/useRole";
import { ROLES } from "@/constants/roles";

const props = withDefaults(defineProps<{ sidebarOpen?: boolean }>(), { sidebarOpen: true });
const emit = defineEmits<{ "toggle-sidebar": [] }>();

const auth = useAuthStore();
const router = useRouter();
const { profileRoute } = useRole();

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

const userMenuOpen = ref<boolean>(false);

function toggleUserMenu(): void {
  userMenuOpen.value = !userMenuOpen.value;
}
function closeUserMenu(): void {
  userMenuOpen.value = false;
}

async function handleLogout(): Promise<void> {
  auth.logout();
  await router.push({ name: "login" });
}

async function goToProfile(): Promise<void> {
  closeUserMenu();
  await router.push({ name: profileRoute.value });
}

interface ClickOutsideEl extends HTMLElement {
  _clickOutside: (event: MouseEvent) => void;
}

const vClickOutside = {
  mounted(el: ClickOutsideEl, binding: { value: (event: MouseEvent) => void }) {
    el._clickOutside = (event: MouseEvent) => {
      if (!(el === event.target || el.contains(event.target as Node))) {
        binding.value(event);
      }
    };
    setTimeout(() => document.addEventListener("click", el._clickOutside), 0);
  },
  unmounted(el: ClickOutsideEl) {
    document.removeEventListener("click", el._clickOutside);
  },
};
</script>

<template>
  <header
    class="fixed top-0 right-0 z-topbar h-topbar bg-card border-b border-border flex items-center px-4 gap-3 transition-[left] duration-200"
    :style="props.sidebarOpen ? 'left: 240px' : 'left: 0'"
  >
    <!-- Hamburger -->
    <button
      type="button"
      aria-label="Toggle sidebar"
      class="w-8 h-8 flex flex-col justify-center items-center gap-[5px] rounded-btn text-foreground/60 hover:text-foreground hover:bg-secondary transition-colors focus-visible:outline focus-visible:outline-2 focus-visible:outline-ring"
      @click="emit('toggle-sidebar')"
    >
      <span
        class="block w-[18px] h-[1.5px] bg-current rounded-full transition-all duration-200"
        :class="props.sidebarOpen ? 'translate-y-[6px] rotate-45' : ''"
      />
      <span
        class="block w-[18px] h-[1.5px] bg-current rounded-full transition-all duration-200"
        :class="props.sidebarOpen ? 'opacity-0' : ''"
      />
      <span
        class="block w-[18px] h-[1.5px] bg-current rounded-full transition-all duration-200"
        :class="props.sidebarOpen ? '-translate-y-[6px] -rotate-45' : ''"
      />
    </button>

    <!-- ITI logo — visible when sidebar is collapsed -->
    <Transition
      enter-active-class="transition-all duration-200 ease-out"
      enter-from-class="opacity-0 -translate-x-2"
      enter-to-class="opacity-100 translate-x-0"
      leave-active-class="transition-all duration-150 ease-in"
      leave-from-class="opacity-100 translate-x-0"
      leave-to-class="opacity-0 -translate-x-2"
    >
      <img
        v-if="!props.sidebarOpen"
        src="@/assets/images/itiLogo.png"
        alt="Information Technology Institute"
        class="h-10 w-auto object-contain select-none"
        draggable="false"
      />
    </Transition>

    <div class="flex-1" />

    <!-- Right controls -->
    <div class="flex items-center gap-1.5">
      <!-- Role badge -->
      <span
        v-if="roleLabel"
        class="hidden md:inline-flex items-center px-2.5 h-6 rounded-full border border-border font-sans text-[11px] font-medium text-muted-foreground tracking-wider uppercase select-none"
      >
        {{ roleLabel }}
      </span>

      <!-- Notifications -->
      <button
        type="button"
        aria-label="Notifications"
        class="relative w-9 h-9 flex items-center justify-center rounded-btn text-muted-foreground hover:text-foreground hover:bg-secondary transition-colors focus-visible:outline focus-visible:outline-2 focus-visible:outline-ring"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="w-[18px] h-[18px]"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="1.75"
          aria-hidden="true"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"
          />
        </svg>
      </button>

      <!-- User avatar + dropdown -->
      <div class="relative">
        <button
          type="button"
          :aria-expanded="userMenuOpen"
          aria-haspopup="true"
          aria-label="User menu"
          class="flex items-center gap-2 ml-1 rounded-btn focus-visible:outline focus-visible:outline-2 focus-visible:outline-ring"
          @click="toggleUserMenu"
        >
          <span
            class="w-8 h-8 rounded-full bg-primary flex items-center justify-center font-display text-xs font-semibold text-primary-foreground select-none hover:opacity-90 transition-opacity"
          >
            {{ userInitials }}
          </span>
          <span class="hidden lg:flex flex-col items-start leading-none gap-0.5">
            <span class="font-display text-[13px] font-semibold text-foreground">
              {{ auth.user?.name?.split(" ")[0] }}
            </span>
          </span>
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="hidden lg:block w-3.5 h-3.5 text-muted-foreground transition-transform duration-200"
            :class="userMenuOpen ? 'rotate-180' : ''"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            stroke-width="2"
            aria-hidden="true"
          >
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>

        <Transition
          enter-active-class="transition-all duration-150 ease-out"
          enter-from-class="opacity-0 translate-y-1 scale-[0.97]"
          enter-to-class="opacity-100 translate-y-0 scale-100"
          leave-active-class="transition-all duration-100 ease-in"
          leave-from-class="opacity-100"
          leave-to-class="opacity-0 translate-y-1 scale-[0.97]"
        >
          <div
            v-if="userMenuOpen"
            v-click-outside="closeUserMenu"
            role="menu"
            class="absolute right-0 top-[calc(100%+6px)] w-56 bg-card rounded-lg border border-border shadow-modal z-modal"
          >
            <div class="px-4 py-3 border-b border-border">
              <p class="font-display text-sm font-semibold text-foreground truncate">
                {{ auth.user?.name }}
              </p>
              <p class="font-sans text-xs text-muted-foreground truncate mt-0.5">
                {{ auth.user?.email }}
              </p>
            </div>
            <div class="py-1">
              <button
                type="button"
                role="menuitem"
                class="w-full text-left px-4 py-2.5 font-sans text-sm text-foreground hover:bg-secondary transition-colors"
                @click="goToProfile"
              >
                Profile settings
              </button>
              <div class="my-1 h-px bg-border" role="separator" />
              <button
                type="button"
                role="menuitem"
                class="w-full text-left px-4 py-2.5 font-sans text-sm text-destructive hover:bg-accent transition-colors"
                @click="handleLogout"
              >
                Sign out
              </button>
            </div>
          </div>
        </Transition>
      </div>
    </div>
  </header>

  <!-- Spacer so content doesn't hide under fixed header -->
  <div class="h-topbar flex-shrink-0" aria-hidden="true" />
</template>
