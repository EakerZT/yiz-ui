<template>
  <div style="height: 280px; border: 1px solid var(--yiz-color-border)">
    <y-tab v-model:active="active" type="chrome" :direction="direction" flex @close="onClose">
      <template #rightExtra>
        <y-button size="small" @click="addTab">{{ t('demo.tab.addTab') }}</y-button>
      </template>
      <y-tab-pane
        v-for="id in tabs"
        :key="id"
        :label="id === 3 ? t('demo.tab.chromeLongLabel') : t('demo.tab.tabN', { index: id })"
        :closable="id !== 1"
        :disabled="id === 2"
      >
        <p style="padding: 16px">{{ t('demo.tab.tabNContent', { index: id }) }}</p>
      </y-tab-pane>
    </y-tab>
  </div>
  <y-radio-button-group v-model:value="direction" size="small" style="margin-top: 16px">
    <y-radio-button value="top">{{ t('demo.tab.directionTop') }}</y-radio-button>
    <y-radio-button value="bottom">{{ t('demo.tab.directionBottom') }}</y-radio-button>
    <y-radio-button value="left">{{ t('demo.tab.directionLeft') }}</y-radio-button>
    <y-radio-button value="right">{{ t('demo.tab.directionRight') }}</y-radio-button>
  </y-radio-button-group>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { useLocale } from 'yiz-ui'

const t = useLocale()
const active = ref(1)
const direction = ref<'top' | 'bottom' | 'left' | 'right'>('top')
const tabs = ref(Array.from({ length: 15 }, (_, index) => index + 1))
let nextId = 16

function addTab() {
  const id = nextId++
  tabs.value.push(id)
  active.value = id
}

function onClose(key: number) {
  tabs.value = tabs.value.filter((id) => id !== key)
}
</script>
