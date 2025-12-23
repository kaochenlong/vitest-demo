<script setup>
defineProps({
  loading: { type: Boolean, default: false },
  disabled: { type: Boolean, default: false }
})

defineEmits(["call"])

// TODO: 實作點擊處理
function handleClick() {
}
</script>

<template>
  <button
    type="button"
    class="px-6 py-3 font-semibold text-white bg-blue-600 rounded-lg"
    data-testid="call-button"
    @click="handleClick"
  >
    <!-- TODO: 實作 loading 和預設文字 -->
    <slot></slot>
  </button>
</template>
