<template>
    <div class="auth">
      <h2>Sign Up</h2>
      <input v-model="username" placeholder="Username" />
      <input v-model="password" type="password" placeholder="Password" />
      <button @click="signup">Sign Up</button>
      <p @click="$router.push('/login')">Already have an account? Login</p>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  
  const username = ref('')
  const password = ref('')
  
  function signup() {
    const users = JSON.parse(localStorage.getItem('users')) || []
    if (users.find(u => u.username === username.value)) {
      alert('User already exists!')
      return
    }
    users.push({ username: username.value, password: password.value })
    localStorage.setItem('users', JSON.stringify(users))
    alert('Signup successful!')
    window.location.href = '/login'
  }
  </script>
  
  <style scoped>
  .auth {
    max-width: 300px;
    margin: 100px auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  </style>