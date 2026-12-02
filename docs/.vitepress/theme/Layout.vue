<script setup lang="ts">
import DefaultTheme from 'vitepress/theme'
import SidebarIndicator from './SidebarIndicator.vue'
import SidebarFooter from './SidebarFooter.vue'

const Layout = DefaultTheme.Layout
</script>

<template>
  <Layout>
    <template #sidebar-nav-after>
      <SidebarFooter />
    </template>
  </Layout>
  <SidebarIndicator />
</template>
