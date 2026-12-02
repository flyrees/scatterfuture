<script setup lang="ts">
import { computed } from 'vue'
import { useData, withBase } from 'vitepress'

const { site, localeIndex, page, isDark } = useData()

// 跳到另一语言下的同一篇文档，而不是语言首页
const locales = computed(() => {
  const path = page.value.relativePath
    .replace(/(^|\/)index\.md$/, '$1')
    .replace(/\.md$/, '')
  const currentLink =
    site.value.locales[localeIndex.value]?.link ||
    (localeIndex.value === 'root' ? '/' : `/${localeIndex.value}/`)
  const prefix = currentLink.replace(/^\//, '')
  const rest = path.startsWith(prefix) ? path.slice(prefix.length) : path

  return Object.entries(site.value.locales).map(([key, locale]) => {
    const link = locale.link || (key === 'root' ? '/' : `/${key}/`)
    return {
      key,
      label: locale.label,
      link: withBase(link + rest)
    }
  })
})

function toggleAppearance() {
  isDark.value = !isDark.value
}
</script>

<template>
  <div class="pf-sidebar-footer">
    <div class="pf-sidebar-footer-lang">
      <a
        v-for="locale in locales"
        :key="locale.key"
        :href="locale.link"
        :class="{ active: locale.key === localeIndex }"
      >
        {{ locale.label }}
      </a>
    </div>
    <button type="button" class="pf-sidebar-footer-appearance" @click="toggleAppearance">
      <span class="vpi-moon" :class="{ off: isDark }" />
      <span class="vpi-sun" :class="{ off: !isDark }" />
      {{ isDark ? '浅色模式' : '深色模式' }}
    </button>
  </div>
</template>

<style scoped>
.pf-sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 28px;
  padding-top: 20px;
  border-top: 1px solid var(--vp-c-divider);
}

@media (min-width: 960px) {
  .pf-sidebar-footer {
    display: none;
  }
}

.pf-sidebar-footer-lang {
  display: flex;
  gap: 20px;
}

.pf-sidebar-footer-lang a {
  font-size: 14px;
  color: var(--vp-c-text-2);
  transition: color 0.2s;
}

.pf-sidebar-footer-lang a:hover,
.pf-sidebar-footer-lang a.active {
  color: var(--vp-c-brand-1);
}

.pf-sidebar-footer-lang a.active {
  font-weight: 600;
}

.pf-sidebar-footer-appearance {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  color: var(--vp-c-text-2);
  transition: color 0.2s;
}

.pf-sidebar-footer-appearance:hover {
  color: var(--vp-c-text-1);
}

.pf-sidebar-footer-appearance .vpi-sun,
.pf-sidebar-footer-appearance .vpi-moon {
  font-size: 14px;
}

.pf-sidebar-footer-appearance .vpi-sun.off,
.pf-sidebar-footer-appearance .vpi-moon.off {
  display: none;
}
</style>
