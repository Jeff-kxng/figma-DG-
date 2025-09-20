<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue";
import { NuxtLink } from "#components";
import { navigateTo } from "#app";
import UserHeader from "./UserHeader.vue";

// Heroicons
import {
  SunIcon,
  MoonIcon,
  PlayIcon,
  StarIcon,
  LightBulbIcon,
  FilmIcon,
  BookOpenIcon,
  ChatBubbleLeftEllipsisIcon,
} from "@heroicons/vue/24/outline";

// Interfaces
interface User {
  username: string;
  points: number;
  notifications: number;
  messages: number;
  events: number;
  avatar: string;
  level: number;
}

interface Props {
  showUserStats?: boolean;
  user?: User | null;
}

const props = defineProps<Props>();
const emit = defineEmits([
  "open-register",
  "open-login",
  "logout",
  "login-success",
]);

const showUserStats = props.showUserStats ?? false;

// Authentication state
const isAuthenticated = ref(false);

// Dark mode
const darkMode = ref(false);
const toggleDark = () => {
  darkMode.value = !darkMode.value;
  if (darkMode.value) {
    document.documentElement.classList.add("dark");
  } else {
    document.documentElement.classList.remove("dark");
  }
};

// Language state
const currentLang = ref("VN");
const toggleLang = () => {
  currentLang.value = currentLang.value === "VN" ? "EN" : "VN";
};

// Main navigation
const mainNavItems = ref([
  {
    label: "LỊCH TRỰC TIẾP",
    to: "/",
    dropdown: [
      { text: "Bóng Đá", icon: "⚽" },
      { text: "Đua Bị", icon: "🏇" },
      { text: "Bóng Rổ", icon: "🏀" },
      { text: "E-sports", icon: "🎮" },
      { text: "Casino", icon: "🎰" },
    ],
  },
  {
    label: "LỊCH THI ĐẤU",
    dropdown: [
      { text: "Bóng Đá", icon: "⚽" },
      { text: "Đua Bị", icon: "🏇" },
      { text: "Bóng Rổ", icon: "🏀" },
      { text: "E-sports", icon: "🎮" },
      { text: "Casino", icon: "🎰" },
    ],
  },
  { label: "TỶ LỆ KÈO" },
  {
    label: "KẾT QUẢ",
    dropdown: [
      { text: "Bóng Đá", icon: "⚽" },
      { text: "Đua Bị", icon: "🏇" },
      { text: "Bóng Rổ", icon: "🏀" },
      { text: "E-sports", icon: "🎮" },
      { text: "Casino", icon: "🎰" },
    ],
  },
  { label: "PHÒNG CHAT" },
  { label: "TIN TỨC" },
]);

// Secondary navigation
const secondaryNavItems = [
  { icon: ChatBubbleLeftEllipsisIcon, text: "Bảng Tin" },
  { icon: PlayIcon, text: "Reels" },
  { icon: StarIcon, text: "Highlight" },
  { icon: LightBulbIcon, text: "Tip Kèo" },
  { icon: FilmIcon, text: "Phim Ảnh" },
  { icon: BookOpenIcon, text: "Truyện Tranh" },
];

// Dropdown state
const activeNav = ref<string | null>(null);

// Toggle nav dropdown
const toggleNav = (item: typeof mainNavItems.value[0], event?: Event) => {
  if (event) event.stopPropagation();

  if (item.dropdown) {
    if (!isAuthenticated.value) {
      alert("Vui lòng đăng nhập để xem chi tiết!");
      return;
    }

    // If KẾT QUẢ is clicked, rename to KQBD
    if (item.label === "KẾT QUẢ") {
      item.label = "KQBD";
    }

    activeNav.value = activeNav.value === item.label ? null : item.label;
  } else if (item.to) {
    navigateTo(item.to);
  }
};

// Click outside to hide dropdown
const handleClickOutside = () => {
  activeNav.value = null;
};

onMounted(() => document.addEventListener("click", handleClickOutside));
onBeforeUnmount(() =>
    document.removeEventListener("click", handleClickOutside)
);

// Handlers for login/register success
const handleLoginSuccess = () => {
  isAuthenticated.value = true;
  emit("login-success");
};

const handleLogout = () => {
  isAuthenticated.value = false;
  activeNav.value = null;
  emit("logout");
};
</script>

<template>
  <div class="w-full">
    <!-- ================= Desktop ================= -->
    <div class="hidden lg:flex w-full bg-gradient-to-r from-yellow-400 to-yellow-500 dark:from-gray-800 dark:to-gray-900">
      <!-- Logo Column -->
      <div
          class="bg-black flex items-center justify-end pr-1"
          style="min-width: 300px; border-top-right-radius: 3.8rem"
      >
        <NuxtLink to="/" class="text-white text-7xl font-medium">LOGO</NuxtLink>
      </div>

      <!-- Nav Column -->
      <div class="flex flex-col overflow-visible w-full">
        <!-- Main Nav -->
        <div class="flex py-1 px-2 bg-gradient-to-r from-yellow-400 to-yellow-500 dark:from-gray-800 dark:to-gray-900">
          <nav class="flex space-x-3 relative min-w-[48rem]">
            <div
                v-for="(item, index) in mainNavItems"
                :key="index"
                class="h-12 w-full justify-center text-sm flex items-center relative"
            >
              <NuxtLink
                  :to="item.to"
                  @click.stop.prevent="toggleNav(item, $event)"
                  class="mx-1 font-medium transition-colors rounded h-12 flex items-center justify-center
                text-black dark:text-white hover:text-yellow-500 dark:hover:text-yellow-500 z-50 relative"
                  :class="{
                  'text-yellow-500 w-full font-semibold bg-gradient-to-b from-gray-500 to-black rounded-full':
                    activeNav === item.label,
                  'text-black dark:text-white': activeNav !== item.label,
                }"
              >
                {{ item.label }}
              </NuxtLink>

              <!-- Dropdown -->
              <div
                  v-if="item.dropdown && activeNav === item.label"
                  @click.stop
                  class="absolute flex flex-col space-y-1 z-10 px-1 pb-1 pt-14 bg-white/20 backdrop-blur-sm -top-3 left-0 mt-2 min-w-[120px]  dark:bg-gray-700/80 shadow-xl rounded-3xl overflow-hidden"
              >
                <div
                    v-for="(drop, idx) in item.dropdown"
                    :key="idx"
                    class="px-1 py-2 rounded-full bg-white/30 backdrop-blur-md border border-white/10 hover:bg-gradient-to-b from-gray-500 to-black dark:hover:bg-white/70 hover:font-semibold space-x-2 flex items-center hover:bg-yellow-100 dark:hover:bg-yellow-600 cursor-pointer transition-colors"
                >
                  <span class="text-lg">{{ drop.icon }}</span>
                  <span
                      class="text-sm font-medium text-gray-800 dark:text-white hover:text-yellow-500"
                  >{{ drop.text }}</span>
                </div>
              </div>
            </div>
          </nav>

          <!-- User/Auth -->
          <div class="flex space-x-2 items-center">
            <UserHeader
                v-if="showUserStats && props.user && isAuthenticated"
                :username="props.user.username"
                :points="props.user.points"
                :notifications="props.user.notifications"
                :messages="props.user.messages"
                :events="props.user.events"
                :avatar="props.user.avatar"
                :level="props.user.level"
                @logout="handleLogout"
            />
            <template v-else>
              <button
                  @click="emit('open-register'); handleLoginSuccess()"
                  class="bg-white text-black px-6 py-2 rounded-full shadow font-medium hover:bg-gray-100 dark:hover:bg-gray-600 transition"
              >
                ĐĂNG KÝ
              </button>
              <button
                  @click="emit('open-login'); handleLoginSuccess()"
                  class="bg-gradient-to-b from-gray-500 to-black text-yellow-500 px-6 py-2 rounded-full font-medium shadow hover:opacity-90 transition"
              >
                ĐĂNG NHẬP
              </button>
            </template>
          </div>
        </div>

        <!-- Secondary Nav -->
        <div class="flex items-center space-x-2 px-6 py-2 bg-black dark:bg-gray-800">
          <div class="flex items-center space-x-12">
            <NuxtLink
                v-for="(item, index) in secondaryNavItems"
                :key="index"
                :to="item.to || '/'"
                class="flex items-center space-x-2 text-yellow-400 hover:text-yellow-300 transition-colors"
            >
              <component :is="item.icon" class="w-5 h-5" />
              <span class="text-sm font-medium">{{ item.text }}</span>
            </NuxtLink>
          </div>

          <!-- Right controls -->
          <div class="flex items-center space-x-24">
            <!-- Language -->
            <div class="flex items-center bg-white dark:bg-gray-700 border rounded-full px-2 py-1 shadow cursor-pointer hover:brightness-110 transition">
              <div class="relative w-5 h-5 rounded-full bg-red-600 flex items-center justify-center">
                <div class="absolute w-2.5 h-2.5 bg-yellow-400"
                     style="clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%)"></div>
              </div>
              <span class="text-black dark:text-white text-sm font-medium ml-2">TIẾNG VIỆT</span>
            </div>

            <!-- Dark Mode Switch -->
            <button
                @click="toggleDark"
                class="flex items-center justify-between w-16 h-8 px-1 rounded-full bg-gray-300 dark:bg-gray-600 transition"
            >
              <div
                  :class="[
                  'w-6 h-6 bg-white rounded-full shadow transform transition',
                  darkMode ? 'translate-x-8' : 'translate-x-0',
                ]"
              >
                <component
                    :is="darkMode ? MoonIcon : SunIcon"
                    class="w-4 h-4 m-1 text-yellow-500"
                />
              </div>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- ================= Tablet ================= -->
    <div
        class="hidden md:flex lg:hidden w-full bg-gradient-to-r from-yellow-400 to-yellow-500 dark:from-gray-800 dark:to-gray-900"
    >
      <!-- Logo -->
      <div
          class="bg-black flex items-center justify-center px-4"
          style="min-width: 200px; border-top-right-radius: 2.5rem"
      >
        <NuxtLink to="/" class="text-white text-3xl font-semibold">LOGO</NuxtLink>
      </div>

      <!-- Nav + Controls -->
      <div class="flex flex-col flex-1">
        <!-- Main Nav -->
        <div class="flex items-center justify-between px-2 py-1">
          <nav class="flex space-x-2 overflow-x-auto scrollbar-hide">
            <div
                v-for="(item, index) in mainNavItems"
                :key="index"
                class="relative"
            >
              <button
                  @click.stop.prevent="toggleNav(item, $event)"
                  class="px-2 py-1 rounded-full text-xs font-medium transition
              text-black dark:text-white hover:bg-black/20 dark:hover:bg-white/20"
                  :class="activeNav === item.label ? 'bg-black text-yellow-400' : ''"
              >
                {{ item.label }}
              </button>

              <!-- Dropdown -->
              <div
                  v-if="item.dropdown && activeNav === item.label"
                  @click.stop
                  class="absolute top-full mt-1 left-0 bg-white dark:bg-gray-800 shadow rounded-lg w-36 p-1 z-20"
              >
                <div
                    v-for="(drop, idx) in item.dropdown"
                    :key="idx"
                    class="flex items-center space-x-1 px-2 py-1 rounded-md hover:bg-yellow-100 dark:hover:bg-yellow-600 cursor-pointer text-xs"
                >
                  <span>{{ drop.icon }}</span>
                  <span class="truncate">{{ drop.text }}</span>
                </div>
              </div>
            </div>
          </nav>

          <!-- Auth buttons / UserHeader -->
          <div class="flex space-x-2 ml-2">
            <button
                v-if="!isAuthenticated"
                @click="emit('open-register'); handleLoginSuccess()"
                class="bg-white text-black px-2 py-1 rounded-full text-xs font-medium transition hover:bg-gray-100 dark:hover:bg-gray-600"
            >
              ĐK
            </button>
            <button
                v-if="!isAuthenticated"
                @click="emit('open-login'); handleLoginSuccess()"
                class="bg-black text-yellow-400 px-2 py-1 rounded-full text-xs font-medium transition hover:opacity-90"
            >
              ĐN
            </button>
            <UserHeader
                v-else
                :username="props.user?.username || ''"
                :points="props.user?.points || 0"
                :notifications="props.user?.notifications || 0"
                :messages="props.user?.messages || 0"
                :events="props.user?.events || 0"
                :avatar="props.user?.avatar || ''"
                :level="props.user?.level || 1"
                size="sm"
                @logout="handleLogout"
            />
          </div>
        </div>

        <!-- Secondary + Dark Mode -->
        <div class="flex items-center justify-between bg-black dark:bg-gray-900 px-2 py-1">
          <div class="flex space-x-2 overflow-x-auto scrollbar-hide">
            <NuxtLink
                v-for="(item, index) in secondaryNavItems"
                :key="index"
                :to="item.to || '/'"
                class="flex items-center space-x-1 text-yellow-400 text-xs"
            >
              <component :is="item.icon" class="w-4 h-4" />
              <span>{{ item.text }}</span>
            </NuxtLink>
          </div>

          <div class="flex items-center space-x-2">
            <!-- Lang -->
            <button
                @click="toggleLang"
                class="w-7 h-7 rounded-full bg-yellow-500 flex items-center justify-center text-[10px] font-bold text-black"
            >
              {{ currentLang }}
            </button>

            <!-- Dark -->
            <button
                @click="toggleDark"
                class="flex items-center justify-between w-12 h-6 px-1 rounded-full bg-gray-300 dark:bg-gray-600 transition"
            >
              <div
                  :class="[
              'w-5 h-5 bg-white rounded-full shadow transform transition',
              darkMode ? 'translate-x-6' : 'translate-x-0',
            ]"
              >
                <component
                    :is="darkMode ? MoonIcon : SunIcon"
                    class="w-3 h-3 m-1 text-yellow-500"
                />
              </div>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- ================= Mobile ================= -->
    <div class="md:hidden bg-yellow-400 w-full flex">
      <!-- Logo với viền vàng góc top-right -->
      <div
          class="bg-black flex items-center justify-center pr-1 relative"
          style="min-width: 120px; border-top-right-radius: 2.5rem ;"
      >
        <NuxtLink to="/" class="text-white text-3xl font-medium z-10">LOGO</NuxtLink>
      </div>

      <!-- Phần bên phải -->
      <div class="flex flex-col flex-1">
        <!-- Row 1: Language + Hamburger -->
        <div
            class="flex items-center justify-end bg-gradient-to-r from-yellow-400 to-yellow-500 dark:from-gray-800 dark:to-gray-900 px-3 py-2 space-x-3"
        >
          <button
              @click="toggleLang"
              class="w-8 h-8 flex items-center justify-center rounded-full bg-black z-10"
          >
            <span class="text-yellow-400 font-bold text-sm">{{ currentLang }}</span>
          </button>

          <button
              class="w-9 h-9 flex items-center justify-center rounded-full bg-gradient-to-b from-yellow-400 to-black text-white z-10"
          >
            <svg xmlns="http://www.w3.org/2000/svg" fill="none"
                 viewBox="0 0 24 24" stroke="currentColor"
                 class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                    d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
          </button>
        </div>

        <!-- Row 2: Secondary + Dark Mode -->
        <div class="flex items-center justify-end bg-black dark:bg-gray-900 px-3 py-2 space-x-6">
          <div class="flex items-center space-x-4 text-yellow-400">
            <span class="text-2xl animate-bounce">⚽</span>
            <span class="text-2xl animate-bounce">🏀</span>
            <span class="text-2xl animate-bounce">🎮</span>
          </div>

          <button
              @click="toggleDark"
              class="flex items-center justify-between w-14 h-7 px-1 rounded-full bg-gray-300 dark:bg-gray-600 transition"
          >
            <div
                :class="[
            'w-6 h-6 bg-white rounded-full shadow transform transition',
            darkMode ? 'translate-x-7' : 'translate-x-0',
          ]"
            >
              <component
                  :is="darkMode ? MoonIcon : SunIcon"
                  class="w-4 h-4 m-1 text-yellow-500"
              />
            </div>
          </button>
        </div>
      </div>
    </div>

  </div>
</template>

<style scoped>
@media (max-width: 768px) {
  nav {
    flex-wrap: wrap;
  }
  nav > div {
    margin-bottom: 0.25rem;
  }
}

/* Custom slow spin */
@keyframes spin-slow {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
.animate-spin-slow {
  animation: spin-slow 6s linear infinite;
}
</style>