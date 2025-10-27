<script setup lang="ts">
import { onMounted, ref } from 'vue'
import * as echarts from 'echarts'

// 容器元素
const container = ref(null)

onMounted(() => {
  // 获取实例
  const chartInstance = echarts.init(container.value)
  
  chartInstance.setOption({
    xAxis: {
      type: 'category',
      show: false,
      boundaryGap: false,
    },
    yAxis: {
      show: false,
    },
    series: [
      {
        type: 'line',
        data: [
          620, 432, 220, 534, 790, 430, 220, 320, 532, 320, 834, 690, 530, 220,
          620,
        ],
        areaStyle: {
          color: 'purple',
        },
        lineStyle: {
          width: 0,
        },
        itemStyle: {
          opacity: 0,
        },
        smooth: true,
      },
    ],
    grid: {
      top: 0,
      bottom: 0,
      left: 0,
      right: 0,
    },
  })
})
</script>

<template>
  <div>
    <div ref="container" style="width: 600px;height:400px;"></div>
  </div>
</template>

<style lang="scss" scoped></style>