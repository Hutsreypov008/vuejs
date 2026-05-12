<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'

type User = {
  id?: number | string
  _id?: number | string
  name?: string
  email?: string
  phone?: string
  [key: string]: unknown
}

const API_URL = 'http://localhost:3000/api/users'

const users = ref<User[]>([])
const selectedUser = ref<User | null>(null)
const loading = ref(false)
const saving = ref(false)
const deletingId = ref<string | number | null>(null)
const errorMessage = ref('')
const successMessage = ref('')

const form = reactive({
  name: '',
  email: '',
  phone: '',
})

const isEditing = computed(() => Boolean(getUserId(selectedUser.value)))

function getUserId(user: User | null) {
  return user?.id ?? user?._id ?? null
}

function resetForm() {
  selectedUser.value = null
  form.name = ''
  form.email = ''
  form.phone = ''
  clearMessages()
}

function clearMessages() {
  errorMessage.value = ''
  successMessage.value = ''
}

function fillForm(user: User) {
  selectedUser.value = user
  form.name = String(user.name ?? '')
  form.email = String(user.email ?? '')
  form.phone = String(user.phone ?? '')
  clearMessages()
}

async function request<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, {
    headers: {
      'Content-Type': 'application/json',
      ...options?.headers,
    },
    ...options,
  })

  if (!response.ok) {
    const detail = await response.text()
    throw new Error(detail || `Request failed with status ${response.status}`)
  }

  if (response.status === 204) {
    return null as T
  }

  return response.json()
}

async function loadUsers() {
  loading.value = true
  clearMessages()

  try {
    users.value = await request<User[]>(API_URL)
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Could not load users.'
  } finally {
    loading.value = false
  }
}

async function loadUser(user: User) {
  const id = getUserId(user)

  if (!id) {
    fillForm(user)
    return
  }

  loading.value = true
  clearMessages()

  try {
    const freshUser = await request<User>(`${API_URL}/${id}`)
    fillForm(freshUser)
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Could not load this user.'
  } finally {
    loading.value = false
  }
}

async function saveUser() {
  const payload = {
    name: form.name.trim(),
    email: form.email.trim(),
    phone: form.phone.trim(),
  }

  if (!payload.name || !payload.email) {
    errorMessage.value = 'Name and email are required.'
    successMessage.value = ''
    return
  }

  saving.value = true
  clearMessages()

  try {
    const id = getUserId(selectedUser.value)

    if (id) {
      await request<User>(`${API_URL}/${id}`, {
        method: 'PUT',
        body: JSON.stringify(payload),
      })
      successMessage.value = 'User updated.'
    } else {
      await request<User>(API_URL, {
        method: 'POST',
        body: JSON.stringify(payload),
      })
      successMessage.value = 'User created.'
    }

    resetForm()
    await loadUsers()
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Could not save user.'
  } finally {
    saving.value = false
  }
}

async function deleteUser(user: User) {
  const id = getUserId(user)

  if (!id) {
    errorMessage.value = 'This user does not have an id.'
    successMessage.value = ''
    return
  }

  deletingId.value = id
  clearMessages()

  try {
    await request(`${API_URL}/${id}`, {
      method: 'DELETE',
    })

    if (getUserId(selectedUser.value) === id) {
      resetForm()
    }

    successMessage.value = 'User deleted.'
    await loadUsers()
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Could not delete user.'
  } finally {
    deletingId.value = null
  }
}

onMounted(loadUsers)
</script>

<template>
  <main class="users-page">
    <section class="toolbar">
      <div>
        <p class="eyebrow">Users API</p>
        <h1>User Manager</h1>
      </div>

      <button class="secondary-button" type="button" :disabled="loading" @click="loadUsers">
        {{ loading ? 'Loading...' : 'Refresh' }}
      </button>
    </section>

    <p v-if="errorMessage" class="message error">{{ errorMessage }}</p>
    <p v-if="successMessage" class="message success">{{ successMessage }}</p>

    <section class="content-grid">
      <form class="panel user-form" @submit.prevent="saveUser">
        <div class="panel-heading">
          <h2>{{ isEditing ? 'Edit user' : 'Create user' }}</h2>
          <button v-if="isEditing" class="text-button" type="button" @click="resetForm">Cancel</button>
        </div>

        <label>
          Name
          <input v-model="form.name" type="text" placeholder="Jane Doe" autocomplete="name" />
        </label>

        <label>
          Email
          <input v-model="form.email" type="email" placeholder="jane@example.com" autocomplete="email" />
        </label>

        <label>
          Phone
          <input v-model="form.phone" type="tel" placeholder="+855 12 345 678" autocomplete="tel" />
        </label>

        <button class="primary-button" type="submit" :disabled="saving">
          {{ saving ? 'Saving...' : isEditing ? 'Update user' : 'Create user' }}
        </button>
      </form>

      <section class="panel">
        <div class="panel-heading">
          <h2>All users</h2>
          <span>{{ users.length }} total</span>
        </div>

        <p v-if="loading && users.length === 0" class="empty-state">Loading users...</p>
        <p v-else-if="users.length === 0" class="empty-state">No users found.</p>

        <ul v-else class="user-list">
          <li v-for="user in users" :key="String(getUserId(user) ?? user.email ?? user.name)">
            <button class="user-summary" type="button" @click="loadUser(user)">
              <strong>{{ user.name || 'Unnamed user' }}</strong>
              <span>{{ user.email || 'No email' }}</span>
            </button>

            <button
              class="danger-button"
              type="button"
              :disabled="deletingId === getUserId(user)"
              @click="deleteUser(user)"
            >
              {{ deletingId === getUserId(user) ? 'Deleting...' : 'Delete' }}
            </button>
          </li>
        </ul>
      </section>
    </section>
  </main>
</template>
