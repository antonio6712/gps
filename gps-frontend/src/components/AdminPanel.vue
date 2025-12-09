<template>
  <div class="admin-panel">
    <div class="admin-header">
      <h2>👨‍💼 Panel de Administrador - GPS Tracker</h2>
      <div class="admin-stats">
        <span class="stat">Usuarios totales: {{ users.length }}</span>
        <span class="stat">Activos: {{ activeUsersCount }}</span>
        <span class="stat">Rutas: {{ Object.keys(userRoutes).length }}</span>
        <button @click="refreshUsers" class="btn-refresh">🔄 Actualizar</button>
      </div>
    </div>

    <div class="admin-content">
      <!-- Lista de usuarios -->
      <div class="users-list">
        <h3>📱 Dispositivos Conectados</h3>

        <div class="search-box">
          <input v-model="searchTerm" placeholder="Buscar usuario o nombre..." class="search-input">
          <div class="filter-buttons">
            <button @click="filterStatus = 'all'" :class="{ active: filterStatus === 'all' }" class="filter-btn">
              Todos
            </button>
            <button @click="filterStatus = 'online'" :class="{ active: filterStatus === 'online' }" class="filter-btn">
              En Línea
            </button>
          </div>
        </div>

        <div class="users-container">
          <div v-for="user in filteredUsers" :key="user.userId" class="user-card" :class="{
            active: selectedUser === user.userId,
            online: isUserOnline(user.lastSeen),
            'has-route': userRoutes[user.userId]
          }" @click="selectUser(user.userId)">
            <div class="user-details">
              <div class="user-main-info">
                <span class="user-name">{{ user.username || user.userId }}</span>
                <span class="user-email" v-if="user.email && user.email !== 'Sin email'">{{ user.email }}</span>
              </div>
              <div class="user-header">
                <span class="user-icon">📱</span>
                <span class="user-id">ID: {{ user.userId }}</span>
                <span class="user-status" :class="getStatusClass(user.lastSeen)">●</span>
                <span v-if="userRoutes[user.userId]" class="route-indicator"
                  :style="{ backgroundColor: getUserColor(user.userId) }"></span>
              </div>
            </div>

            <div class="user-info">
              <div class="user-location" v-if="user.latitude && user.longitude">
                📍 {{ user.latitude?.toFixed(6) || 'N/A' }}, {{ user.longitude?.toFixed(6) || 'N/A' }}
              </div>
              <div class="user-location" v-else>
                📍 Coordenadas no disponibles
              </div>
              <div class="user-meta">
                <span class="meta-item">📍 {{ user.locationCount }} ubicaciones</span>
                <span class="meta-item">🕒 {{ formatTimeAgo(user.lastSeen) }}</span>
                <span class="meta-item" :class="{
                  'role-admin': user.role === 'admin',
                  'role-user': user.role === 'user'
                }">
                  👤 {{ user.role === 'admin' ? 'Admin' : 'Usuario' }}
                </span>
              </div>
            </div>

            <div class="user-actions">
              <button @click.stop="viewUserDetails(user)" class="btn-action">
                📊 Detalles
              </button>
              <button @click.stop="toggleUserRoute(user.userId)" class="btn-action"
                :class="{ active: userRoutes[user.userId] }">
                {{ userRoutes[user.userId] ? '🗑️ Ocultar' : '🟦 Mostrar' }} Ruta
              </button>
            </div>
          </div>

          <div v-if="filteredUsers.length === 0" class="no-users">
            <p>👀 No hay usuarios conectados</p>
            <p class="hint">Los usuarios aparecerán aquí cuando se conecten</p>
          </div>
        </div>
      </div>

      <!-- Mapa de administrador -->
      <div class="admin-map">
        <div class="map-controls">
          <button @click="showAllUsers" class="btn-control">
            🗺️ Ver Todos
          </button>
          <button @click="centerOnSelected" class="btn-control" :disabled="!selectedUser">
            🎯 Centrar
          </button>
          <button @click="clearSelection" class="btn-control">
            ❌ Limpiar
          </button>
          <button @click="toggleAllRoutes" class="btn-control" :class="{ active: showAllRoutes }">
            {{ showAllRoutes ? '🗑️ Ocultar' : '🟦 Mostrar' }} Rutas
          </button>
          <button @click="clearAllRoutes" class="btn-control">
            🧹 Limpiar Rutas
          </button>
        </div>

        <div class="map-wrapper">
          <div id="admin-map" ref="adminMapElement"></div>
        </div>

        <div class="map-info" v-if="selectedUser">
          <h4>Usuario seleccionado: {{ getSelectedUserInfo.username || selectedUser }}</h4>
          <div class="selected-user-info">
            <span><strong>Nombre:</strong> {{ getSelectedUserInfo.username || 'N/A' }}</span>
            <span><strong>Email:</strong> {{ getSelectedUserInfo.email || 'N/A' }}</span>
            <span><strong>Rol:</strong> {{ getSelectedUserInfo.role === 'admin' ? 'Administrador' : 'Usuario' }}</span>
            <span><strong>Última actualización:</strong> {{ getSelectedUserInfo.lastSeenFormatted }}</span>
            <span><strong>Total ubicaciones:</strong> {{ getSelectedUserInfo.locationCount }}</span>
            <span><strong>Primera conexión:</strong> {{ getSelectedUserInfo.firstSeenFormatted }}</span>
            <span><strong>Ruta visible:</strong> {{ userRoutes[selectedUser] ? '✅ Sí' : '❌ No' }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';
import io from 'socket.io-client';

// Fix para los iconos de Leaflet
delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({
  iconRetinaUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon-2x.png',
  iconUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon.png',
  shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-shadow.png',
});

export default {
  name: 'AdminPanel',
  data() {
    return {
      users: [],
      userMarkers: {},
      userRoutes: {},
      routeLayers: {},
      adminMap: null,
      selectedUser: null,
      searchTerm: '',
      filterStatus: 'all',
      socket: null,
      lastUpdate: new Date().toLocaleTimeString(),
      userColors: {},
      updateInterval: null,
    };
  },
  computed: {
    filteredUsers() {
      let filtered = this.users;

      // FILTRAR USUARIOS CON DATOS VÁLIDOS
      filtered = filtered.filter(user =>
        user &&
        typeof user.latitude === 'number' &&
        typeof user.longitude === 'number' &&
        !isNaN(user.latitude) &&
        !isNaN(user.longitude)
      );

      if (this.searchTerm) {
        const searchTerm = this.searchTerm.toLowerCase();
        filtered = filtered.filter(user => {
          // Buscar en username, email y userId
          return (
            (user.username && user.username.toLowerCase().includes(searchTerm)) ||
            (user.email && user.email.toLowerCase().includes(searchTerm)) ||
            user.userId.toLowerCase().includes(searchTerm)
          );
        });
      }

      if (this.filterStatus === 'online') {
        filtered = filtered.filter(user => this.isUserOnline(user.lastSeen));
      }

      return filtered;
    },

    activeUsersCount() {
      return this.users.filter(user => this.isUserOnline(user.lastSeen)).length;
    },

    getSelectedUserInfo() {
      const user = this.users.find(u => u.userId === this.selectedUser);
      if (!user) return {};
      
      return {
        username: user.username || user.userId,
        email: user.email || 'Sin email',
        role: user.role || 'user',
        lastSeenFormatted: this.formatTimeAgo(user.lastSeen),
        locationCount: user.locationCount || 0,
        firstSeenFormatted: this.formatTimeAgo(user.firstSeen)
      };
    },

    showAllRoutes() {
      const visibleRoutes = Object.keys(this.userRoutes).filter(userId =>
        this.userRoutes[userId] === true
      );
      return visibleRoutes.length > 0;
    }
  },
  mounted() {
    this.initAdminMap();
    this.initSocket();
    this.loadUsers();

    this.updateInterval = setInterval(() => {
      this.loadUsers();
    }, 10000);
  },
  methods: {
    initAdminMap() {
      this.$nextTick(() => {
        if (!this.$refs.adminMapElement) {
          console.error('Elemento del mapa no encontrado');
          return;
        }

        try {
          this.adminMap = L.map(this.$refs.adminMapElement, {
            zoomControl: true,
            preferCanvas: true,
            zoomAnimation: false,
            fadeAnimation: false,
            markerZoomAnimation: false,
            transform3DLimit: 0
          }).setView([19.4326, -99.1332], 10);

          L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '© OpenStreetMap contributors'
          }).addTo(this.adminMap);

          console.log('🗺️ Mapa de administrador inicializado correctamente');

        } catch (error) {
          console.error('❌ Error inicializando mapa:', error);
        }
      });
    },

    initSocket() {
      // const API_BASE_URL = 'http://localhost:3000';
      const API_BASE_URL = 'gpsbackend-production.up.railway.app';



      this.socket = io(API_BASE_URL);

      this.socket.emit('join-admin-room');

      this.socket.on('adminLocationUpdate', (data) => {
        console.log('🔄 Actualización en tiempo real:', data.username || data.userId);
        this.updateUserLocation(data);
        this.handleRealTimeRouteUpdate(data);
        this.lastUpdate = new Date().toLocaleTimeString();
      });

      this.socket.on('locationUpdate', (data) => {
        this.updateUserLocation(data);
        this.handleRealTimeRouteUpdate(data);
        this.lastUpdate = new Date().toLocaleTimeString();
      });

      this.socket.on('connect', () => {
        console.log('✅ Conectado al servidor WebSocket');
      });
    },

    async loadUsers() {
      try {
        // const API_BASE_URL = 'http://localhost:3000';
              const API_BASE_URL = 'gpsbackend-production.up.railway.app';


        const response = await fetch(`${API_BASE_URL}/api/admin/users`);

        if (response.ok) {
          const users = await response.json();
          this.users = users;
          this.updateMapMarkers();
          this.lastUpdate = new Date().toLocaleTimeString();
          console.log(`👥 ${users.length} usuarios cargados`);
        }
      } catch (error) {
        console.error('Error cargando usuarios:', error);
      }
    },

    async loadUserHistory(userId) {
      try {
        // const API_BASE_URL = 'http://localhost:3000';
              const API_BASE_URL = 'gpsbackend-production.up.railway.app';


        const user = this.users.find(u => u.userId === userId);
        console.log(`📡 Solicitando historial para: ${user?.username || userId}`);

        const response = await fetch(`${API_BASE_URL}/api/admin/user/${userId}?limit=500`);

        if (response.ok) {
          const locations = await response.json();
          console.log(`📊 Historial recibido: ${locations.length} ubicaciones para ${user?.username || userId}`);

          if (locations.length > 0) {
            this.updateUserRoute(userId, locations);

            this.$nextTick(() => {
              setTimeout(() => {
                if (this.adminMap && locations.length > 0) {
                  try {
                    const validPoints = locations
                      .map(loc => [loc.latitude, loc.longitude])
                      .filter(point =>
                        point[0] !== null && point[1] !== null &&
                        !isNaN(point[0]) && !isNaN(point[1])
                      );

                    if (validPoints.length > 0) {
                      const routeBounds = L.latLngBounds(validPoints);
                      this.adminMap.setView(routeBounds.getCenter(), 13);
                    }
                  } catch (error) {
                    console.warn('⚠️ Error al centrar mapa:', error);
                  }
                }
              }, 200);
            });
          } else {
            console.warn(`⚠️ No hay ubicaciones para: ${user?.username || userId}`);
          }
        } else {
          console.error(`❌ Error en la respuesta: ${response.status}`);
        }
      } catch (error) {
        console.error('❌ Error cargando historial de usuario:', error);
      }
    },

    updateUserRoute(userId, locations) {
      if (this.userRoutes[userId] === false) {
        console.log(`⏸️ Ruta oculta para ${userId}`);
        return;
      }

      if (!locations || locations.length === 0) {
        console.warn(`⚠️ No hay ubicaciones para crear ruta: ${userId}`);
        return;
      }

      if (!this.adminMap) {
        console.error('❌ Mapa no inicializado');
        return;
      }

      if (this.routeLayers[userId]) {
        try {
          this.adminMap.removeLayer(this.routeLayers[userId]);
        } catch (error) {
          console.warn('⚠️ Error eliminando capa anterior:', error);
        }
        delete this.routeLayers[userId];
      }

      const sortedLocations = [...locations].sort((a, b) =>
        new Date(a.timestamp) - new Date(b.timestamp)
      );

      const routePoints = sortedLocations.map(loc => {
        if (typeof loc.latitude !== 'number' || typeof loc.longitude !== 'number' ||
          isNaN(loc.latitude) || isNaN(loc.longitude)) {
          return null;
        }
        return [loc.latitude, loc.longitude];
      }).filter(point => point !== null);

      if (routePoints.length >= 2) {
        try {
          const userColor = this.getUserColor(userId);
          const user = this.users.find(u => u.userId === userId);
          const userName = user?.username || userId;

          const routePolyline = L.polyline(routePoints, {
            color: userColor,
            weight: 6,
            opacity: 0.8,
            lineJoin: 'round',
            lineCap: 'round'
          }).addTo(this.adminMap);

          const startMarker = L.circleMarker(routePoints[0], {
            radius: 10,
            fillColor: '#4CAF50',
            color: '#ffffff',
            weight: 3,
            opacity: 1,
            fillOpacity: 0.9
          }).addTo(this.adminMap)
            .bindPopup(`
            <strong>${userName}</strong><br>
            <strong>INICIO de ruta</strong><br>
            ${new Date(sortedLocations[0].timestamp).toLocaleString()}
          `);

          const endMarker = L.circleMarker(routePoints[routePoints.length - 1], {
            radius: 10,
            fillColor: '#FF6B6B',
            color: '#ffffff',
            weight: 3,
            opacity: 1,
            fillOpacity: 0.9
          }).addTo(this.adminMap)
            .bindPopup(`
            <strong>${userName}</strong><br>
            <strong>FIN de ruta</strong><br>
            ${new Date(sortedLocations[sortedLocations.length - 1].timestamp).toLocaleString()}<br>
            <em>Total: ${routePoints.length} puntos</em>
          `);

          routePolyline.bindTooltip(`
          <strong>Ruta de ${userName}</strong><br>
          ${routePoints.length} puntos de ubicación
        `);

          this.routeLayers[userId] = L.layerGroup([routePolyline, startMarker, endMarker]);
          this.userRoutes[userId] = true;

          console.log(`🔄 Ruta creada para: ${userName} (${routePoints.length} puntos)`);

        } catch (error) {
          console.error('❌ Error creando ruta:', error);
        }
      } else {
        console.warn(`⚠️ No hay suficientes puntos válidos para la ruta: ${userId}`);
      }
    },

    toggleUserRoute(userId) {
      if (this.userRoutes[userId]) {
        this.hideUserRoute(userId);
      } else {
        this.loadUserHistory(userId);
      }
    },

    hideUserRoute(userId) {
      if (this.routeLayers[userId]) {
        try {
          this.adminMap.removeLayer(this.routeLayers[userId]);
        } catch (error) {
          console.warn('⚠️ Error eliminando capa de ruta:', error);
        }
        delete this.routeLayers[userId];
      }

      delete this.userRoutes[userId];
      this.$forceUpdate();
    },

    toggleAllRoutes() {
      if (Object.keys(this.userRoutes).length > 0) {
        this.clearAllRoutes();
      } else {
        this.users.forEach(user => {
          if (user.locationCount > 1 && !this.userRoutes[user.userId]) {
            this.loadUserHistory(user.userId);
          }
        });
      }
    },

    clearAllRoutes() {
      Object.keys(this.routeLayers).forEach(userId => {
        this.hideUserRoute(userId);
      });

      this.routeLayers = {};
      this.userRoutes = {};

      console.log('🧹 Todas las rutas han sido ocultadas');
    },

    updateUserLocation(locationData) {
      if (!locationData || !locationData.userId) {
        console.warn('📍 Datos de ubicación inválidos:', locationData);
        return;
      }

      const userName = locationData.username || locationData.userId;

      if (typeof locationData.latitude !== 'number' ||
        typeof locationData.longitude !== 'number' ||
        isNaN(locationData.latitude) ||
        isNaN(locationData.longitude) ||
        Math.abs(locationData.latitude) > 90 ||
        Math.abs(locationData.longitude) > 180) {
        console.warn('📍 Coordenadas inválidas para:', userName, locationData);
        return;
      }

      const userIndex = this.users.findIndex(user => user.userId === locationData.userId);

      if (userIndex !== -1) {
        this.users[userIndex] = {
          ...this.users[userIndex],
          username: locationData.username || this.users[userIndex].username,
          latitude: locationData.latitude,
          longitude: locationData.longitude,
          lastSeen: locationData.timestamp || new Date(),
          accuracy: locationData.accuracy || 0
        };
      } else {
        this.users.push({
          userId: locationData.userId,
          username: locationData.username || locationData.userId,
          latitude: locationData.latitude,
          longitude: locationData.longitude,
          lastSeen: locationData.timestamp || new Date(),
          accuracy: locationData.accuracy || 0,
          locationCount: 1,
          firstSeen: locationData.timestamp || new Date()
        });
      }

      this.updateMapMarkers();

      if (this.userRoutes[locationData.userId]) {
        console.log(`🔄 Actualización en tiempo real para ${userName} - Ruta visible`);
      }
    },

    handleRealTimeRouteUpdate(locationData) {
      if (this.userRoutes[locationData.userId]) {
        console.log(`📍 Actualizando ruta en tiempo real para: ${locationData.username || locationData.userId}`);
      }
    },

    updateMapMarkers() {
      Object.values(this.userMarkers).forEach(marker => {
        if (marker && this.adminMap) {
          try {
            this.adminMap.removeLayer(marker);
          } catch (error) {
            console.warn('Error eliminando marcador:', error);
          }
        }
      });
      this.userMarkers = {};

      const validUsers = this.users.filter(user =>
        user &&
        typeof user.latitude === 'number' &&
        typeof user.longitude === 'number' &&
        !isNaN(user.latitude) &&
        !isNaN(user.longitude) &&
        Math.abs(user.latitude) <= 90 &&
        Math.abs(user.longitude) <= 180
      );

      validUsers.forEach(user => {
        try {
          const userColor = this.getUserColor(user.userId);
          const isOnline = this.isUserOnline(user.lastSeen);
          const userName = user.username || user.userId;

          const customIcon = L.divIcon({
            html: `
            <div style="
              background-color: ${userColor};
              width: 24px;
              height: 24px;
              border-radius: 50%;
              border: 3px solid ${isOnline ? '#28a745' : '#6c757d'};
              box-shadow: 0 2px 5px rgba(0,0,0,0.3);
              display: flex;
              align-items: center;
              justify-content: center;
              color: white;
              font-size: 12px;
              font-weight: bold;
            ">${userName.charAt(0).toUpperCase()}</div>
          `,
            className: 'custom-user-marker',
            iconSize: [24, 24],
            iconAnchor: [12, 12]
          });

          const marker = L.marker([user.latitude, user.longitude], { icon: customIcon })
            .addTo(this.adminMap)
            .bindPopup(`
            <div style="padding: 8px;">
              <strong>Usuario:</strong> ${userName}<br>
              ${user.email ? `<strong>Email:</strong> ${user.email}<br>` : ''}
              <strong>ID:</strong> ${user.userId}<br>
              <strong>Ubicación:</strong> ${user.latitude.toFixed(6)}, ${user.longitude.toFixed(6)}<br>
              <strong>Estado:</strong> ${this.isUserOnline(user.lastSeen) ? '🟢 En línea' : '🔴 Desconectado'}<br>
              <strong>Última actualización:</strong> ${this.formatTimeAgo(user.lastSeen)}
            </div>
          `);

          marker.on('click', () => {
            this.selectUser(user.userId);
          });

          this.userMarkers[user.userId] = marker;
        } catch (error) {
          console.error(`❌ Error creando marcador para ${user.userId}:`, error);
        }
      });
    },

    getUserColor(userId) {
      if (!this.userColors[userId]) {
        const colors = [
          '#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7',
          '#DDA0DD', '#98D8C8', '#F7DC6F', '#BB8FCE', '#85C1E9'
        ];
        const index = userId.split('').reduce((acc, char) => acc + char.charCodeAt(0), 0) % colors.length;
        this.userColors[userId] = colors[index];
      }
      return this.userColors[userId];
    },

    selectUser(userId) {
      this.selectedUser = userId;
      const user = this.users.find(u => u.userId === userId);
      if (user) {
        this.adminMap.setView([user.latitude, user.longitude], 15);
        
        const userName = user.username || userId;
        console.log(`🎯 Usuario seleccionado: ${userName} (${user.locationCount || 0} ubicaciones)`);

        if (this.userMarkers[userId]) {
          this.userMarkers[userId].openPopup();
        }
      }
    },

    clearSelection() {
      this.selectedUser = null;
    },

    showAllUsers() {
      if (this.users.length > 0) {
        const group = new L.featureGroup(Object.values(this.userMarkers));
        this.adminMap.fitBounds(group.getBounds().pad(0.1));
      }
    },

    centerOnSelected() {
      if (this.selectedUser) {
        this.selectUser(this.selectedUser);
      }
    },

    refreshUsers() {
      this.loadUsers();
    },

    isUserOnline(lastSeen) {
      const now = new Date();
      const lastSeenDate = new Date(lastSeen);
      const minutesAgo = (now - lastSeenDate) / (1000 * 60);
      return minutesAgo < 5;
    },

    getStatusClass(lastSeen) {
      const now = new Date();
      const lastSeenDate = new Date(lastSeen);
      const minutesAgo = (now - lastSeenDate) / (1000 * 60);

      if (minutesAgo < 5) return 'status-online';
      if (minutesAgo < 15) return 'status-idle';
      return 'status-offline';
    },

    formatTimeAgo(timestamp) {
      const now = new Date();
      const date = new Date(timestamp);
      const diffMs = now - date;
      const diffMins = Math.floor(diffMs / (1000 * 60));
      const diffHours = Math.floor(diffMs / (1000 * 60 * 60));

      if (diffMins < 1) return 'Ahora mismo';
      if (diffMins < 60) return `Hace ${diffMins} min`;
      if (diffHours < 24) return `Hace ${diffHours} h`;

      return date.toLocaleDateString();
    },

    viewUserDetails(user) {
      const userName = user.username || user.userId;
      console.log('Ver detalles de:', userName);
      alert(`Detalles de usuario:\n\nNombre: ${userName}\nEmail: ${user.email || 'N/A'}\nID: ${user.userId}\nUbicaciones: ${user.locationCount || 0}`);
    }
  },
  beforeUnmount() {
    if (this.updateInterval) {
      clearInterval(this.updateInterval);
    }
    if (this.socket) {
      this.socket.disconnect();
    }
    if (this.adminMap) {
      this.adminMap.remove();
    }
  }
};
</script>

<style scoped>
.admin-panel {
  padding: 20px;
  background: #f5f5f5;
  min-height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.admin-header {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
}

.admin-header h2 {
  margin: 0 0 15px 0;
  color: #2c3e50;
}

.admin-stats {
  display: flex;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}

.stat {
  background: #e3f2fd;
  padding: 8px 15px;
  border-radius: 20px;
  font-weight: bold;
  color: #1976d2;
}

.btn-refresh {
  background: #4CAF50;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
}

.btn-refresh:hover {
  background: #45a049;
}

.admin-content {
  display: grid;
  grid-template-columns: 350px 1fr;
  gap: 20px;
  height: calc(100vh - 180px);
}

.users-list {
  background: white;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  overflow-y: auto;
}

.users-list h3 {
  margin: 0 0 15px 0;
  color: #2c3e50;
}

.search-box {
  margin-bottom: 15px;
}

.search-input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  margin-bottom: 10px;
}

.filter-buttons {
  display: flex;
  gap: 10px;
}

.filter-btn {
  flex: 1;
  padding: 8px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 5px;
  cursor: pointer;
}

.filter-btn.active {
  background: #3498db;
  color: white;
  border-color: #3498db;
}

.users-container {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.user-card {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.user-card:hover {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.user-card.active {
  border-color: #3498db;
  background: #e3f2fd;
}

.user-card.online {
  border-left: 4px solid #4CAF50;
}

.user-card.has-route {
  border-left: 4px solid #FF6B6B;
}

.user-details {
  margin-bottom: 10px;
}

.user-main-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin-bottom: 8px;
}

.user-name {
  font-weight: bold;
  font-size: 1.1em;
  color: #2c3e50;
}

.user-email {
  font-size: 0.85em;
  color: #666;
  background: #f8f9fa;
  padding: 2px 8px;
  border-radius: 10px;
  display: inline-block;
}

.user-header {
  display: flex;
  align-items: center;
  gap: 8px;
}

.user-icon {
  font-size: 1em;
}

.user-id {
  font-family: monospace;
  font-size: 0.8em;
  color: #888;
  flex: 1;
}

.user-status {
  font-size: 1.2em;
}

.status-online {
  color: #4CAF50;
}

.status-idle {
  color: #FF9800;
}

.status-offline {
  color: #f44336;
}

.route-indicator {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: 2px solid white;
  box-shadow: 0 0 2px rgba(0, 0, 0, 0.3);
}

.user-location {
  font-family: monospace;
  background: #f8f9fa;
  padding: 8px;
  border-radius: 4px;
  margin-bottom: 8px;
  font-size: 0.9em;
}

.user-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  font-size: 0.8em;
  color: #666;
  margin-bottom: 10px;
}

.meta-item {
  padding: 3px 8px;
  background: #f1f1f1;
  border-radius: 12px;
}

.role-admin {
  background: #ffebee !important;
  color: #d32f2f !important;
  font-weight: bold;
}

.role-user {
  background: #e8f5e9 !important;
  color: #388e3c !important;
}

.user-actions {
  display: flex;
  gap: 10px;
}

.btn-action {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85em;
}

.btn-action:hover {
  background: #f5f5f5;
}

.btn-action.active {
  background: #3498db;
  color: white;
  border-color: #3498db;
}

.no-users {
  text-align: center;
  padding: 40px 20px;
  color: #666;
}

.hint {
  font-size: 0.9em;
  color: #999;
}

.admin-map {
  flex: 1;
  background: white;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  min-height: 600px;
}

.map-controls {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.btn-control {
  padding: 8px 12px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 5px;
  cursor: pointer;
  font-size: 0.9em;
}

.btn-control:hover:not(:disabled) {
  background: #f5f5f5;
}

.btn-control:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-control.active {
  background: #3498db;
  color: white;
  border-color: #3498db;
}

.map-wrapper {
  flex: 1;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  position: relative;
}

#admin-map {
  width: 100%;
  height: 100%;
  min-height: 500px;
}

.map-info {
  margin-top: 15px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 8px;
}

.map-info h4 {
  margin: 0 0 10px 0;
  color: #2c3e50;
}

.selected-user-info {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 8px;
  font-size: 0.9em;
}

.selected-user-info span {
  padding: 4px 0;
  border-bottom: 1px solid #eee;
}

@media (max-width: 768px) {
  .admin-content {
    grid-template-columns: 1fr;
  }

  .map-controls {
    flex-direction: column;
  }

  .selected-user-info {
    grid-template-columns: 1fr;
  }
  
  .user-meta {
    flex-direction: column;
    gap: 5px;
  }
}
</style>