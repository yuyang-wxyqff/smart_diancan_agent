<template>
  <el-card shadow="hover">
    <template #header>
      <div class="card-header">
        <span>配送范围查询</span>
      </div>
    </template>

    <div class="delivery-input-area">
      <el-input
        v-model="deliveryAddress"
        placeholder="请输入您的地址，例如：'北京市海淀区中关村大街1号'"
        class="delivery-input"
        size="large"
      />
      <el-select
        v-model="travelMode"
        placeholder="选择出行方式"
        class="travel-select"
        size="large"
      >
        <el-option label="步行距离" value="1" />
        <el-option label="驾车距离" value="3" />
        <el-option label="骑行距离" value="2" />
      </el-select>
      <el-button
        type="primary"
        @click="checkDelivery"
        :loading="deliveryLoading"
        class="delivery-button"
        size="large"
      >
        查询配送范围
      </el-button>
    </div>

    <div v-if="deliveryResponse" class="delivery-response">
      <el-alert
        :title="deliveryResponse.message"
        :type="deliveryResponse.in_range ? 'success' : 'warning'"
        :closable="false"
        show-icon
      />
      <div v-if="deliveryResponse.distance" class="delivery-details">
        <p>距离: <span style="color:red">{{ deliveryResponse.distance.toFixed(2) }}</span> 公里</p>
        <p>时间: <span style="color:red">{{ Math.floor(deliveryResponse.duration/60) }}</span> 分钟 <span style="color:red"> {{ deliveryResponse.duration%60 }}</span> 秒</p>
        <p>地址: {{ deliveryResponse.formatted_address }}</p>
      </div>
    </div>
  </el-card>
</template>

<script>
import { ref } from 'vue'
import { deliveryAPI } from '@/api/index.js'
import { ElMessage } from 'element-plus'

export default {
  name: 'DeliveryPage',
  setup() {
    const deliveryAddress = ref('')
    const travelMode = ref('3')
    const deliveryResponse = ref(null)
    const deliveryLoading = ref(false)

    const checkDelivery = async () => {
      if (!deliveryAddress.value.trim()) {
        ElMessage.warning('请输入配送地址')
        return
      }

      deliveryLoading.value = true
      try {
        const result = await deliveryAPI.checkRange(
          deliveryAddress.value,
          parseInt(travelMode.value)
        )
        deliveryResponse.value = result
        ElMessage.success('查询完成')
      } catch (error) {
        ElMessage.error(error.message || '查询失败')
      } finally {
        deliveryLoading.value = false
      }
    }

    return {
      deliveryAddress,
      travelMode,
      deliveryResponse,
      deliveryLoading,
      checkDelivery
    }
  }
}
</script>

<style scoped>
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.delivery-input-area {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  margin-bottom: 20px;
}

.delivery-input {
  flex: 1;
  min-width: 300px;
  margin-bottom: 10px;
}

.travel-select {
  min-width: 150px;
  margin-bottom: 10px;
}

.delivery-button {
  min-width: 150px;
  margin-bottom: 10px;
}

.delivery-details {
  margin-top: 10px;
}
</style>