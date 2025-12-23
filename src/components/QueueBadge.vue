<script setup>
import { formatQueueNumber } from "../utils/format"

defineProps({
  number: { type: Number, required: true },
  status: { type: String, default: "waiting" },
  size: { type: String, default: "md" }
})

// TODO: 實作狀態樣式
const statusClasses = ""

// TODO: 實作尺寸樣式
const sizeClasses = ""
</script>

<template>
  <span
    class="inline-block font-mono rounded-lg"
    :class="[statusClasses, sizeClasses]"
    data-testid="queue-badge"
  >
    {{ formatQueueNumber(number) }}
  </span>
</template>
