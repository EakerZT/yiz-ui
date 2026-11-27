<template>
  <div style="display: flex; flex-direction: column; gap: 16px">
    <y-radio-group v-model:value="pushMode">
      <y-radio value="default">{{ t('demo.drawer.pushDefault') }}</y-radio>
      <y-radio value="custom">{{ t('demo.drawer.pushCustom') }}</y-radio>
      <y-radio value="disabled">{{ t('demo.drawer.pushDisabled') }}</y-radio>
    </y-radio-group>
    <y-button-group>
      <y-button @click="openDrawer('left')">Left</y-button>
      <y-button @click="openDrawer('right')">Right</y-button>
      <y-button @click="openDrawer('top')">{{ t('demo.drawer.top') }}</y-button>
      <y-button @click="openDrawer('bottom')">{{ t('demo.drawer.bottom') }}</y-button>
    </y-button-group>
  </div>

  <y-drawer
    v-model:show="visible13"
    :title="t('demo.drawer.firstLevel')"
    :placement="placement"
    :push="push"
    width="360px"
    height="300px"
  >
    <p>{{ t('demo.drawer.firstLevelContent') }}</p>
    <p>{{ t('demo.drawer.pushHint') }}</p>
    <div style="margin-top: 16px">
      <y-button type="primary" @click="visible14 = true">{{ t('demo.drawer.openSecondLevel') }}</y-button>
    </div>
    <y-drawer
      v-model:show="visible14"
      :title="t('demo.drawer.secondLevel')"
      :placement="placement"
      :push="push"
      width="360px"
      height="300px"
    >
      <p>{{ t('demo.drawer.secondLevelContent') }}</p>
      <p style="margin-top: 8px; color: #888">{{ t('demo.drawer.secondLevelMaskHint') }}</p>
      <y-button style="margin-top: 16px" type="primary" @click="visible15 = true">
        {{ t('demo.drawer.openThirdLevel') }}
      </y-button>
      <y-drawer
        v-model:show="visible15"
        :title="t('demo.drawer.thirdLevel')"
        :placement="placement"
        width="360px"
        height="300px"
      >
        <p>{{ t('demo.drawer.pushHint') }}</p>
      </y-drawer>
    </y-drawer>
  </y-drawer>
</template>

<script lang="ts" setup>
import { computed, ref } from 'vue'
import { useLocale } from 'yiz-ui'

const t = useLocale()

const visible13 = ref(false)

const visible14 = ref(false)
const visible15 = ref(false)
const placement = ref<'left' | 'right' | 'top' | 'bottom'>('right')
const pushMode = ref('default')
const push = computed(() => {
  if (pushMode.value === 'disabled') return false
  return pushMode.value === 'custom' ? { distance: 80 } : true
})

function openDrawer(value: typeof placement.value) {
  placement.value = value
  visible13.value = true
}
</script>
