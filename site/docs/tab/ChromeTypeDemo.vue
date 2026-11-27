<template>
  <y-radio-button-group v-model:value="direction" size="small" style="margin-bottom: 16px">
    <y-radio-button value="top">{{ t('demo.tab.directionTop') }}</y-radio-button>
    <y-radio-button value="bottom">{{ t('demo.tab.directionBottom') }}</y-radio-button>
    <y-radio-button value="left">{{ t('demo.tab.directionLeft') }}</y-radio-button>
    <y-radio-button value="right">{{ t('demo.tab.directionRight') }}</y-radio-button>
  </y-radio-button-group>
  <div class="demo-chrome-tabs">
    <y-tab :key="resetKey" v-model:active="active" type="chrome" :direction="direction">
      <y-tab-pane v-for="(name, index) in pageNames" :key="name" :label="t('demo.tab.' + name)" :closable="index > 0">
        <p>{{ t('demo.tab.chromeContent', { label: t('demo.tab.' + name) }) }}</p>
      </y-tab-pane>
    </y-tab>
  </div>
  <y-button size="small" style="margin-top: 16px" @click="reset">{{ t('demo.tab.chromeReset') }}</y-button>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { useLocale } from 'yiz-ui'

const t = useLocale()
const direction = ref<'top' | 'bottom' | 'left' | 'right'>('top')
const active = ref('prescription')
const resetKey = ref(0)
const pageNames = ['workbench', 'collection', 'prescription', 'ocr', 'review', 'matching']

function reset() {
  resetKey.value++
  active.value = 'prescription'
}
</script>

<style lang="less">
.demo-chrome-tabs {
  border: 1px solid var(--yiz-color-border);
  border-radius: 4px;
  overflow: hidden;

  .yiz-tab-pane {
    min-height: 120px;
    padding: 16px;
  }
}
</style>
