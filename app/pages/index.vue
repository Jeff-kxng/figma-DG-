<script setup lang="ts">
import { ref, computed } from 'vue';
import { BellIcon, BellSlashIcon } from '@heroicons/vue/24/outline';

interface GameCard {
  id: number;
  title: string;
  broadcaster: string;
  isLive: boolean;
  isHot: boolean;
  backgroundImage: string;
  hasSchedule: boolean;
  emoji?: string;
}

const props = defineProps<{ games?: GameCard[] }>();

const emojis = ["⚽", "🏀", "🎮"];

const defaultGames: GameCard[] = [
  { id: 1, title: "Team A vs Team B", broadcaster: "BLV NONAME", isLive: true, isHot: true, backgroundImage: "https://tse3.mm.bing.net/th/id/OIP.uPAwU0GEdLFXGZUrwxJcNAHaEK?r=0&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false },
  { id: 2, title: "Team C vs Team D", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://tse1.mm.bing.net/th/id/OIP.W5bVZa5VmLcRXF3-J-BDvgHaEJ?r=0&w=1000&h=560&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: true },
  { id: 3, title: "Team E vs Team F", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://tse4.mm.bing.net/th/id/OIP.K-O-aRwJbbldcm5-wlKnhgHaEJ?r=0&w=1456&h=816&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false },
  { id: 4, title: "Team G vs Team H", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://tse1.mm.bing.net/th/id/OIP.W5bVZa5VmLcRXF3-J-BDvgHaEJ?r=0&w=1000&h=560&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false },
  { id: 5, title: "Team I vs Team J", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://png.pngtree.com/background/20231030/original/pngtree-intense-football-game-at-the-stadium-3d-rendering-of-competing-players-picture-image_5801037.jpg", hasSchedule: true },
  { id: 6, title: "Team K vs Team L", broadcaster: "BLV NONAME", isLive: true, isHot: true, backgroundImage: "https://tse3.mm.bing.net/th/id/OIP.uPAwU0GEdLFXGZUrwxJcNAHaEK?r=0&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: true },
  { id: 7, title: "Team M vs Team N", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://tse4.mm.bing.net/th/id/OIP.K-O-aRwJbbldcm5-wlKnhgHaEJ?r=0&w=1456&h=816&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false },
  { id: 8, title: "Team O vs Team P", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://img.freepik.com/premium-photo/football-action-scene-with-competing-soccer-players-stadium-close-up_257123-19557.jpg", hasSchedule: false },
  { id: 9, title: "Team Q vs Team R", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://img.freepik.com/premium-photo/football-action-scene-with-competing-soccer-players-stadium-close-up_257123-19557.jpg", hasSchedule: false },
  { id: 10, title: "Team S vs Team T", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://img.freepik.com/premium-photo/football-action-scene-with-competing-soccer-players-stadium-close-up_257123-20962.jpg?w=2000", hasSchedule: false },
  { id: 11, title: "Team U vs Team V", broadcaster: "BLV NONAME", isLive: true, isHot: true, backgroundImage: "https://tse4.mm.bing.net/th/id/OIP.K-O-aRwJbbldcm5-wlKnhgHaEJ?r=0&w=1456&h=816&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false },
  { id: 12, title: "Team W vs Team X", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://tse3.mm.bing.net/th/id/OIP.uPAwU0GEdLFXGZUrwxJcNAHaEK?r=0&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false },
  { id: 13, title: "Team Y vs Team Z", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://tse1.mm.bing.net/th/id/OIP.W5bVZa5VmLcRXF3-J-BDvgHaEJ?r=0&w=1000&h=560&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false },
  { id: 14, title: "Team AA vs Team BB", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://img.freepik.com/premium-photo/football-action-scene-with-competing-soccer-players-stadium-close-up_257123-20962.jpg?w=2000", hasSchedule: false },
  { id: 15, title: "Team CC vs Team DD", broadcaster: "BLV NONAME", isLive: false, isHot: true, backgroundImage: "https://tse1.mm.bing.net/th/id/OIP.W5bVZa5VmLcRXF3-J-BDvgHaEJ?r=0&w=1000&h=560&rs=1&pid=ImgDetMain&o=7&rm=3", hasSchedule: false }
];

const gameList = ref(
    (props.games || defaultGames).map((game, index) => ({
      ...game,
      emoji: emojis[index % emojis.length]
    }))
);

const currentIndex = ref(0);
const visibleCards = 4;
const maxIndex = computed(() => Math.max(1, gameList.value.length - visibleCards));

const nextSlide = () => { currentIndex.value = (currentIndex.value + 1) % maxIndex.value; };
const prevSlide = () => { currentIndex.value = (currentIndex.value - 1 + maxIndex.value) % maxIndex.value; };

const toggleSchedule = (gameId: number) => {
  const game = gameList.value.find(g => g.id === gameId);
  if (game) game.hasSchedule = !game.hasSchedule;
};

const showAll = ref(false);
const toggleShowAll = () => { showAll.value = !showAll.value; };
</script>

<template>
  <div class="w-full bg-gray-100 p-4">

    <!-- ================= Mobile Version ================= -->
    <div class="block sm:hidden">

      <!-- 🔴 LIVE Animation Banner trên đầu (tùy chọn, global) -->
      <div class="w-full flex justify-center mb-3">
        <div class="bg-red-600 text-white text-xs font-bold px-3 py-1 rounded-full animate-pulse shadow-md">
          🔴 LIVE
        </div>
      </div>

      <!-- Grid games -->
      <div class="grid grid-cols-2 gap-4">
        <div
            v-for="game in gameList"
            :key="game.id"
            class="relative bg-yellow-500 rounded-lg overflow-hidden shadow-lg"
        >
          <div
              class="h-32 bg-cover bg-center relative"
              :style="{ backgroundImage: `url(${game.backgroundImage})` }"
          >
            <!-- Badge LIVE nhỏ trên ảnh: hiển thị cho tất cả game -->
            <div
                class="absolute top-2 right-2 bg-red-500 text-white text-[10px] font-bold px-2 py-0.5 rounded animate-pulse"
            >
              🔴 LIVE
            </div>
          </div>
          <div class="p-2 text-center flex flex-col justify-center">
            <div class="text-black text-xs font-semibold mb-1 truncate">{{ game.title }}</div>
            <div class="text-gray-600 text-[10px] truncate">{{ game.broadcaster }}</div>
          </div>
        </div>
      </div>
    </div>

    <!-- ================= Desktop Version ================= -->
    <div class="relative hidden sm:block">
      <div class="flex justify-end mb-4">
        <a href="#"
           @click.prevent="toggleShowAll"
           class="text-gray-700 text-sm hover:text-gray-900 flex items-center">
          {{ showAll ? 'Thu gọn' : 'Xem tất cả' }}
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-1" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
          </svg>
        </a>
      </div>

      <!-- Arrows -->
      <button v-if="!showAll" @click="prevSlide"
              class="absolute left-0 top-1/2 transform -translate-y-1/2 z-10 bg-white bg-opacity-80 hover:bg-opacity-100 rounded-full p-2 shadow-lg">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-gray-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
        </svg>
      </button>
      <button v-if="!showAll" @click="nextSlide"
              class="absolute right-0 top-1/2 transform -translate-y-1/2 z-10 bg-white bg-opacity-80 hover:bg-opacity-100 rounded-full p-2 shadow-lg">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-gray-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
        </svg>
      </button>

      <!-- Cards -->
      <div class="overflow-hidden">
        <div
            class="flex transition-transform duration-300 ease-in-out"
            :class="showAll ? 'flex-wrap' : ''"
            :style="showAll ? {} : { transform: `translateX(-${currentIndex * (100 / visibleCards)}%)` }"
        >
          <div
              v-for="game in gameList"
              :key="game.id"
              :class="showAll ? 'w-1/2 sm:w-1/3 md:w-1/4 lg:w-1/5 p-2' : 'w-1/2 sm:w-1/3 md:w-1/4 flex-shrink-0 px-2'"
          >
            <div class="relative bg-black rounded-3xl overflow-hidden shadow-lg">
              <div
                  class="h-32 md:h-36 bg-cover bg-center relative flex items-end justify-start p-2"
                  :style="{ backgroundImage: `url(${game.backgroundImage})` }"
              >
                <div v-if="game.isHot"
                     class="hidden md:flex absolute top-2 right-2 z-20 bg-orange-500 text-white text-xs font-bold px-2 py-1 rounded animate-pulse">
                  🔥 HOT
                </div>
                <span class="text-2xl animate-bounce drop-shadow-md">{{ game.emoji }}</span>
              </div>
              <div class="bg-gradient-to-r from-yellow-500 to-yellow-500 p-3 text-center rounded-3xl flex flex-col justify-center h-full relative">
                <div v-if="game.isLive" class="absolute top-2 right-2 z-10 bg-red-500 text-white text-xs font-bold px-2 py-1 rounded">
                  LIVE
                </div>

                <!-- ===== Notification Button (Icon on top of text) ===== -->
                <button v-if="!game.isLive"
                        @click="toggleSchedule(game.id)"
                        class="hidden md:flex absolute top-2 right-2 z-10 flex-col items-center gap-0.5 text-[10px] px-1.5 py-0.5 rounded"
                        :class="game.hasSchedule ? 'bg-red-600 text-white' : 'bg-gray-800 text-white'">
                  <component :is="game.hasSchedule ? BellSlashIcon : BellIcon" class="h-3 w-3" />
                  <span class="text-[10px]">{{ game.hasSchedule ? 'Hủy lịch' : 'Đặt lịch' }}</span>
                </button>

                <div class="text-black text-sm font-semibold mb-1 truncate">{{ game.title }}</div>
                <div class="text-black text-xs truncate">{{ game.broadcaster }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>