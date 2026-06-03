<script setup>
import { ref, onMounted } from 'vue'
const API = 'http://localhost:4000/api/items'
const items = ref([])
const form = ref({ name: '', description: '', price: '' })
const editId = ref(null)

async function load() {
  items.value = await fetch(API).then(r => r.json())
}

async function save() {
  if (editId.value) {
    await fetch(`${API}/${editId.value}`, {
      method: 'PUT', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value) })
      editId.value = null
  } else {
    await fetch(API, { 
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value) 
    })
  }
  form.value = { name: '', description: '', price: '' }; 
  load()
}

function startEdit(item) {
  editId.value = item.id 
  // Isinama ang item.price sa pag-edit
  form.value = { name: item.name, description: item.description, price: item.price }
}

async function remove(id) {
  await fetch(`${API}/${id}, { method: 'DELETE' }`); 
  load()
}

onMounted(load)
</script>

<template>
  <div class="app-container">
    <main class="crud-card">
      <h1 class="title">✨ Item Manager</h1>
      
      <!-- Input Form -->
      <form @submit.prevent="save" class="item-form">
        <div class="input-group">
          <input v-model="form.name" placeholder="Item Name" required />
          <!-- 1) Idinagdag ang input para sa price -->
          <input v-model="form.price" type="number" placeholder="Price (₱)" required />
        </div>
        <textarea v-model="form.description" placeholder="Description"></textarea>
        <button type="submit" class="btn btn-submit">
          {{ editId ? '🔄 Update Item' : '➕ Add Item' }}
        </button>
      </form>

      <!-- Items List -->
      <div class="list-section">
        <h2>Stock List</h2>
        <ul class="item-list">
          <li v-for="item in items" :key="item.id" class="item-card">
            <div class="item-info">
              <div class="item-header">
                <strong class="item-name">{{ item.name }}</strong>
                <!-- Ipinapakita ang price -->
                <span class="item-price">₱{{ item.price }}</span>
              </div>
              <p class="item-desc" v-if="item.description">{{ item.description }}</p>
            </div>
            <div class="item-actions">
              <button @click="startEdit(item)" class="btn btn-edit">Edit</button>
              <button @click="remove(item.id)" class="btn btn-delete">Delete</button>
            </div>
          </li>
        </ul>
      </div>
    </main>
  </div>
</template>

<!-- 2) Add Your Own Style (Custom Minimalist Theme) -->
<style scoped>
.app-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  font-family: 'Segoe UI', Roboto, sans-serif;
  padding: 20px;
}

.crud-card {
  background: #ffffff;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 500px;
}

.title {
  text-align: center;
  color: #333;
  margin-bottom: 25px;
}

.item-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 30px;
}

.input-group {
  display: flex;
  gap: 10px;
}

.input-group input:first-child { flex: 2; }
.input-group input:last-child { flex: 1; }

input, textarea {
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  transition: all 0.3s;
}

input:focus, textarea:focus {
  border-color: #4a90e2;
  outline: none;
  box-shadow: 0 0 0 3px rgba(74,144,226,0.1);
}

textarea { resize: vertical; min-height: 60px; }

.btn {
  padding: 10px 16px;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
}

.btn:active { transform: scale(0.98); }

.btn-submit {
  background: #4a90e2;
  color: white;
  font-size: 16px;
}
.btn-submit:hover { background: #357abd; }

.list-section h2 {
  font-size: 18px;
  color: #555;
  border-bottom: 2px solid #eee;
  padding-bottom: 8px;
  margin-bottom: 15px;
}

.item-list { list-style: none; padding: 0; margin: 0; display: flex; flex-direction: column; gap: 10px; }

.item-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f9f9f9;
  padding: 15px;
  border-radius: 10px;
  border: 1px solid #eee;
}

.item-info { flex: 1; display: flex; flex-direction: column; gap: 4px; }
.item-header { display: flex; align-items: center; gap: 10px; }
.item-name { color: #333; font-size: 16px; }
.item-price { background: #e2f0d9; color: #385723; padding: 2px 8px; border-radius: 20px; font-size: 12px; font-weight: bold; }
.item-desc { color: #666; font-size: 13px; margin: 0; }

.item-actions { display: flex; gap: 6px; }

.btn-edit { background: #f0f0f0; color: #555; font-size: 13px; }
.btn-edit:hover { background: #e0e0e0; }

.btn-delete { background: #ffebee; color: #c62828; font-size: 13px; }
.btn-delete:hover { background: #ffcdd2; }
</style>