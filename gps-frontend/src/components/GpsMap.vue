<template>
  <div class="map-container">
    <!-- Controles -->
    <div class="controls">
      <div class="control-group">
        <button @click="startTracking" class="btn btn-primary" :disabled="isTracking">
          🚀 {{ isTracking ? 'Rastreando...' : 'Iniciar Rastreo' }}
        </button>

        <button @click="stopTracking" class="btn btn-danger" :disabled="!isTracking">
          ⏹️ Detener
        </button>

        <div class="tracking-info" v-if="isTracking">
          <span class="tracking-indicator">● En vivo</span>
          <span>Puntos: {{ trackingPoints.length }}</span>
          <span>Precisión: {{ lastAccuracy }}m</span>
        </div>
      </div>

      <div class="control-group">
        <input v-model="targetUserId" placeholder="ID usuario a rastrear" class="user-input">
        <button @click="trackUser" class="btn btn-secondary">🔍 Buscar Usuario</button>
      </div>
    </div>

    <!-- Panel ayuda GPS -->
    <div class="gps-help" v-if="showGpsHelp">
      <h4>💡 Consejos para mejor GPS:</h4>
      <ul>
        <li>Activa GPS</li>
        <li>Sal a un área abierta</li>
        <li>Usa Chrome/Firefox</li>
        <li>Permite ubicación</li>
        <li>Conéctate a WiFi</li>
      </ul>
      <button @click="showGpsHelp = false" class="btn-help">Entendido</button>
    </div>

    <!-- Mapa -->
    <div class="map-wrapper">
      <div id="map" ref="mapElement"></div>
    </div>

    <!-- Estado -->
    <div class="status">
      <div class="status-item">
        <span class="status-label">Estado GPS:</span>
        <span class="status-value" :class="status">{{ statusText }}</span>
      </div>

      <div class="status-item">
        <span class="status-label">Última ubicación:</span>
        <span v-if="currentLocation" class="location-coords">
          {{ currentLocation[0].toFixed(6) }}, {{ currentLocation[1].toFixed(6) }}
        </span>
        <span v-else class="no-data">-- Esperando GPS --</span>
      </div>

      <div class="status-item" v-if="routeLength > 0">
        <span class="status-label">Distancia recorrida:</span>
        <span class="distance">{{ routeLength.toFixed(2) }} km</span>
      </div>

      <!-- 🆕 NUEVO: Estadísticas de eficiencia -->
      <div class="status-item" v-if="isTracking && getSendStats().total > 0">
        <span class="status-label">Eficiencia:</span>
        <span class="efficiency">
          {{ getSendStats().sent }}/{{ getSendStats().total }} puntos ({{ getSendStats().efficiency }}%)
        </span>
      </div>
    </div>
  </div>
</template>

<script>
import io from "socket.io-client";
import L from "leaflet";
import "leaflet/dist/leaflet.css";

// const API_BASE_URL = process.env.VUE_APP_API_URL || "http://localhost:3000";
      const API_BASE_URL = 'gpsbackend-production.up.railway.app';


// FIX íconos Leaflet
delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({
  iconRetinaUrl:
    "https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon-2x.png",
  iconUrl:
    "https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon.png",
  shadowUrl:
    "https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-shadow.png",
});

export default {
  name: "GpsMap",

  data() {
    return {
      map: null,
      currentMarker: null,
      currentLocation: null,
      watchId: null,
      isTracking: false,
      trackingPoints: [],
      routeLine: null,
      targetUserId: "",
      targetMarkers: [],
      socket: null,
      lastAccuracy: 0,
      showGpsHelp: false,

      // Estado
      status: "ready",

      // Identificador único por dispositivo
      userId: "user_" + Math.random().toString(36).substring(2, 10),

      minInterval: 1000,        // 5 segundos mínimo entre envíos
      minDistance: 0,           // 3 metros mínimo de movimiento
      minAccuracy: 1000,         // 150 metros de error permitido 
      lastSentTime: 0,
      lastSentLocation: null,
      sentPointsCount: 0,        // Contador de puntos enviados
      totalPointsCount: 0,       // Contador total de puntos GPS

      // 🆕 NUEVO: Modo de baja precisión para GPS interiores/débiles
      lowAccuracyMode: false,
      consecutiveLowAccuracy: 0
    };
  },

  computed: {
    statusText() {
      return {
        ready: "Listo",
        waiting: "Buscando señal...",
        tracking: "Rastreando",
        error: "Error GPS",
      }[this.status];
    },

    routeLength() {
      if (this.trackingPoints.length < 2) return 0;
      let km = 0;

      for (let i = 1; i < this.trackingPoints.length; i++) {
        km += this.calcDistance(this.trackingPoints[i - 1], this.trackingPoints[i]);
      }
      return km;
    }
  },

  mounted() {
    this.$nextTick(() => {
      setTimeout(() => {
        this.initMap();
        this.connectSocket();
        this.startTracking();
      }, 100);
    });
  },

  methods: {
    /* ======================
       SOCKET.IO
    =======================*/
    connectSocket() {
      this.socket = io(API_BASE_URL);

      this.socket.emit("register-user", { userId: this.userId });

      // ❗ Recibir ubicaciones de otros usuarios en vivo
      this.socket.on("user-location", (data) => {
        if (data.userId === this.userId) return; // no mostrar mi propio marker
        this.updateExternalUser(data);
      });

      console.log("Socket conectado como:", this.userId);
    },

    updateExternalUser(data) {
      // limpiar si ya existe ese usuario
      const existing = this.targetMarkers.find(m => m.userId === data.userId);
      if (existing) this.map.removeLayer(existing.marker);

      // crear marcador
      let marker = L.marker([data.latitude, data.longitude])
        .bindPopup(`👤 ${data.userId}<br>${new Date(data.timestamp).toLocaleString()}`)
        .addTo(this.map);

      this.targetMarkers.push({ userId: data.userId, marker });
    },

    /* ======================
       MAPA
    =======================*/
    initMap() {
      this.map = L.map(this.$refs.mapElement).setView([19.4326, -99.1332], 13);

      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        attribution: "© OpenStreetMap",
      }).addTo(this.map);
    },

    /* ======================
       TRACKING GPS
    =======================*/
    startTracking() {
      if (this.isTracking) return;

      if (!navigator.geolocation) {
        alert("El navegador no soporta geolocalización");
        return;
      }

      this.isTracking = true;
      this.status = "waiting";

      const options = {
        enableHighAccuracy: true,
        timeout: 20000,
        maximumAge: 5000
      };

      navigator.geolocation.getCurrentPosition(
        pos => {
          this.handleNewPosition(pos);
          this.status = "tracking";

          this.watchId = navigator.geolocation.watchPosition(
            this.handleNewPosition,
            this.handlePositionError,
            options
          );
        },
        this.handlePositionError,
        options
      );
    },

    stopTracking() {
      this.isTracking = false;
      this.status = "ready";

      if (this.watchId) navigator.geolocation.clearWatch(this.watchId);
      this.watchId = null;

      console.log("Rastreo detenido");
    },

    handleNewPosition(position) {
      // Validación inicial robusta
      if (!position || !position.coords) {
        console.error('📍 Posición GPS inválida');
        return;
      }

      const now = Date.now();
      const newLocation = [position.coords.latitude, position.coords.longitude];

      // Inicializar contadores si no existen
      if (typeof this.totalPointsCount !== 'number') this.totalPointsCount = 0;
      if (typeof this.sentPointsCount !== 'number') this.sentPointsCount = 0;

      this.totalPointsCount++;

      // 🆕 1. LÓGICA MEJORADA PARA MANEJAR PRECISIÓN
      const currentAccuracy = position.coords.accuracy;

      // Si la precisión es muy mala, activar modo de baja precisión
      if (currentAccuracy > 100) {
        this.consecutiveLowAccuracy++;

        // Después de 3 lecturas malas, activar modo baja precisión
        if (this.consecutiveLowAccuracy >= 3 && !this.lowAccuracyMode) {
          this.lowAccuracyMode = true;
          console.log('🔄 Activando modo baja precisión (GPS interior/débil)');
        }

        // En modo baja precisión, usar umbral más permisivo
        const effectiveMinAccuracy = this.lowAccuracyMode ? 200 : this.minAccuracy;

        if (currentAccuracy > effectiveMinAccuracy) {
          console.log(`📍 GPS impreciso (${currentAccuracy}m), omitiendo...`);
          return;
        }
      } else {
        // GPS bueno, resetear contadores
        this.consecutiveLowAccuracy = 0;
        this.lowAccuracyMode = false;
      }

      // 🆕 2. Verificar intervalo de tiempo mínimo (más flexible en modo baja precisión)
      const effectiveMinInterval = this.lowAccuracyMode ? 10000 : this.minInterval;
      const timeSinceLastSend = now - (this.lastSentTime || 0);
      if (timeSinceLastSend < effectiveMinInterval) {
        console.log(`⏰ Muy pronto (${Math.round(timeSinceLastSend / 1000)}s), omitiendo...`);
        return;
      }

      // 🆕 3. Verificar distancia mínima (más flexible en modo baja precisión)
      let distanceMoved = 0;
      if (this.lastSentLocation) {
        distanceMoved = this.calcDistance(this.lastSentLocation, newLocation) * 1000;
        const effectiveMinDistance = this.lowAccuracyMode ? 1 : this.minDistance;

        if (distanceMoved < effectiveMinDistance) {
          console.log(`📏 Movimiento pequeño (${distanceMoved.toFixed(1)}m), omitiendo...`);
          return;
        }
      }

      // ✅ PASÓ TODOS LOS FILTROS - Procesar ubicación

      this.currentLocation = newLocation;
      this.lastAccuracy = currentAccuracy;

      // Asegurarse de que el mapa esté inicializado
      if (!this.map) {
        console.error('Mapa no inicializado');
        return;
      }

      // Actualizar UI marker
      if (!this.currentMarker) {
        this.currentMarker = L.marker(newLocation).addTo(this.map);
      } else {
        this.currentMarker.setLatLng(newLocation);
      }

      // Centrar mapa en primera ubicación
      if (this.trackingPoints.length === 0) {
        this.map.setView(newLocation, 16);
      }

      // 🆕 Solo agregar a ruta local si es significativo
      this.trackingPoints.push(newLocation);
      this.updateRoute();

      // 🆕 Enviar al servidor y actualizar referencias
      this.sendLocationToServer(position.coords);
      this.lastSentTime = now;
      this.lastSentLocation = newLocation;
      this.sentPointsCount++;

      console.log(`📤 Ubicación enviada (${this.sentPointsCount}/${this.totalPointsCount}) - Precisión: ${currentAccuracy.toFixed(0)}m - Distancia: ${distanceMoved.toFixed(1)}m ${this.lowAccuracyMode ? '[MODO BAJA PRECISIÓN]' : ''}`);
    },

    /* ======================
      ESTADÍSTICAS DE ENVÍO (MÉTODO - CORREGIDO)
    =======================*/
    getSendStats() {
      // Verificar que los datos estén inicializados
      if (typeof this.totalPointsCount !== 'number' || typeof this.sentPointsCount !== 'number') {
        return {
          total: 0,
          sent: 0,
          efficiency: "0.0",
          saved: 0
        };
      }
      
      const efficiency = this.totalPointsCount > 0 
        ? ((this.sentPointsCount / this.totalPointsCount) * 100).toFixed(1)
        : "0.0";
        
      return {
        total: this.totalPointsCount,
        sent: this.sentPointsCount,
        efficiency: efficiency,
        saved: this.totalPointsCount - this.sentPointsCount
      };
    },

    handlePositionError(err) {
      console.warn("GPS error:", err);
      this.status = "error";
      this.showGpsHelp = true;
      this.isTracking = false;
    },

    /* ======================
       LÍNEA DE RECORRIDO
    =======================*/
    updateRoute() {
      if (this.routeLine) this.map.removeLayer(this.routeLine);

      if (this.trackingPoints.length >= 2) {
        this.routeLine = L.polyline(this.trackingPoints, {
          color: "#007bff",
          weight: 5,
          opacity: 0.7
        }).addTo(this.map);
      }
    },

    calcDistance(p1, p2) {
      const R = 6371;
      const dLat = (p2[0] - p1[0]) * Math.PI / 180;
      const dLon = (p2[1] - p1[1]) * Math.PI / 180;
      const a =
        Math.sin(dLat / 2) ** 2 +
        Math.cos(p1[0] * Math.PI / 180) *
        Math.cos(p2[0] * Math.PI / 180) *
        Math.sin(dLon / 2) ** 2;
      return R * (2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a)));
    },

    /* ======================
       ENVIAR MI UBICACIÓN AL SERVIDOR
    =======================*/
    sendLocationToServer(coords) {
      const payload = {
        userId: this.userId,
        latitude: coords.latitude,
        longitude: coords.longitude,
        accuracy: coords.accuracy,
        timestamp: new Date().toISOString()
      };

      console.log('📍 Enviando ubicación:', payload);

      // Enviar por HTTP (para persistencia)
      fetch(`${API_BASE_URL}/api/location`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(payload)
      })
        .then(response => response.json())
        .then(data => {
          console.log('✅ Ubicación enviada al servidor:', data);
        })
        .catch(error => {
          console.error('❌ Error enviando ubicación:', error);
        });

      // También enviar por WebSocket (para tiempo real)
      this.socket.emit("send-location", payload);
    },

    /* ======================
       CONSULTAR HISTORIAL
    =======================*/
    async trackUser() {
      if (!this.targetUserId.trim()) return alert("Ingresa el ID del usuario");

      const url = `${API_BASE_URL}/api/locations/${this.targetUserId}`;
      const response = await fetch(url);

      if (!response.ok) return alert("No se pudo obtener el historial");

      const locations = await response.json();

      // limpiar anteriores
      this.targetMarkers.forEach(m => this.map.removeLayer(m.marker));
      this.targetMarkers = [];

      locations.forEach(loc => {
        let marker = L.marker([loc.latitude, loc.longitude])
          .addTo(this.map)
          .bindPopup(`Usuario: ${loc.userId}<br>${new Date(loc.timestamp).toLocaleString()}`);
        this.targetMarkers.push({ userId: loc.userId, marker });
      });

      if (locations.length > 0) {
        let last = locations[locations.length - 1];
        this.map.setView([last.latitude, last.longitude], 14);
      }
    }
  },

  beforeUnmount() {
    this.stopTracking();
    if (this.map) this.map.remove();
  }
};
</script>

<style scoped>
.map-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 8px;
  border: 1px solid #e9ecef;
}

.control-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.user-input {
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  min-width: 200px;
}

.btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s ease;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-primary {
  background: #007bff;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #0056b3;
}

.btn-secondary {
  background: #28a745;
  color: white;
}

.efficiency {
  font-family: monospace;
  background: #e7f3ff;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-size: 0.875rem;
  color: #007bff;
}

.btn-secondary:hover:not(:disabled) {
  background: #1e7e34;
}

.btn-danger {
  background: #dc3545;
  color: white;
}

.btn-danger:hover:not(:disabled) {
  background: #c82333;
}

/* Panel de ayuda GPS */
.gps-help {
  padding: 1rem;
  background: #fff3cd;
  border: 1px solid #ffeaa7;
  border-radius: 8px;
  margin: 0 1rem;
}

.gps-help h4 {
  margin: 0 0 0.5rem 0;
  color: #856404;
}

.gps-help ul {
  margin: 0.5rem 0;
  padding-left: 1.5rem;
}

.gps-help li {
  margin: 0.25rem 0;
  color: #856404;
}

.btn-help {
  background: #856404;
  color: white;
  padding: 0.25rem 0.75rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.map-wrapper {
  height: 500px;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

#map {
  height: 100%;
  width: 100%;
}

.status {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 8px;
  border: 1px solid #e9ecef;
}

.status-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.status-label {
  font-weight: 600;
  color: #495057;
}

.status-value {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 500;
}

.status-value.ready {
  background: #e2e3e5;
  color: #383d41;
}

.status-value.waiting {
  background: #fff3cd;
  color: #856404;
  animation: pulse 2s infinite;
}

.status-value.tracking {
  background: #d4edda;
  color: #155724;
}

.status-value.error {
  background: #f8d7da;
  color: #721c24;
}

.tracking-info {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem;
  background: #e7f3ff;
  border-radius: 4px;
  font-size: 0.875rem;
}

.tracking-indicator {
  color: #28a745;
  font-weight: bold;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0% {
    opacity: 1;
  }

  50% {
    opacity: 0.5;
  }

  100% {
    opacity: 1;
  }
}

.location-coords {
  font-family: monospace;
  background: #e9ecef;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-size: 0.875rem;
}

.no-data {
  color: #6c757d;
  font-style: italic;
}

.distance {
  font-weight: 600;
  color: #007bff;
}

@media (max-width: 768px) {
  .controls {
    flex-direction: column;
  }

  .control-group {
    flex-direction: column;
    align-items: stretch;
  }

  .user-input {
    min-width: auto;
  }

  .status {
    flex-direction: column;
    gap: 1rem;
  }

  .tracking-info {
    flex-direction: column;
    gap: 0.5rem;
    align-items: flex-start;
  }
}
</style>