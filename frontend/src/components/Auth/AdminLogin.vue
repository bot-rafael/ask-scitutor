<template>
  <div class="admin-auth-container">
    <div class="auth-card admin-card">
      <div class="auth-header">
        <div class="admin-badge">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
            <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
          </svg>
        </div>
        <h2>System Administration</h2>
        <p class="subtitle">Secure portal access for authorized personnel only.</p>
      </div>

      <form @submit.prevent="handleAdminLogin" class="auth-form" novalidate>
        
        <div class="form-group">
          <label for="admin-email">Administrator Email</label>
          <input 
            id="admin-email"
            type="email" 
            v-model="formState.email" 
            placeholder="admin@scitutor.internal"
            :disabled="isLockedOut || isSubmitting"
            :class="{ 'has-error': errors.email }"
          />
          <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
        </div>

        <div class="form-group">
          <label for="admin-key">Master Key</label>
          <input 
            id="admin-key"
            type="password" 
            v-model="formState.adminKey" 
            placeholder="••••••••••••••••"
            :disabled="isLockedOut || isSubmitting"
            :class="{ 'has-error': errors.adminKey }"
          />
          <span v-if="errors.adminKey" class="error-text">{{ errors.adminKey }}</span>
        </div>

        <div v-if="globalError" class="global-error">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="10"></circle>
            <line x1="12" y1="8" x2="12" y2="12"></line>
            <line x1="12" y1="16" x2="12.01" y2="16"></line>
          </svg>
          {{ globalError }}
        </div>

        <div v-if="isLockedOut" class="lockout-warning">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path>
            <line x1="12" y1="9" x2="12" y2="13"></line>
            <line x1="12" y1="17" x2="12.01" y2="17"></line>
          </svg>
          Too many failed attempts. Try again in {{ formattedLockoutTime }}.
        </div>

        <button 
          type="submit" 
          class="submit-button admin-button" 
          :disabled="isSubmitting || isLockedOut"
        >
          <span v-if="!isSubmitting">Authenticate</span>
          <span v-else class="loader"></span>
        </button>
      </form>

      <div class="user-link-wrapper">
        <button class="user-link" @click="emit('back-to-user')">
          ← Return to Student Portal
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
// import { useAuthStore } from '@/stores/auth' // Referencing architectural spec §5

const emit = defineEmits(['back-to-user', 'auth-success'])
const router = useRouter()

// UI and Lockout State
const isSubmitting = ref(false)
const globalError = ref('')
const lockoutTimer = ref(null)

const formState = reactive({
  email: '',
  adminKey: '',
  lockoutSeconds: 0 // Tracked in adminFormState as per spec
})

const errors = reactive({
  email: '',
  adminKey: ''
})

const isLockedOut = computed(() => formState.lockoutSeconds > 0)

const formattedLockoutTime = computed(() => {
  const m = Math.floor(formState.lockoutSeconds / 60)
  const s = formState.lockoutSeconds % 60
  return `${m}:${s.toString().padStart(2, '0')}`
})

const clearErrors = () => {
  errors.email = ''
  errors.adminKey = ''
  globalError.value = ''
}

const triggerLockout = () => {
  formState.lockoutSeconds = 300 // 5 minutes (300 seconds)
  globalError.value = 'Account locked due to consecutive failures.'
  
  if (lockoutTimer.value) clearInterval(lockoutTimer.value)
  
  lockoutTimer.value = setInterval(() => {
    formState.lockoutSeconds--
    if (formState.lockoutSeconds <= 0) {
      clearInterval(lockoutTimer.value)
      formState.lockoutSeconds = 0
      globalError.value = ''
    }
  }, 1000)
}

onUnmounted(() => {
  if (lockoutTimer.value) clearInterval(lockoutTimer.value)
})

const validateForm = () => {
  clearErrors()
  let isValid = true

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!formState.email.trim()) {
    errors.email = 'Administrator email is required.'
    isValid = false
  } else if (!emailRegex.test(formState.email)) {
    errors.email = 'Invalid email format.'
    isValid = false
  }

  if (!formState.adminKey.trim()) {
    errors.adminKey = 'Master Key is required.'
    isValid = false
  }

  return isValid
}

const handleAdminLogin = async () => {
  if (isLockedOut.value) return
  if (!validateForm()) return

  isSubmitting.value = true
  
  try {
    // Simulated API call with strict security constraints
    await new Promise((resolve, reject) => {
      setTimeout(() => {
        // Simulating a 429 Admin Lockout response for demonstration
        // reject({ response: { status: 429, data: { message: 'Too many requests' } } })
        
        // Simulating success
        resolve({ token: 'jwt_admin_token_hs256', role: 'admin' })
      }, 1500)
    })

    // In a real implementation:
    // const authStore = useAuthStore()
    // await authStore.adminSignIn({ email: formState.email, adminKey: formState.adminKey })
    
    emit('auth-success', { role: 'admin' })
    router.push('/admin/dashboard')

  } catch (error) {
    console.error('Admin Auth Error:', error)
    
    if (error?.response?.status === 429) {
      triggerLockout()
    } else {
      globalError.value = 'Invalid administrator credentials. This incident will be logged.'
    }
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

.admin-auth-container {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  width: 100%;
  background-color: #020617; /* Slate 950 */
  background-image: radial-gradient(circle at center, #0f172a, #020617);
  font-family: 'Inter', sans-serif;
  padding: 1rem;
  box-sizing: border-box;
}

.auth-card {
  width: 100%;
  max-width: 440px;
  background: rgba(15, 23, 42, 0.8); /* Slate 900 with opacity */
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(148, 163, 184, 0.1);
  border-top: 3px solid #8b5cf6; /* Violet 500 accent for Admin */
  border-radius: 16px;
  padding: 3rem 2.5rem;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(139, 92, 246, 0.1);
  color: #f8fafc;
  transition: all 0.3s ease;
}

.auth-header {
  text-align: center;
  margin-bottom: 2.5rem;
}

.admin-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  background: rgba(139, 92, 246, 0.15); /* Violet tinted background */
  color: #a78bfa; /* Violet 400 */
  border-radius: 12px;
  margin-bottom: 1rem;
}

.auth-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 0.5rem 0;
  color: #f1f5f9; /* Slate 100 */
  letter-spacing: -0.025em;
  text-transform: uppercase;
}

.auth-header .subtitle {
  font-size: 0.9rem;
  color: #94a3b8; /* Slate 400 */
  margin: 0;
  line-height: 1.5;
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-size: 0.8rem;
  font-weight: 600;
  color: #cbd5e1; /* Slate 300 */
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.form-group input {
  width: 100%;
  background: #020617; /* Slate 950 */
  border: 1px solid #334155; /* Slate 700 */
  border-radius: 8px;
  padding: 0.875rem 1rem;
  color: #f8fafc;
  font-size: 1rem;
  font-family: inherit;
  transition: all 0.2s ease;
  box-sizing: border-box;
}

.form-group input:focus:not(:disabled) {
  outline: none;
  border-color: #8b5cf6; /* Violet 500 */
  box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.2);
}

.form-group input::placeholder {
  color: #475569; /* Slate 600 */
}

.form-group input:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: #0f172a;
}

.form-group input.has-error {
  border-color: #ef4444; /* Red 500 */
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.15);
}

.error-text {
  color: #ef4444;
  font-size: 0.8rem;
  font-weight: 500;
}

.global-error {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: rgba(239, 68, 68, 0.1);
  border-left: 3px solid #ef4444;
  color: #fca5a5;
  padding: 0.875rem 1rem;
  border-radius: 6px;
  font-size: 0.875rem;
}

.lockout-warning {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: rgba(245, 158, 11, 0.1);
  border-left: 3px solid #f59e0b; /* Amber 500 */
  color: #fcd34d; /* Amber 300 */
  padding: 0.875rem 1rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
}

.submit-button.admin-button {
  width: 100%;
  background: linear-gradient(135deg, #7c3aed 0%, #6d28d9 100%); /* Violet 600 to 700 */
  color: white;
  border: none;
  border-radius: 8px;
  padding: 1rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  margin-top: 0.5rem;
  transition: all 0.3s ease;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 52px;
  font-family: inherit;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  box-shadow: 0 4px 14px 0 rgba(109, 40, 217, 0.4);
}

.submit-button.admin-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(109, 40, 217, 0.6);
  background: linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%);
}

.submit-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.loader {
  width: 22px;
  height: 22px;
  border: 3px solid rgba(255,255,255,0.2);
  border-radius: 50%;
  border-top-color: #fff;
  animation: spin 0.8s linear infinite;
}

.user-link-wrapper {
  margin-top: 2.5rem;
  text-align: center;
}

.user-link {
  background: transparent;
  border: none;
  color: #64748b; /* Slate 500 */
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: color 0.2s ease;
  font-family: inherit;
  padding: 0.5rem 1rem;
  border-radius: 4px;
}

.user-link:hover {
  color: #e2e8f0; /* Slate 200 */
  background: rgba(255, 255, 255, 0.05);
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
