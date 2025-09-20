<script setup lang="ts">
import { ref } from 'vue'
import { EyeIcon, EyeSlashIcon } from '@heroicons/vue/24/outline'

const emit = defineEmits(['close','register-success'])

// Form data
const name = ref('')
const email = ref('')
const password = ref('')
const confirmPassword = ref('')
const errors = ref<{ [key: string]: string }>({})

// Show/Hide password
const showPassword = ref(false)
const showConfirm = ref(false)
const togglePassword = () => showPassword.value = !showPassword.value
const toggleConfirm = () => showConfirm.value = !showConfirm.value

const validate = () => {
  errors.value = {}
  if (!name.value) errors.value.name = 'Vui lòng nhập tên'
  if (!email.value) errors.value.email = 'Vui lòng nhập email'
  else if (!/^\S+@\S+\.\S+$/.test(email.value)) errors.value.email = 'Email không hợp lệ'
  if (!password.value) errors.value.password = 'Vui lòng nhập mật khẩu'
  if (password.value !== confirmPassword.value) errors.value.confirmPassword = 'Mật khẩu không khớp'
  return Object.keys(errors.value).length === 0
}

const handleRegister = () => {
  if (!validate()) return

  const userData = {
    username: name.value,
    points: 0,
    notifications: 0,
    messages: 0,
    avatar: 'https://i.pravatar.cc/150?u=' + email.value,
    level: 1
  }

  console.log('Form data:', userData)
  emit('register-success', userData)
  emit('close')
}
</script>

<template>
  <div class="fixed inset-0 bg-black/50 flex items-center justify-center z-50 px-4 sm:px-6">
    <!-- Modal Container with Glass Effect -->
    <div class="backdrop-blur-md bg-white/30 dark:bg-gray-900/30 w-full max-w-md sm:max-w-lg md:max-w-xl p-6 sm:p-8 rounded-2xl shadow-2xl relative">

      <!-- Close Button -->
      <button
          @click="emit('close')"
          class="absolute top-4 right-4 text-gray-500 hover:text-gray-800 dark:hover:text-white transition text-xl"
      >
        ✖
      </button>

      <!-- Title -->
      <h2 class="text-2xl sm:text-3xl font-extrabold mb-6 text-center text-gray-900 dark:text-white">
        Đăng Ký
      </h2>

      <!-- Form -->
      <form @submit.prevent="handleRegister" class="space-y-5 sm:space-y-6">

        <!-- Name -->
        <div>
          <input v-model="name" type="text" placeholder="Họ và tên" class="input"/>
          <p v-if="errors.name" class="text-red-500 text-sm mt-1">{{ errors.name }}</p>
        </div>

        <!-- Email -->
        <div>
          <input v-model="email" type="email" placeholder="Email" class="input"/>
          <p v-if="errors.email" class="text-red-500 text-sm mt-1">{{ errors.email }}</p>
        </div>

        <!-- Password -->
        <div class="relative w-full">
          <div class="flex items-center border rounded-xl overflow-hidden focus-within:ring-2 focus-within:ring-yellow-400 focus-within:border-yellow-400 bg-white/80 dark:bg-gray-800/80">
            <input
                :type="showPassword ? 'text' : 'password'"
                v-model="password"
                placeholder="Mật khẩu"
                class="flex-1 px-4 py-3 text-gray-900 dark:text-white bg-transparent outline-none text-sm sm:text-base"
            />
            <button
                type="button"
                @click="togglePassword"
                class="px-3 sm:px-4 py-3 flex items-center justify-center text-gray-500 hover:text-gray-800 dark:hover:text-white transition"
            >
              <component :is="showPassword ? EyeIcon : EyeSlashIcon" class="w-5 h-5 sm:w-6 sm:h-6" />
            </button>
          </div>
          <p v-if="errors.password" class="text-red-500 text-sm mt-1">{{ errors.password }}</p>
        </div>

        <!-- Confirm Password -->
        <div class="relative w-full">
          <div class="flex items-center border rounded-xl overflow-hidden focus-within:ring-2 focus-within:ring-yellow-400 focus-within:border-yellow-400 bg-white/80 dark:bg-gray-800/80">
            <input
                :type="showConfirm ? 'text' : 'password'"
                v-model="confirmPassword"
                placeholder="Xác nhận mật khẩu"
                class="flex-1 px-4 py-3 text-gray-900 dark:text-white bg-transparent outline-none text-sm sm:text-base"
            />
            <button
                type="button"
                @click="toggleConfirm"
                class="px-3 sm:px-4 py-3 flex items-center justify-center text-gray-500 hover:text-gray-800 dark:hover:text-white transition"
            >
              <component :is="showConfirm ? EyeIcon : EyeSlashIcon" class="w-5 h-5 sm:w-6 sm:h-6" />
            </button>
          </div>
          <p v-if="errors.confirmPassword" class="text-red-500 text-sm mt-1">{{ errors.confirmPassword }}</p>
        </div>

        <!-- Register Button -->
        <button type="submit" class="w-full bg-yellow-500 hover:bg-yellow-600 text-white py-3 sm:py-4 rounded-xl font-semibold shadow-md hover:shadow-lg transition text-sm sm:text-base">
          Đăng Ký
        </button>
      </form>
    </div>
  </div>
</template>

<style scoped>
.input {
  width: 100%;
  padding: 0.55rem 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 0.75rem;
  background-color: #ffffffaa; /* Semi-transparent for glass effect */
  color: #111827;
  font-size: 0.95rem;
  font-weight: 500;
  transition: all 0.3s;
}
.input:focus {
  outline: none;
  border-color: #facc15;
  box-shadow: 0 4px 12px rgba(250, 204, 21, 0.25);
  background-color: #fefce8;
}
@media (min-width: 640px) {
  .input {
    font-size: 1rem;
    padding: 0.625rem 0.75rem;
  }
}
</style>
