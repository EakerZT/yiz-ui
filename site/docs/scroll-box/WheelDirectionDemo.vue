<template>
  <y-radio-button-group v-model:value="direction" size="small" style="margin-bottom: 12px">
    <y-radio-button value="native">{{ t('demo.scrollBox.wheelNative') }}</y-radio-button>
    <y-radio-button value="horizontal">{{ t('demo.scrollBox.wheelHorizontal') }}</y-radio-button>
  </y-radio-button-group>
  <y-scroll-box
    class="demo-wheel-direction"
    :height="100"
    :wheel-direction="direction"
    overflow-y="hidden"
    style="width: 360px; max-width: 100%; border: 1px solid var(--yiz-color-border)"
  >
    <div style="display: flex; gap: 8px; width: max-content; padding: 12px">
      <span v-for="i in 12" :key="i" class="demo-wheel-item">{{ t('demo.scrollBox.item', { index: i }) }}</span>
    </div>
  </y-scroll-box>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { useLocale } from 'yiz-ui'

const t = useLocale()
const direction = ref<'native' | 'horizontal'>('horizontal')
</script>

<style lang="less">
.demo-wheel-item {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 80px;
  height: 50px;
  border-radius: 4px;
  color: var(--yiz-color-primary);
  background: var(--yiz-color-primary-bg);
}
</style>
