<script setup lang="ts">
import Header from "~~/components/Header.vue";
import RegisterModal from "~~/components/RegisterModal.vue";
import LoginModal from "~~/components/LoginModal.vue";
import { ref } from "vue";

const showRegisterModal = ref(false);
const showLoginModal = ref(false);
const user = ref<any>(null);

const openRegisterModal = () => (showRegisterModal.value = true);
const closeRegisterModal = () => (showRegisterModal.value = false);

const openLoginModal = () => (showLoginModal.value = true);
const closeLoginModal = () => (showLoginModal.value = false);

const switchToRegister = () => {
  closeLoginModal();
  openRegisterModal();
};

const handleLoginSuccess = (userData: any) => {
  user.value = userData;
  closeLoginModal();
};

const handleRegisterSuccess = (userData: any) => {
  user.value = userData;
  closeRegisterModal();
};

const handleLogout = () => {
  user.value = null;
};
</script>

<template>
  <div class="min-h-screen bg-gray-100 dark:bg-gray-900">
    <!-- Header -->
    <Header
        :showUserStats="true"
        :user="user"
        @open-register="openRegisterModal"
        @open-login="openLoginModal"
        @logout="handleLogout"
    />

    <!-- Page Content -->
    <main class="p-6">
      <slot />
    </main>

    <!-- Modals -->
    <RegisterModal
        v-if="showRegisterModal"
        @close="closeRegisterModal"
        @register-success="handleRegisterSuccess"
    />
    <LoginModal
        v-if="showLoginModal"
        @close="closeLoginModal"
        @switch-register="switchToRegister"
        @login-success="handleLoginSuccess"
    />
  </div>
</template>
