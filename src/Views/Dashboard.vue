<template>
    <div class="dashboard">
      <div class="header">
        <h2>{{ currentUser?.username }}'s Tickets</h2>
        <div>
          <button @click="logout">Logout</button>
          <button @click="showForm = true">+ New Ticket</button>
        </div>
      </div>
  
      <div v-if="showForm" class="form">
        <input v-model="newTicket.title" placeholder="Ticket Title" />
        <textarea v-model="newTicket.description" placeholder="Description"></textarea>
        <select v-model="newTicket.status">
          <option>Open</option>
          <option>In Progress</option>
          <option>Closed</option>
        </select>
        <button @click="saveTicket">Save</button>
      </div>
  
      <div class="tickets">
        <div
          v-for="(t, i) in tickets"
          :key="i"
          class="ticket"
          :style="statusColor(t.status)"
        >
          <h3>{{ t.title }}</h3>
          <p>{{ t.description }}</p>
          <small>{{ t.status }}</small>
          <div class="actions">
            <button @click="editTicket(i)">Edit</button>
            <button @click="deleteTicket(i)">Delete</button>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted } from 'vue'
  
  const tickets = ref([])
  const newTicket = ref({ title: '', description: '', status: 'Open' })
  const showForm = ref(false)
  const currentUser = ref(null)
  let editIndex = ref(null)
  
  onMounted(() => {
    const storedUser = JSON.parse(localStorage.getItem('currentUser'))
    if (!storedUser) window.location.href = '/login'
    currentUser.value = storedUser
  
    tickets.value = JSON.parse(localStorage.getItem('tickets')) || []
  })
  
  function saveTicket() {
    if (editIndex.value !== null) {
      tickets.value[editIndex.value] = { ...newTicket.value }
      editIndex.value = null
    } else {
      tickets.value.push({ ...newTicket.value })
    }
    localStorage.setItem('tickets', JSON.stringify(tickets.value))
    resetForm()
  }
  
  function editTicket(i) {
    newTicket.value = { ...tickets.value[i] }
    showForm.value = true
    editIndex.value = i
  }
  
  function deleteTicket(i) {
    tickets.value.splice(i, 1)
    localStorage.setItem('tickets', JSON.stringify(tickets.value))
  }
  
  function resetForm() {
    newTicket.value = { title: '', description: '', status: 'Open' }
    showForm.value = false
  }
  
  function logout() {
    localStorage.removeItem('currentUser')
    window.location.href = '/login'
  }
  
  function statusColor(status) {
    if (status === 'Open') return { backgroundColor: 'lightgreen' }
    if (status === 'In Progress') return { backgroundColor: 'khaki' }
    return { backgroundColor: '#ccc' }
  }
  </script>
  
  <style scoped>
  .dashboard {
    padding: 20px;
  }
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .tickets {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 15px;
    margin-top: 20px;
  }
  .ticket {
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 0 5px #ccc;
  }
  .form {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin: 15px 0;
  }
  .actions {
    display: flex;
    justify-content: space-between;
    margin-top: 10px;
  }
  </style>