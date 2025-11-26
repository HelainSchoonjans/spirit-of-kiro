<script setup lang="ts">
interface Props {
  show: boolean;
  tileSize: number;
  offsetTop?: string;
  key?: string;
}

withDefaults(defineProps<Props>(), {
  offsetTop: 'calc(-1.1 * v-bind(tileSize) * 1px)'
});
</script>

<template>
  <div v-if="show" class="interact-prompt" :style="{ top: offsetTop }">
    E
  </div>
</template>

<style scoped>
.interact-prompt {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  font-size: calc(0.5 * v-bind(tileSize) * 1px);
  font-weight: bold;
  color: white;
  text-shadow: 0 0 5px white;
  animation: pulse 1s infinite;
  background-color: black;
  padding: calc(0.1 * v-bind(tileSize) * 1px) calc(0.1 * v-bind(tileSize) * 1px);
  border-radius: calc(0.08 * v-bind(tileSize) * 1px);
  z-index: 1;
  line-height: 1;
}

@keyframes pulse {
  0% { opacity: 0.5; }
  50% { opacity: 1; }
  100% { opacity: 0.5; }
}
</style>
