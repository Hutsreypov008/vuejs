<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'

type User = {
  id?: number | string
  _id?: number | string
  name?: string
  email?: string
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
})

const isEditing = computed(() => Boolean(getUserId(selectedUser.value)))

function getUserId(user: User | null) {
  return user?.id ?? user?._id ?? null
}

function resetForm() {
  selectedUser.value = null
  form.name = ''
  form.email = ''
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
  clearMessages()
}

function normalizeUsers(data: unknown): User[] {
  if (Array.isArray(data)) {
    return data
  }

  if (data && typeof data === 'object' && 'users' in data && Array.isArray(data.users)) {
    return data.users
  }

  return []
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

async function getUsers() {
  loading.value = true
  clearMessages()

  try {
    const res = await fetch(API_URL)

    if (!res.ok) {
      const detail = await res.text()
      throw new Error(detail || `Request failed with status ${res.status}`)
    }

    const data = await res.json()

    console.log(data)
    users.value = normalizeUsers(data)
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

async function createUser(payload: { name: string; email: string }) {
  const res = await fetch(API_URL, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(payload),
  })

  if (!res.ok) {
    const detail = await res.text()
    throw new Error(detail || `Request failed with status ${res.status}`)
  }

  const data = await res.json()
  console.log(data)

  return data
}

async function updateUser(id: string | number, payload: { name: string; email: string }) {
  const res = await fetch(`${API_URL}/${id}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(payload),
  })

  if (!res.ok) {
    const detail = await res.text()
    throw new Error(detail || `Request failed with status ${res.status}`)
  }

  const data = await res.json()
  console.log(data)

  return data
}

async function saveUser() {
  const payload = {
    name: form.name.trim(),
    email: form.email.trim(),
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
      await updateUser(id, payload)
      successMessage.value = 'User updated.'
    } else {
      await createUser(payload)
      successMessage.value = 'User created.'
    }

    resetForm()
    await getUsers()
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
    await getUsers()
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Could not delete user.'
  } finally {
    deletingId.value = null
  }
}

onMounted(getUsers)
</script>

<template>
  <main class="users-page">
    <section class="toolbar">
      <div>
        <p class="eyebrow">Users API</p>
        <h1>User Manager</h1>
      </div>

      <button class="secondary-button" type="button" :disabled="loading" @click="getUsers">
        {{ loading ? 'Loading...' : 'Refresh' }}
      </button>
    </section>

    <p v-if="errorMessage" class="message error">{{ errorMessage }}</p>
    <p v-if="successMessage" class="message success">{{ successMessage }}</p>

    <section class="panel">
      <form class="table-form" @submit.prevent="saveUser">
        <div class="panel-heading">
          <h2>{{ isEditing ? 'Update user' : 'Create user' }}</h2>
          <span>{{ users.length }} total</span>
        </div>

        <div class="form-row">
          <label>
            Name
            <input v-model="form.name" type="text" placeholder="Jane Doe" autocomplete="name" />
          </label>

          <label>
            Email
            <input v-model="form.email" type="email" placeholder="jane@example.com" autocomplete="email" />
          </label>

          <div class="form-actions">
            <button class="primary-button" type="submit" :disabled="saving">
              {{ saving ? 'Saving...' : isEditing ? 'Update' : 'Create' }}
            </button>
            <button v-if="isEditing" class="secondary-button" type="button" @click="resetForm">
              Cancel
            </button>
          </div>
        </div>
      </form>

      <div class="table-wrap">
        <table class="users-table">
          <thead>
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Email</th>
              <th>Action</th>
            </tr>
          </thead>

          <tbody>
            <tr v-if="loading && users.length === 0">
              <td class="empty-row" colspan="4">Loading users...</td>
            </tr>

            <tr v-else-if="users.length === 0">
              <td class="empty-row" colspan="4">No users found.</td>
            </tr>

            <template v-else>
              <tr v-for="user in users" :key="String(getUserId(user) ?? user.email ?? user.name)">
                <td>{{ getUserId(user) ?? '-' }}</td>
                <td>{{ user.name || 'Unnamed user' }}</td>
                <td>{{ user.email || 'No email' }}</td>
                <td>
                  <div class="row-actions">
                    <button class="secondary-button" type="button" @click="loadUser(user)">Edit</button>
                    <button
                      class="danger-button"
                      type="button"
                      :disabled="deletingId === getUserId(user)"
                      @click="deleteUser(user)"
                    >
                      {{ deletingId === getUserId(user) ? 'Deleting...' : 'Delete' }}
                    </button>
                  </div>
                </td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>
    </section>
  </main>
</template>
