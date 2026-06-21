<template>
  <el-card shadow="hover">
    <template #header>
      <div class="card-header">
        <span>菜品列表</span>
        <el-button
          type="primary"
          size="small"
          @click="loadMenuItems"
          :loading="menuLoading"
        >
          刷新菜单
        </el-button>
      </div>
    </template>

    <div v-if="menuItems.length > 0" class="menu-grid">
      <div
        v-for="item in menuItems"
        :key="item.id"
        class="menu-item"
      >
        <div class="menu-item-header">
          <h3>{{ item.dish_name }}</h3>
          <span class="price">&yen;{{ item.price }}</span>
        </div>
        <p class="description">{{ item.description }}</p>
        <div class="menu-item-details">
          <el-tag size="small" type="info">{{ item.category }}</el-tag>
          <el-tag size="small" :type="getSpiceType(item.spice_level)">
            {{ item.spice_level || '不辣' }}
          </el-tag>
        </div>
      </div>
    </div>

    <div v-else-if="menuLoading" class="loading-menu">
      <el-icon class="is-loading"><Loading /></el-icon>
      <p>加载中...</p>
    </div>

    <div v-else class="empty-menu">
      <el-empty description="暂无菜品数据">
        <el-button type="primary" @click="loadMenuItems">重新加载</el-button>
      </el-empty>
    </div>
  </el-card>
</template>

<script>
import { ref } from 'vue'
import { menuAPI } from '@/api/index.js'
import { ElMessage } from 'element-plus'
import { Loading } from '@element-plus/icons-vue'

export default {
  name: 'MenuPage',
  components: { Loading },
  setup() {
    const menuItems = ref([])
    const menuLoading = ref(false)

    const getSpiceType = (level) => {
      if (!level) return 'info'
      const map = {
        '不辣': 'info',
        '微辣': 'success',
        '中辣': 'warning',
        '辣': 'warning',
        '特辣': 'danger',
        '超辣': 'danger'
      }
      return map[level] || 'info'
    }

    const loadMenuItems = async () => {
      menuLoading.value = true
      try {
        const result = await menuAPI.getMenuList()
        menuItems.value = result.menu_items || result || []
        ElMessage.success('菜单加载成功')
      } catch (error) {
        ElMessage.error(error.message || '加载菜单失败')
      } finally {
        menuLoading.value = false
      }
    }

    return {
      menuItems,
      menuLoading,
      getSpiceType,
      loadMenuItems
    }
  },
  mounted() {
    this.loadMenuItems()
  }
}
</script>

<style scoped>
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

.menu-item {
  border: 1px solid #ebeef5;
  border-radius: 4px;
  padding: 15px;
  transition: all 0.3s;
  background-color: white;
}

.menu-item:hover {
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  transform: translateY(-2px);
}

.menu-item-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.menu-item-header h3 {
  margin: 0;
}

.price {
  color: #F56C6C;
  font-weight: bold;
}

.description {
  margin: 10px 0;
  color: #606266;
  font-size: 14px;
}

.menu-item-details {
  display: flex;
  gap: 5px;
  margin: 10px 0 0 0;
}

.empty-menu,
.loading-menu {
  padding: 20px;
  text-align: center;
}
</style>