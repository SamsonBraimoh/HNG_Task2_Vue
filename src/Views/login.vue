<template>
    <div class="auth">
      <h2>Login</h2>
      <input v-model="username" placeholder="Username" />
      <input v-model="password" type="password" placeholder="Password" />
      <button @click="login">Login</button>
      <p @click="$router.push('/signup')">No account? Sign Up</p>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  
  const username = ref('')
  const password = ref('')
  
  function login() {
    const users = JSON.parse(localStorage.getItem('users')) || []
    const user = users.find(
      u => u.username === username.value && u.password === password.value
    )
    if (!user) {
      alert('Invalid credentials')
      return
    }
    localStorage.setItem('currentUser', JSON.stringify(user))
    window.location.href = '/dashboard'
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
  