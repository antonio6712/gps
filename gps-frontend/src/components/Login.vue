<template>
  <div class="login-container">
    <div class="login-card">
      <h2>🚗 GPS Tracker - Login</h2>
      
      <form @submit.prevent="handleLogin">
        <div class="input-group">
          <label for="username">Usuario o Email</label>
          <input 
            v-model="username" 
            type="text" 
            id="username" 
            placeholder="usuario o email@ejemplo.com"
            required
            :disabled="loading"
          >
        </div>
        
        <div class="input-group">
          <label for="password">Contraseña</label>
          <input 
            v-model="password" 
            type="password" 
            id="password" 
            placeholder="••••••••"
            required
            :disabled="loading"
          >
        </div>
        
        <div class="button-group">
          <button type="submit" class="btn-login" :disabled="loading">
            {{ loading ? 'Cargando...' : 'Iniciar Sesión' }}
          </button>
          <button type="button" @click="showRegister = true" class="btn-register" :disabled="loading">
            Registrarse
          </button>
        </div>
        
        <div v-if="error" class="error-message">
          {{ error }}
        </div>
      </form>
      
      <!-- Modal de Registro con email -->
      <div v-if="showRegister" class="modal-overlay">
        <div class="modal-content">
          <h3>Registrar Nuevo Usuario</h3>
          
          <form @submit.prevent="handleRegister">
            <div class="input-group">
              <label for="new-username">Usuario *</label>
              <input 
                v-model="newUsername" 
                type="text" 
                id="new-username" 
                placeholder="mínimo 3 caracteres"
                required
              >
            </div>
            
            <div class="input-group">
              <label for="new-email">Email *</label>
              <input 
                v-model="newEmail" 
                type="email" 
                id="new-email" 
                placeholder="tu@email.com"
                required
              >
            </div>
            
            <div class="input-group">
              <label for="new-password">Contraseña *</label>
              <input 
                v-model="newPassword" 
                type="password" 
                id="new-password" 
                placeholder="mínimo 4 caracteres"
                required
              >
            </div>
            
            <div class="input-group">
              <label for="confirm-password">Confirmar Contraseña *</label>
              <input 
                v-model="confirmPassword" 
                type="password" 
                id="confirm-password" 
                placeholder="repite la contraseña"
                required
              >
            </div>
            
            <div class="button-group">
              <button type="submit" class="btn-register" :disabled="loading">
                {{ loading ? 'Registrando...' : 'Registrarse' }}
              </button>
              <button type="button" @click="showRegister = false" class="btn-cancel">
                Cancelar
              </button>
            </div>
            
            <div v-if="registerError" class="error-message">
              {{ registerError }}
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LoginPage',
  data() {
    return {
      // Login
      username: '',
      password: '',
      
      // Register
      newUsername: '',
      newEmail: '',
      newPassword: '',
      confirmPassword: '',
      
      loading: false,
      error: '',
      registerError: '',
      showRegister: false
    };
  },
  methods: {
    async handleLogin() {
      this.loading = true;
      this.error = '';
      
      try {
        // const API_BASE_URL = 'http://localhost:3000';
              const API_BASE_URL = 'gpsbackend-production.up.railway.app';

        
        const response = await fetch(`${API_BASE_URL}/api/login`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            username: this.username,
            password: this.password
          })
        });
        
        const data = await response.json();
        
        if (data.success) {
          localStorage.setItem('gps_user', JSON.stringify(data.user));
          this.$emit('login-success', data.user);
          
          // Redirigir según rol
          if (data.user.role === 'admin') {
            this.$router.push('/admin');
          } else {
            this.$router.push('/tracker');
          }
        } else {
          this.error = data.error || 'Error al iniciar sesión';
        }
      } catch (err) {
        this.error = 'Error de conexión con el servidor';
        console.error('Login error:', err);
      } finally {
        this.loading = false;
      }
    },
    
    async handleRegister() {
      // Validaciones básicas
      if (this.newPassword !== this.confirmPassword) {
        this.registerError = 'Las contraseñas no coinciden';
        return;
      }
      
      if (this.newUsername.length < 3) {
        this.registerError = 'El usuario debe tener al menos 3 caracteres';
        return;
      }
      
      if (this.newPassword.length < 4) {
        this.registerError = 'La contraseña debe tener al menos 4 caracteres';
        return;
      }
      
      // Validar email básico
      if (!this.newEmail.includes('@') || !this.newEmail.includes('.')) {
        this.registerError = 'Email inválido';
        return;
      }
      
      this.loading = true;
      this.registerError = '';
      
      try {
        // const API_BASE_URL = 'http://localhost:3000';
              const API_BASE_URL = 'gpsbackend-production.up.railway.app';

        
        const response = await fetch(`${API_BASE_URL}/api/register`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            username: this.newUsername,
            email: this.newEmail,
            password: this.newPassword,
            role: 'user'
          })
        });
        
        const data = await response.json();
        
        if (data.success) {
          alert('✅ Usuario registrado exitosamente. Ahora puedes iniciar sesión.');
          this.showRegister = false;
          this.resetRegisterForm();
        } else {
          this.registerError = data.error || 'Error al registrar usuario';
        }
      } catch (err) {
        console.error('Register error:', err);
        this.registerError = 'Error de conexión con el servidor';
      } finally {
        this.loading = false;
      }
    },
    
    resetRegisterForm() {
      this.newUsername = '';
      this.newEmail = '';
      this.newPassword = '';
      this.confirmPassword = '';
      this.error = '';
    }
  },
  mounted() {
    // Recuperar sesión si existe
    const savedUser = localStorage.getItem('gps_user');
    if (savedUser) {
      try {
        const user = JSON.parse(savedUser);
        this.username = user.username;
      } catch (e) {
        console.error('Error recuperando sesión:', e);
      }
    }
  }
};
</script>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.login-card {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  width: 100%;
  max-width: 400px;
}

.login-card h2 {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #333;
}

.input-group {
  margin-bottom: 1rem;
}

.input-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #555;
}

.input-group input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.input-group input:focus {
  outline: none;
  border-color: #667eea;
}

.button-group {
  display: flex;
  gap: 10px;
  margin-top: 1.5rem;
}

.btn-login, .btn-register, .btn-cancel {
  flex: 1;
  padding: 0.75rem;
  border: none;
  border-radius: 5px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-login {
  background: #667eea;
  color: white;
}

.btn-login:hover:not(:disabled) {
  background: #5a6fd8;
}

.btn-login:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-register {
  background: #764ba2;
  color: white;
}

.btn-register:hover:not(:disabled) {
  background: #6a4190;
}

.btn-cancel {
  background: #6c757d;
  color: white;
}

.btn-cancel:hover {
  background: #5a6268;
}

.error-message {
  margin-top: 1rem;
  padding: 0.75rem;
  background: #f8d7da;
  color: #721c24;
  border-radius: 5px;
  text-align: center;
  font-size: 0.9rem;
}

/* Modal de registro */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  width: 90%;
  max-width: 400px;
  max-height: 90vh;
  overflow-y: auto;
}

.modal-content h3 {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #333;
}

/* Indicador de campo requerido */
.input-group label::after {
  content: " *";
  color: #dc3545;
}
</style>