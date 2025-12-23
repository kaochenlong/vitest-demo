<script setup>
import { getStatusLabel } from "../utils/format"
import QueueBadge from "./QueueBadge.vue"

defineProps({
  patient: { type: Object, required: true }
})

defineEmits(["select"])

// TODO: 實作狀態樣式
const statusClasses = ""

// TODO: 實作點擊處理
function handleClick() {
}
</script>

<template>
  <div
    class="flex items-center gap-4 p-4 border-2 rounded-lg cursor-pointer"
    :class="statusClasses"
    data-testid="patient-card"
    @click="handleClick"
  >
    <QueueBadge :number="patient.number" :status="patient.status" />
    <div class="flex-1">
      <p class="font-medium text-gray-800" data-testid="patient-name">
        {{ patient.name }}
      </p>
      <p class="text-sm text-gray-500" data-testid="patient-status">
        {{ getStatusLabel(patient.status) }}
      </p>
    </div>
  </div>
</template>
