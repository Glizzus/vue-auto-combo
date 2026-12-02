<!--
  Type-level checks only (run by `vue-tsc --noEmit -p tsconfig.json`); never
  mounted. Proves consumers get their own option type back without casts.
-->
<script setup lang="ts">
import { ref } from 'vue'
import AutoCombo from '../src/AutoCombo.vue'
import type { AutoComboInstance } from '../src/index'

const fruits = ['Apple', 'Banana']
const countries = [
  { value: 'us', label: 'United States', code: 'USA' },
  { value: 'fr', label: 'France', code: 'FRA' },
]
const mixed = ['Other', { value: 'fr', label: 'France' }]
const value = ref<string | null>(null)

const combo = ref<AutoComboInstance | null>(null)
const valid: boolean | undefined = combo.value?.validate()
combo.value?.focus()
</script>

<template>
  <!-- 1. string options: `o` is a string -->
  <AutoCombo v-model="value" :options="fruits" :filter="(l, q, o) => o.startsWith(q)" />
  <!-- 2. object options: extra fields reachable with no cast -->
  <AutoCombo v-model="value" :options="countries" :filter="(l, q, o) => o.code === q" />
  <!-- 3. mixed arrays compile -->
  <AutoCombo v-model="value" :options="mixed" />
  <!-- 4. an object without `label` is rejected -->
  <!-- @vue-expect-error -->
  <AutoCombo v-model="value" :options="[{ value: 'us' }]" />
  <!-- 5. template ref typed AutoComboInstance -->
  <AutoCombo ref="combo" v-model="value" :options="fruits" />
</template>
