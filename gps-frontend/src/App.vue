<template>
  <div id="app">
    <!-- Mostrar Login si no hay usuario autenticado -->
    <LoginPage v-if="!currentUser" @login-success="handleLoginSuccess" />
    
    <!-- Mostrar aplicación principal si hay usuario autenticado -->
    <div v-else>
      <header class="app-header">
        <div class="header-content">
          <h1>🚗 GPS Tracker - {{ currentUser.username }} ({{ currentUser.role }})</h1>
          <div class="user-controls">
            <button @click="logout" class="btn-logout">
              Cerrar Sesión
            </button>
          </div>
        </div>
      </header>
      
      <main>
        <!-- Usuario normal ve solo su mapa -->
        <UserMap v-if="currentUser.role === 'user'" :userId="currentUser.username" />
        
        <!-- Admin ve el panel de administración -->
        <AdminPanel v-else-if="currentUser.role === 'admin'" />
      </main>
    </div>
  </div>
</template>

<script>
import LoginPage from './components/Login.vue'
// IMPORTANTE: Renombra tu GpsMap.vue a UserMap.vue o cambia la importación
import GpsMap from './components/GpsMap.vue'  // O import UserMap from './components/UserMap.vue'
import AdminPanel from './components/AdminPanel.vue'

export default {
  name: 'App',
  components: {
    LoginPage,
    UserMap: GpsMap,  // Usamos GpsMap como UserMap
    AdminPanel
  },
  data() {
    return {
      currentUser: null
    }
  },
  mounted() {
    // Verificar si hay usuario en localStorage al cargar
    const savedUser = localStorage.getItem('gps_user');
    if (savedUser) {
      this.currentUser = JSON.parse(savedUser);
      console.log('Usuario cargado desde localStorage:', this.currentUser);
    }
  },
  methods: {
    handleLoginSuccess(user) {
      console.log('Login exitoso:', user);
      this.currentUser = user;
      
      // Guardar en localStorage
      localStorage.setItem('gps_user', JSON.stringify(user));
      
      // Notificar servidor que el usuario se conectó
      this.notifyUserConnection();
    },
    
    logout() {
      console.log('Cerrando sesión de:', this.currentUser.username);
      
      // Notificar servidor que el usuario se desconectó
      this.notifyUserDisconnection();
      
      // Limpiar localStorage
      localStorage.removeItem('gps_user');
      this.currentUser = null;
    },
    
    notifyUserConnection() {
      // Podrías enviar una notificación al servidor
      console.log('Usuario conectado:', this.currentUser.username);
    },
    
    notifyUserDisconnection() {
      // Podrías enviar una notificación al servidor
      console.log('Usuario desconectado:', this.currentUser?.username);
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #f8f9fa;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Header estilos */
.app-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 1rem 0;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.app-header h1 {
  font-size: 1.5rem;
  margin: 0;
}

.user-controls {
  display: flex;
  align-items: center;
}

.btn-logout {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.3);
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
}

.btn-logout:hover {
  background: rgba(255, 255, 255, 0.3);
}

main {
  flex: 1;
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
  padding: 0;
}

/* Responsive */
@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }
  
  .app-header h1 {
    font-size: 1.25rem;
  }
}
</style>