<template>
  <div class="admin-dashboard-container">
    <!-- Page Title -->
    <header class="page-header">
      <h1 class="text-2xl font-bold text-gray-800">Dashboard Overview</h1>
      <p class="text-gray-500">Real-time system summary</p>
    </header>

    <!-- Summary Cards Row -->
    <section class="summary-cards-row">
      <div class="kpi-card">
        <div class="card-icon bg-blue-100 text-blue-600">❓</div>
        <div class="card-content">
          <h3 class="card-value">{{ formatNumber(metrics?.questionMetrics?.totalQuestions || 0) }}</h3>
          <p class="card-label">Total Questions Asked</p>
          <p class="card-sublabel">All users, all time</p>
        </div>
      </div>

      <div class="kpi-card">
        <div class="card-icon bg-purple-100 text-purple-600">👥</div>
        <div class="card-content">
          <h3 class="card-value">{{ formatNumber(metrics?.userMetrics?.activeToday || 0) }}</h3>
          <p class="card-label">Active Users</p>
          <p class="card-sublabel">Active today</p>
        </div>
      </div>

      <div class="kpi-card">
        <div class="card-icon bg-green-100 text-green-600">⚡</div>
        <div class="card-content">
          <h3 class="card-value">{{ formatLatency(metrics?.performanceMetrics?.avgLatencyMs || 0) }}</h3>
          <p class="card-label">Avg Model Latency</p>
          <p class="card-sublabel">Inference speed</p>
        </div>
      </div>

      <div class="kpi-card">
        <div class="card-icon bg-orange-100 text-orange-600">🧠</div>
        <div class="card-content">
          <h3 class="card-value">
            <span class="status-indicator" :class="getStatusClass(metrics?.systemMetrics?.modelState)"></span>
            {{ metrics?.systemMetrics?.modelState || 'UNKNOWN' }}
          </h3>
          <p class="card-label">System Status</p>
          <p class="card-sublabel">
            RAM: {{ (metrics?.systemMetrics?.memoryUsagePercent || 0).toFixed(1) }}%
          </p>
        </div>
      </div>
    </section>

    <!-- Main Content Grid -->
    <div class="dashboard-grid">
      <!-- Recent Questions Table (Preview) -->
      <section class="panel recent-questions-panel">
        <div class="panel-header">
          <h2 class="panel-title">Recent Activity</h2>
        </div>
        <div class="panel-content p-0">
          <table class="data-table">
            <thead>
              <tr>
                <th>Question (truncated)</th>
                <th>Subject</th>
                <th>Time</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="loading">
                <td colspan="3" class="text-center text-gray-500 py-4">Loading data...</td>
              </tr>
              <tr v-else-if="!recentQuestions || recentQuestions.length === 0">
                <td colspan="3" class="text-center text-gray-500 py-4">No recent activity</td>
              </tr>
              <tr v-for="q in recentQuestions" :key="q.id" v-else>
                <td class="truncate-cell" :title="q.input">{{ q.input }}</td>
                <td>{{ q.subject }}</td>
                <td class="text-gray-500">{{ formatRelativeTime(q.createdAt) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="panel-footer">
          <button class="btn-link" @click="navigateToQuestions">View All Questions →</button>
        </div>
      </section>

      <!-- System Status Panel -->
      <section class="panel system-status-panel">
        <div class="panel-header">
          <h2 class="panel-title">System Health</h2>
        </div>
        <div class="panel-content">
          <ul class="status-list">
            <li class="status-item">
              <span class="status-label">T5 Model Status</span>
              <span class="status-value badge-outline">
                <span class="dot" :class="metrics?.systemMetrics?.modelState === 'READY' ? 'bg-green-500' : 'bg-red-500'"></span>
                {{ metrics?.systemMetrics?.modelState === 'READY' ? 'Active' : (metrics?.systemMetrics?.modelState || 'Unknown') }}
              </span>
            </li>
            <li class="status-item">
              <span class="status-label">Memory Usage</span>
              <span class="status-value">
                {{ (metrics?.systemMetrics?.memoryUsageMB || 0).toFixed(1) }} MB / 512 MB
              </span>
            </li>
            <li class="status-item">
              <span class="status-label">Token Hits Rate</span>
              <span class="status-value" :class="{'text-red-500': metrics?.tokenMetrics?.tokenLimitHitRate > 15}">
                {{ (metrics?.tokenMetrics?.tokenLimitHitRate || 0).toFixed(1) }}%
              </span>
            </li>
            <li class="status-item">
              <span class="status-label">API Endpoint</span>
              <span class="status-value badge-outline">
                <span class="dot bg-green-500"></span> Online
              </span>
            </li>
          </ul>
        </div>
        <div class="panel-footer">
          <button class="btn-outline" @click="navigateToModelInfo">View Model Info →</button>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const metrics = ref(null)
const recentQuestions = ref([])
const loading = ref(true)
const error = ref(null)
let pollingInterval = null

const fetchDashboardData = async () => {
  try {
    const token = localStorage.getItem('admin_token') || ''
    const headers = {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    }

    const metricsRes = await fetch('/api/admin/metrics', { headers })
    if (metricsRes.ok) {
      metrics.value = await metricsRes.json()
    }

    const questionsRes = await fetch('/api/admin/questions?limit=5&sort=createdAt_desc', { headers })
    if (questionsRes.ok) {
      const qData = await questionsRes.json()
      recentQuestions.value = qData.data || qData
    }
  } catch (err) {
    console.error('Error fetching dashboard data:', err)
    error.value = 'Failed to load dashboard metrics.'
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchDashboardData()
  pollingInterval = setInterval(fetchDashboardData, 30000)
})

onUnmounted(() => {
  if (pollingInterval) {
    clearInterval(pollingInterval)
  }
})

const formatNumber = (num) => {
  if (num == null) return '0'
  return new Intl.NumberFormat('en-US').format(num)
}

const formatLatency = (ms) => {
  if (ms == null) return '0 ms'
  if (ms >= 1000) return `${(ms / 1000).toFixed(2)} s`
  return `${Math.round(ms)} ms`
}

const getStatusClass = (state) => {
  switch (state) {
    case 'READY': return 'status-green'
    case 'BUSY': return 'status-blue'
    case 'LOADING': return 'status-amber'
    case 'FAILED': return 'status-red'
    default: return 'status-gray'
  }
}

const formatRelativeTime = (isoString) => {
  if (!isoString) return ''
  const date = new Date(isoString)
  const now = new Date()
  const diffInSeconds = Math.floor((now - date) / 1000)
  
  if (diffInSeconds < 60) return `${diffInSeconds} sec ago`
  const diffInMinutes = Math.floor(diffInSeconds / 60)
  if (diffInMinutes < 60) return `${diffInMinutes} min ago`
  const diffInHours = Math.floor(diffInMinutes / 60)
  if (diffInHours < 24) return `${diffInHours} hr ago`
  const diffInDays = Math.floor(diffInHours / 24)
  return `${diffInDays} days ago`
}

const navigateToQuestions = () => {
  router.push('/admin/monitoring')
}

const navigateToModelInfo = () => {
  router.push('/admin/model-info')
}
</script>

<style scoped>
.admin-dashboard-container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  padding: 1.5rem;
  background-color: #f1f5f9;
  min-height: calc(100vh - 64px);
}

.page-header {
  margin-bottom: 0.5rem;
}

.summary-cards-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.kpi-card {
  background: white;
  border-radius: 0.5rem;
  padding: 1.5rem;
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
  border: 1px solid #e2e8f0;
}

.card-icon {
  width: 3rem;
  height: 3rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 0.5rem;
  font-size: 1.5rem;
  flex-shrink: 0;
}

.card-content {
  display: flex;
  flex-direction: column;
}

.card-value {
  font-size: 1.75rem;
  font-weight: 700;
  color: #1e293b;
  line-height: 1.2;
  margin-bottom: 0.25rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.card-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  margin: 0;
}

.card-sublabel {
  font-size: 0.75rem;
  color: #94a3b8;
  margin: 0;
  margin-top: 0.25rem;
}

.status-indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  display: inline-block;
}

.status-green { background-color: #10b981; }
.status-blue { background-color: #3b82f6; }
.status-amber { background-color: #f59e0b; }
.status-red { background-color: #ef4444; }
.status-gray { background-color: #94a3b8; }

.dashboard-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 1.5rem;
}

.panel {
  background: white;
  border-radius: 0.5rem;
  border: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1);
}

.panel-header {
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.panel-title {
  font-size: 1rem;
  font-weight: 600;
  color: #334155;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin: 0;
}

.panel-content {
  padding: 1.5rem;
  flex: 1;
}

.p-0 {
  padding: 0;
}

.panel-footer {
  padding: 1rem 1.5rem;
  border-top: 1px solid #e2e8f0;
  background-color: #f8fafc;
  border-bottom-left-radius: 0.5rem;
  border-bottom-right-radius: 0.5rem;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}

.data-table th, .data-table td {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #f1f5f9;
}

.data-table th {
  background-color: #f8fafc;
  color: #64748b;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
}

.data-table td {
  font-size: 0.875rem;
  color: #334155;
}

.truncate-cell {
  max-width: 250px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.status-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.status-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 1.25rem;
  border-bottom: 1px solid #f1f5f9;
}

.status-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.status-label {
  font-size: 0.875rem;
  color: #64748b;
}

.status-value {
  font-size: 0.875rem;
  font-weight: 500;
  color: #1e293b;
}

.badge-outline {
  display: flex;
  align-items: center;
  gap: 0.375rem;
  padding: 0.25rem 0.625rem;
  border: 1px solid #e2e8f0;
  border-radius: 9999px;
  font-size: 0.75rem;
}

.dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  display: inline-block;
}

.btn-link {
  background: none;
  border: none;
  color: #3b82f6;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  padding: 0;
}

.btn-link:hover {
  text-decoration: underline;
}

.btn-outline {
  background: white;
  border: 1px solid #d1d5db;
  color: #374151;
  font-size: 0.875rem;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  cursor: pointer;
  transition: background-color 0.2s;
  width: 100%;
}

.btn-outline:hover {
  background-color: #f3f4f6;
}

.text-red-500 { color: #ef4444; }
.text-green-500 { color: #10b981; }
.bg-red-500 { background-color: #ef4444; }
.bg-green-500 { background-color: #10b981; }
</style>
