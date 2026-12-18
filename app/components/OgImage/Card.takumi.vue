<script setup lang="ts">
defineProps<{ title: string }>()
</script>

<template>
  <div style="display: flex; width: 100%; height: 100%; align-items: center; justify-content: center; background: #172554; color: white; font-size: 96px">
    {{ title }}
  </div>
</template>
