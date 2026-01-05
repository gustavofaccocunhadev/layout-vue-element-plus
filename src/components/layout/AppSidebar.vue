<template>
  <el-aside :width="asideWidth" class="aside" :class="{ 'aside--drawer': drawer }">
    <div class="top">
      <div class="brand" v-if="showBrand">Meu App</div>

      <!-- Toggle só no desktop -->
      <el-button
        v-if="!drawer"
        text
        class="toggle"
        @click="$emit('toggle')"
        aria-label="Alternar menu"
        :icon="collapsed ? Expand : Fold"
      >
      </el-button>
    </div>

    <el-menu
      router
      :default-active="activePath"
      :collapse="menuCollapsed"
      :collapse-transition="true"
      class="menu"
      @select="onSelect"
    >
      <el-menu-item v-for="item in items" :key="item.path" :index="item.path">
        <!-- No drawer sempre mostra texto completo -->
        <span v-if="!menuCollapsed">{{ item.label }}</span>
        <span v-else class="mini">{{ item.label[0] }}</span>
      </el-menu-item>
    </el-menu>
  </el-aside>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { Expand, Fold } from '@element-plus/icons-vue'

const props = defineProps({
  items: { type: Array, required: true },
  collapsed: { type: Boolean, default: false },
  drawer: { type: Boolean, default: false }, // <- novo
})

const emit = defineEmits(['toggle', 'navigate']) // <- novo "navigate"

const route = useRoute()
const activePath = computed(() => route.path)

// No drawer não faz sentido colapsar
const menuCollapsed = computed(() => (props.drawer ? false : props.collapsed))

// Largura: no drawer ocupa 100%, no desktop varia
const asideWidth = computed(() => {
  if (props.drawer) return '100%'
  return props.collapsed ? '64px' : '240px'
})

// Marca/brand: mostra no drawer e no desktop quando não colapsado
const showBrand = computed(() => props.drawer || !props.collapsed)

function onSelect() {
  // quando clicar em um item, o pai pode fechar o drawer
  emit('navigate')
}
</script>

<style scoped>
.aside {
  border-right: 1px solid var(--el-border-color);
  height: 100vh;
  transition: width 0.2s ease;
  overflow: hidden;
}

.aside--drawer {
  height: auto; /* dentro do drawer, não precisa 100vh */
  border-right: none;
}

.top {
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 10px;
  border-bottom: 1px solid var(--el-border-color);
}

.brand {
  font-weight: 700;
  white-space: nowrap;
}

.menu {
  border-right: none;
}

.mini {
  display: inline-block;
  width: 100%;
  text-align: center;
  font-weight: 600;
}
</style>
