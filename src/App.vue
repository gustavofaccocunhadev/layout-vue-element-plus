<template>
  <el-container class="layout">
    <AppSidebar
      v-if="!isMobile"
      :items="menuItems"
      :collapsed="collapsed"
      @toggle="collapsed = !collapsed"
    />

    <el-main class="main">
      <!-- Botão de menu só no mobile -->
      <el-button
        v-if="isMobile"
        @click="drawerOpen = true"
        :icon="Expand"
        style="margin-bottom: 12px"
      >
      </el-button>
      <router-view />
    </el-main>
  </el-container>
  <!-- Drawer só no mobile -->
  <el-drawer v-model="drawerOpen" direction="ltr" size="80%" :with-header="false">
    <AppSidebar
      :items="menuItems"
      :collapsed="false"
      :drawer="true"
      @navigate="drawerOpen = false"
    />
  </el-drawer>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import { Expand } from '@element-plus/icons-vue'
import { useRoute } from 'vue-router'
import AppSidebar from '@/components/layout/AppSidebar.vue'

const menuItems = [
  { label: 'Home', path: '/' },
  { label: 'Clientes', path: '/clientes' },
]

const collapsed = ref(false)
const drawerOpen = ref(false)
const isMobile = ref(false)

function updateIsMobile() {
  isMobile.value = window.matchMedia('(max-width: 768px)').matches

  // entrou no mobile? não faz sentido manter colapsado
  if (isMobile.value) collapsed.value = false
}

onMounted(() => {
  updateIsMobile()
  window.addEventListener('resize', updateIsMobile)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updateIsMobile)
})

// Fecha o drawer ao navegar (bom UX)
const route = useRoute()
watch(
  () => route.path,
  () => {
    drawerOpen.value = false
  },
)
</script>

<style scoped>
.layout {
  min-height: 100vh;
}
.main {
  padding: 16px;
}
</style>
