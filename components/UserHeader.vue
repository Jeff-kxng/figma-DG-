<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue";
import {
  BellIcon,
  EnvelopeIcon,
  CalendarIcon,
  UserCircleIcon,
  CurrencyDollarIcon,
  HomeIcon,
  ClipboardDocumentCheckIcon,
  WalletIcon,
  DocumentTextIcon,
  ArrowRightOnRectangleIcon
} from "@heroicons/vue/24/outline";

const props = defineProps<{
  username: string;
  points: number;
  notifications: number;
  messages: number;
  events: number;
  avatar: string;
  level: number;
}>()

const emit = defineEmits(["logout"])

// Dropdown state
const showPointsDropdown = ref(false)
const showAvatarDropdown = ref(false)
const togglePointsDropdown = (event: Event) => {
  event.stopPropagation()
  showPointsDropdown.value = !showPointsDropdown.value
}
const toggleAvatarDropdown = (event: Event) => {
  event.stopPropagation()
  showAvatarDropdown.value = !showAvatarDropdown.value
}

// Click ngoài để hide dropdowns
const handleClickOutside = () => {
  showPointsDropdown.value = false
  showAvatarDropdown.value = false
}
onMounted(() => document.addEventListener("click", handleClickOutside))
onBeforeUnmount(() => document.removeEventListener("click", handleClickOutside))

// Avatar menu items
const avatarMenu = [
  { label: "Trung Tâm Tài Khoản", icon: UserCircleIcon },
  { label: "Trang Cá nhân", icon: HomeIcon },
  { label: "Nhiệm Vụ", icon: ClipboardDocumentCheckIcon },
  { label: "Ví của bạn", icon: WalletIcon },
  { label: "Lịch sử giao dịch", icon: DocumentTextIcon },
  { label: "Thoát tài khoản", icon: ArrowRightOnRectangleIcon, action: () => emit("logout") }
]
</script>

<template>
  <div class="flex flex-col items-center">

    <!-- Greeting -->
    <div class="text-white font-medium text-[11px] mb-1 text-center">
      Xin chào, <span class="font-semibold">{{ username }}</span>
    </div>

    <!-- Container -->
    <div class="flex items-center space-x-2 flex-wrap bg-black/20 px-3 py-2 rounded-full relative">

      <!-- Points -->
      <div class="relative">
        <button
            @click.stop="togglePointsDropdown"
            class="flex items-center bg-white px-3 py-1 rounded-full text-black font-medium text-xs hover:brightness-110 transition"
        >
          <CurrencyDollarIcon class="w-4 h-4 mr-1" />
          <span>{{ points }}</span>
          <span class="ml-2 font-bold text-black text-[12px] bg-yellow-300 rounded-full px-1 py-0.5">+</span>
        </button>

        <div
            v-if="showPointsDropdown"
            class="absolute left-1/2 transform -translate-x-1/2 top-full mt-2 w-36 bg-white/80 backdrop-blur-sm dark:bg-gray-700/80 shadow-xl rounded-lg overflow-hidden z-50 text-sm"
        >
          <div class="px-3 py-2 hover:bg-white/40 dark:hover:bg-gray-600/40 cursor-pointer flex items-center space-x-2">
            <CurrencyDollarIcon class="w-4 h-4" />
            <span>20.000</span>
          </div>
          <div class="px-3 py-2 hover:bg-white/40 dark:hover:bg-gray-600/40 cursor-pointer flex items-center space-x-2">
            <CurrencyDollarIcon class="w-4 h-4" />
            <span>20.000</span>
          </div>
          <div class="px-3 py-2 hover:bg-yellow-100 dark:hover:bg-yellow-500 cursor-pointer flex items-center space-x-2 font-semibold text-yellow-600 dark:text-yellow-300">
            <span>➕</span>
            <span>Nạp tiền</span>
          </div>
        </div>
      </div>

      <!-- Notifications -->
      <div class="relative">
        <button class="flex items-center justify-center w-6 h-6 bg-gray-800 rounded-full hover:bg-gray-700 transition">
          <BellIcon class="w-4 h-4 text-white" />
        </button>
        <span v-if="notifications > 0" class="absolute -top-1 -right-1 bg-red-500 text-white text-[9px] w-3 h-3 rounded-full flex items-center justify-center">
          {{ notifications }}
        </span>
      </div>

      <!-- Messages -->
      <div class="relative">
        <button class="flex items-center justify-center w-6 h-6 bg-gray-800 rounded-full hover:bg-gray-700 transition">
          <EnvelopeIcon class="w-4 h-4 text-white" />
        </button>
        <span v-if="messages > 0" class="absolute -top-1 -right-1 bg-red-500 text-white text-[9px] w-3 h-3 rounded-full flex items-center justify-center">
          {{ messages }}
        </span>
      </div>

      <!-- Events -->
      <div class="relative">
        <button class="flex items-center justify-center w-6 h-6 bg-gray-800 rounded-full hover:bg-gray-700 transition">
          <CalendarIcon class="w-4 h-4 text-white" />
        </button>
        <span v-if="events > 0" class="absolute -top-1 -right-1 bg-red-500 text-white text-[9px] w-3 h-3 rounded-full flex items-center justify-center">
          {{ events }}
        </span>
      </div>

      <!-- Avatar -->
      <div class="relative">
        <img
            :src="avatar"
            alt="avatar"
            @click.stop="toggleAvatarDropdown"
            class="w-7 h-7 rounded-full border-2 border-yellow-400 object-cover cursor-pointer"
        />
        <div class="absolute -bottom-1 -right-1 bg-yellow-500 text-black text-[9px] font-bold px-1 py-0.5 rounded-full">
          {{ level }}
        </div>

        <div
            v-if="showAvatarDropdown"
            class="absolute px-1 py-1 flex flex-col space-y-1 right-0 mt-2 w-48 bg-white/30 backdrop-blur-sm dark:bg-gray-700/30 shadow-xl rounded-lg overflow-hidden z-50 text-sm"
        >
          <div
              v-for="item in avatarMenu"
              :key="item.label"
              @click="item.action ? item.action() : null"
              class="px-3 py-2 rounded-full bg-white/70 backdrop-blur-sm hover:bg-gradient-to-b from-gray-500 to-black dark:hover:bg-white/70 hover:text-yellow-500 hover:font-semibold cursor-pointer flex items-center space-x-2"
          >
            <component :is="item.icon" class="w-4 h-4" />
            <span>{{ item.label }}</span>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
@media (max-width: 640px) {
  .flex.items-center.space-x-2 {
    flex-wrap: wrap;
    gap: 0.25rem;
  }
}
</style>
