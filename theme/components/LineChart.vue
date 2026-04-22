<template>
    <div class="h-100 mx-auto">
    <Line :data="chartData" :options="chartOptions" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { Line } from 'vue-chartjs'
import {
  Chart,
  LineElement,
  PointElement,
  LinearScale,
  Title,
  CategoryScale,
  Tooltip,
  Legend
} from 'chart.js'

import stats from './rolldown-version-stats.json'

// Register Chart.js components
Chart.register(LineElement, PointElement, LinearScale, Title, CategoryScale, Tooltip, Legend)

// Example: Import your stats data (replace with actual import)

// Prepare chart data
const chartData = ref({
  labels: stats.map(item => item.version),
  datasets: [
    {
      label: 'Rolldown Version Bundle Size',
      data: stats.map(item => item.totalSize),
      borderColor: '#42b983',
      backgroundColor: 'rgba(66, 185, 131, 0.2)',
      fill: true,
      tension: 0.4
    }
  ]
})

const chartOptions = ref({
  responsive: true,
  plugins: {
    legend: { display: true },
    title: { display: true, text: 'Rolldown Version Stats (minimal react-router app)' }
  },
  scales: {
    x: { title: { display: true, text: 'Version' } },
    y: { 
      title: { display: true, text: 'Bundle Size (bytes)' } 
    }
  }
})
</script>