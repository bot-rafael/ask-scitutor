<template>
  <div class="question-monitoring-container">
    <!-- Page Header -->
    <header class="page-header">
      <div>
        <h1 class="text-2xl font-bold text-gray-800">Question Monitoring</h1>
        <p class="text-gray-500">Live monitoring of user submitted questions</p>
      </div>
      <div class="header-actions">
        <span class="status-badge" :class="isPolling ? 'status-active' : 'status-inactive'">
          <span class="dot"></span>
          {{ isPolling ? 'Live Polling Active' : 'Polling Paused' }}
        </span>
        <button class="btn btn-outline" @click="togglePolling">
          {{ isPolling ? 'Pause' : 'Resume' }}
        </button>
      </div>
    </header>

    <div class="monitoring-layout">
      <!-- Left Panel: Live Event Log Feed -->
      <section class="left-panel">
        <div class="panel-header">
          <h2 class="text-lg font-semibold text-gray-700">Live Event Feed</h2>
          <span class="badge">{{ questions.length }} records</span>
        </div>
        
        <div class="feed-container" ref="feedContainer">
          <div v-if="loading && questions.length === 0" class="loading-state">
            <div class="spinner"></div>
            <p>Waiting for events...</p>
          </div>
          
          <div v-else-if="questions.length === 0" class="empty-state">
            <p>No questions recorded yet.</p>
          </div>
          
          <ul v-else class="event-list">
            <li 
              v-for="item in sortedQuestions" 
              :key="item.id || item._id" 
              class="event-item"
              :class="{ 'selected': selectedItem && (selectedItem.id === item.id || selectedItem._id === item._id) }"
              @click="selectItem(item)"
            >
              <div class="event-time">{{ formatTime(item.createdAt) }}</div>
              <div class="event-content">
                <div class="event-title">
                  <span class="subject-badge" :class="item.subject?.toLowerCase() || 'default'">
                    {{ item.subject || 'Unknown' }}
                  </span>
                  <span class="user-email truncate">{{ item.userEmail || item.user }}</span>
                </div>
                <p class="event-preview truncate">{{ item.input || item.question }}</p>
              </div>
              <div class="event-status">
                <span class="status-icon" :class="item.status === 'failed' ? 'text-red-500' : 'text-green-500'">
                  {{ item.status === 'failed' ? '⚠️' : '✓' }}
                </span>
              </div>
            </li>
          </ul>
        </div>
      </section>

      <!-- Right Panel: Deep Diagnostic Data -->
      <section class="right-panel">
        <div class="panel-header">
          <h2 class="text-lg font-semibold text-gray-700">Diagnostic Details</h2>
        </div>
        
        <div v-if="!selectedItem" class="empty-diagnostic">
          <div class="icon-placeholder">🔍</div>
          <p>Select an event from the feed to view deep diagnostics</p>
        </div>
        
        <div v-else class="diagnostic-content">
          <div class="detail-card">
            <h3 class="detail-title">Query String</h3>
            <div class="code-block">
              {{ selectedItem.input || selectedItem.question || 'N/A' }}
            </div>
          </div>

          <div class="metrics-grid">
            <div class="metric-box">
              <span class="metric-label">User Role</span>
              <span class="metric-value capitalize">{{ selectedItem.userRole || 'student' }}</span>
            </div>
            <div class="metric-box">
              <span class="metric-label">Subject</span>
              <span class="metric-value capitalize">{{ selectedItem.subject || 'N/A' }}</span>
            </div>
            <div class="metric-box">
              <span class="metric-label">Token Count</span>
              <span class="metric-value" :class="{'text-orange-600': selectedItem.tokensUsed >= 40}">
                {{ selectedItem.tokensUsed || selectedItem.estimatedTokens || '0' }}
              </span>
            </div>
            <div class="metric-box">
              <span class="metric-label">Model Latency</span>
              <span class="metric-value font-mono" :class="getLatencyColor(selectedItem.latencyMs)">
                {{ selectedItem.latencyMs ? `${selectedItem.latencyMs.toFixed(2)} ms` : 'N/A' }}
              </span>
            </div>
          </div>

          <div class="detail-card mt-6" v-if="selectedItem.output || selectedItem.answer">
            <h3 class="detail-title">Generated Answer</h3>
            <div class="answer-block">
              {{ selectedItem.output || selectedItem.answer }}
            </div>
          </div>

          <div class="detail-card mt-6" v-if="selectedItem.status === 'failed' || selectedItem.blockReason">
            <h3 class="detail-title text-red-600">Error / Block Reason</h3>
            <div class="error-block">
              {{ selectedItem.blockReason || selectedItem.errorCode || 'Inference Failed' }}
            </div>
          </div>
          
          <div class="diagnostic-actions mt-6">
            <button class="btn btn-primary" @click="flagItem(selectedItem)">Flag for Review</button>
            <button class="btn btn-outline" @click="selectedItem = null">Close Diagnostics</button>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// State
const questions = ref([])
const selectedItem = ref(null)
const loading = ref(true)
const isPolling = ref(true)
const feedContainer = ref(null)
let pollingInterval = null

// Computed
const sortedQuestions = computed(() => {
  return [...questions.value].sort((a, b) => {
    return new Date(b.createdAt) - new Date(a.createdAt)
  })
})

// Methods
const fetchQuestions = async () => {
  try {
    const response = await fetch('/api/admin/questions?limit=50&sort=createdAt_desc', {
      headers: {
        'Authorization': `Bearer ${localStorage.getItem('admin_token') || ''}`,
        'Content-Type': 'application/json'
      }
    })
    
    if (response.ok) {
      const data = await response.json()
      const newData = data.data || data
      questions.value = newData
    }
  } catch (error) {
    console.error('Failed to fetch questions:', error)
  } finally {
    loading.value = false
  }
}

const startPolling = () => {
  isPolling.value = true
  fetchQuestions()
  pollingInterval = setInterval(fetchQuestions, 5000)
}

const stopPolling = () => {
  isPolling.value = false
  if (pollingInterval) {
    clearInterval(pollingInterval)
    pollingInterval = null
  }
}

const togglePolling = () => {
  if (isPolling.value) {
    stopPolling()
  } else {
    startPolling()
  }
}

const selectItem = (item) => {
  selectedItem.value = item
}

const flagItem = async (item) => {
  alert(`Item ${item.id || item._id} flagged for review.`)
}

const formatTime = (isoString) => {
  if (!isoString) return '--:--:--'
  const date = new Date(isoString)
  return date.toLocaleTimeString([], { hour12: false, hour: '2-digit', minute: '2-digit', second: '2-digit' })
}

const getLatencyColor = (latency) => {
  if (!latency) return 'text-gray-500'
  if (latency < 2000) return 'text-green-600'
  if (latency < 5000) return 'text-amber-500'
  return 'text-red-600'
}

onMounted(() => {
  startPolling()
})

onUnmounted(() => {
  stopPolling()
})
</script>

<style scoped>
.question-monitoring-container {
  display: flex;
  flex-direction: column;
  height: 100%;
  min-height: calc(100vh - 64px);
  background-color: #f8fafc;
  padding: 1.5rem;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.5rem;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.status-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.875rem;
  font-weight: 500;
  background-color: white;
  border: 1px solid #e2e8f0;
}

.status-active .dot {
  width: 8px;
  height: 8px;
  background-color: #10b981;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

.status-inactive .dot {
  width: 8px;
  height: 8px;
  background-color: #ef4444;
  border-radius: 50%;
}

@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.4); }
  70% { box-shadow: 0 0 0 6px rgba(16, 185, 129, 0); }
  100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
}

.btn {
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-primary {
  background-color: #3b82f6;
  color: white;
  border: none;
}

.btn-primary:hover {
  background-color: #2563eb;
}

.btn-outline {
  background-color: white;
  color: #374151;
  border: 1px solid #d1d5db;
}

.btn-outline:hover {
  background-color: #f3f4f6;
}

.monitoring-layout {
  display: flex;
  flex: 1;
  gap: 1.5rem;
  min-height: 0;
  overflow: hidden;
}

.left-panel, .right-panel {
  background: white;
  border-radius: 0.75rem;
  border: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
}

.left-panel {
  flex: 1;
  max-width: 45%;
}

.right-panel {
  flex: 1;
}

.panel-header {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #f8fafc;
  border-top-left-radius: 0.75rem;
  border-top-right-radius: 0.75rem;
}

.badge {
  background-color: #eff6ff;
  color: #2563eb;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 600;
}

.feed-container {
  flex: 1;
  overflow-y: auto;
  padding: 0;
}

.loading-state, .empty-state, .empty-diagnostic {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: #6b7280;
  padding: 2rem;
  text-align: center;
}

.spinner {
  border: 3px solid #f3f3f3;
  border-top: 3px solid #3b82f6;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  animation: spin 1s linear infinite;
  margin-bottom: 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.event-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.event-item {
  display: flex;
  align-items: flex-start;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #f1f5f9;
  cursor: pointer;
  transition: background-color 0.15s;
}

.event-item:hover {
  background-color: #f8fafc;
}

.event-item.selected {
  background-color: #eff6ff;
  border-left: 4px solid #3b82f6;
  padding-left: calc(1.5rem - 4px);
}

.event-time {
  font-size: 0.75rem;
  color: #94a3b8;
  font-family: monospace;
  width: 70px;
  flex-shrink: 0;
  margin-top: 0.25rem;
}

.event-content {
  flex: 1;
  min-width: 0;
  padding: 0 1rem;
}

.event-title {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.25rem;
}

.subject-badge {
  font-size: 0.7rem;
  padding: 0.1rem 0.4rem;
  border-radius: 0.25rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.subject-badge.physics { background-color: #e0e7ff; color: #4338ca; }
.subject-badge.chemistry { background-color: #dcfce7; color: #15803d; }
.subject-badge.biology { background-color: #fce7f3; color: #be185d; }
.subject-badge.mathematics { background-color: #ffedd5; color: #c2410c; }
.subject-badge.default { background-color: #f1f5f9; color: #475569; }

.user-email {
  font-size: 0.875rem;
  font-weight: 500;
  color: #334155;
}

.event-preview {
  font-size: 0.875rem;
  color: #64748b;
  margin: 0;
}

.truncate {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.diagnostic-content {
  padding: 1.5rem;
  overflow-y: auto;
  flex: 1;
}

.icon-placeholder {
  font-size: 3rem;
  margin-bottom: 1rem;
  opacity: 0.5;
}

.detail-card {
  margin-bottom: 1.5rem;
}

.detail-title {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.75rem;
}

.code-block {
  background-color: #1e293b;
  color: #f8fafc;
  padding: 1rem;
  border-radius: 0.5rem;
  font-family: monospace;
  font-size: 0.875rem;
  white-space: pre-wrap;
  word-break: break-word;
}

.answer-block {
  background-color: #f0fdf4;
  border: 1px solid #bbf7d0;
  color: #166534;
  padding: 1rem;
  border-radius: 0.5rem;
  font-size: 0.95rem;
  line-height: 1.5;
}

.error-block {
  background-color: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 1rem;
  border-radius: 0.5rem;
  font-family: monospace;
}

.metrics-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}

.metric-box {
  background-color: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 0.5rem;
  padding: 1rem;
  display: flex;
  flex-direction: column;
}

.metric-label {
  font-size: 0.75rem;
  color: #64748b;
  font-weight: 600;
  text-transform: uppercase;
  margin-bottom: 0.25rem;
}

.metric-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.capitalize {
  text-transform: capitalize;
}

.diagnostic-actions {
  display: flex;
  gap: 1rem;
  border-top: 1px solid #e2e8f0;
  padding-top: 1.5rem;
}
</style>
