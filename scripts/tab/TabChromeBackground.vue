<script lang="ts" setup>
// 参考 pure-admin 的 Chrome 页签轮廓，使用独立端帽避免长标题拉伸圆角或 SVG ID 冲突。
defineProps<{ vertical: boolean }>()
</script>

<template>
  <span class="yiz-tab-chrome-background" aria-hidden="true">
    <span v-for="cap in 2" :key="cap" class="yiz-tab-chrome-cap" :class="{ 'yiz-tab-chrome-cap-last': cap === 2 }">
      <svg v-if="vertical" width="100%" height="100%" focusable="false">
        <svg width="18" height="18" viewBox="0 0 18 18">
          <path d="M0 0H2C2 4.5 6.5 9 11 9H18V18H0Z" fill="currentColor" />
        </svg>
        <rect x="18" y="9" width="calc(100% - 36px)" height="9" fill="currentColor" />
        <svg x="100%" width="18" height="18" viewBox="0 0 18 18" style="transform: translateX(-18px)">
          <path d="M0 9H10C14.5 9 18 12.5 18 17V18H0Z" fill="currentColor" />
        </svg>
      </svg>
      <svg v-else width="100%" height="100%" viewBox="0 0 18 36" preserveAspectRatio="none" focusable="false">
        <path d="M18 0H17C12.5 0 9 3.5 9 8V26C9 30.5 4.5 34 0 34V36H18Z" fill="currentColor" />
      </svg>
    </span>
    <span class="yiz-tab-chrome-middle" />
  </span>
</template>
