<script setup lang="ts">
defineProps<{
    checked: boolean
    activeText: string
    inactiveText: string
    activeAriaLabel: string
    inactiveAriaLabel: string
    disabled?: boolean
}>()

defineEmits<{
    click: []
}>()
</script>

<template>
    <button
        type="button"
        role="switch"
        :aria-checked="checked"
        :aria-label="checked ? activeAriaLabel : inactiveAriaLabel"
        :disabled="disabled"
        :class="[
            'inline-flex items-center gap-2 rounded-full border px-2.5 py-1.5 text-sm transition-colors duration-200',
            'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-sky-500 focus-visible:ring-offset-2 dark:focus-visible:ring-offset-gray-900',
            checked
                ? 'border-sky-500 bg-sky-500 text-white hover:bg-sky-600 dark:border-sky-600 dark:bg-sky-600 dark:text-gray-100 dark:hover:bg-sky-500'
                : 'border-gray-300 bg-gray-100 text-gray-600 hover:border-gray-400 hover:bg-gray-200 dark:border-gray-600 dark:bg-gray-800 dark:text-gray-300 dark:hover:border-gray-500',
            disabled ? 'cursor-wait opacity-70' : 'cursor-pointer'
        ]"
        @click="$emit('click')"
    >
        <span :class="['relative h-5 w-9 shrink-0 rounded-full transition-colors duration-200', checked ? 'bg-white/35 dark:bg-gray-900/20' : 'bg-gray-400 dark:bg-gray-600']" aria-hidden="true">
            <span :class="['absolute left-0.5 top-0.5 h-4 w-4 rounded-full bg-white shadow-sm transition-transform duration-200', checked ? 'translate-x-full' : 'translate-x-0']"></span>
        </span>
        <span>{{ checked ? activeText : inactiveText }}</span>
    </button>
</template>
