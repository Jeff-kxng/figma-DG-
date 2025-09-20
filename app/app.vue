<template>
  <div class="font-Montserrat">
    <!-- Layout wrapper -->
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>

    <!-- Global notifications -->
    <UNotifications
        :ui="{
        wrapper: 'font-Montserrat',
      }"
    />
  </div>
</template>
