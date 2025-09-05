<script setup>
// --- IMPORTACIONES ---
import { ref, onMounted } from 'vue';
import axios from 'axios';
// 1. Importamos nuestros nuevos componentes hijos.
import UserList from './components/UserList.vue';
import UserForm from './components/UserForm.vue';

// --- ESTADO ---
// Todo el estado principal (la "única fuente de verdad") vive aquí.
const usuarios = ref([]);
const isModalVisible = ref(false);
const usuarioParaEditar = ref(null); // Guardará el objeto del usuario a editar.
const isLoading = ref(false);
const notificacion = ref({ visible: false, mensaje: '', tipo: 'success' });


// ---- NUEVOS ESTADOS PARA PAGINACIÓN ----
// 1. Guardamos la información de paginación que nos devuelve la API. (backEnd)
const totalUsuarios = ref(0);
const totalPaginas = ref(1);
const paginaActual = ref(1);

// Ahora se usa en una variable de entorno
//const API_URL = 'http://localhost:3000/api/usuarios';

// AHORA (CORRECTO):
const API_BASE_URL = import.meta.env.VITE_API_URL; // Carga la variable desde .env

// --- CICLO DE VIDA ---
onMounted(() => {
  obtenerUsuarios();
});

// --- FUNCIONES DE LÓGICA (se mantienen en el padre) ---

// Muestra una notificación temporal.
const mostrarNotificacion = (mensaje, tipo = 'success') => {
  notificacion.value = { visible: true, mensaje, tipo };
  setTimeout(() => {
    notificacion.value.visible = false;
  }, 3000);
};


const obtenerUsuarios = async (page) => {
  isLoading.value = true;
  try {
    // Mantenemos un límite fijo de 10 por ahora.
    const response = await axios.get(`${API_BASE_URL}/usuarios?page=${page}&limit=10`);
    console.log('Datos recibidos en el componente Padre (App.vue):', response.data); 
    
    //*usuarios.value = response.data; // Array simple
    
    // Actualizamos nuestro estado con la nueva información.
    usuarios.value = response.data.usuarios; // ahora es un objeto
    totalUsuarios.value = response.data.total;
    totalPaginas.value = response.data.totalPaginas;
    paginaActual.value = response.data.paginaActual;

    console.log("Total usuarios: ",totalUsuarios.value);
    console.log("Total Páginas ",totalPaginas.value);
    console.log("Página actual ",paginaActual.value);

  } catch (error) {
      console.error("Error al obtener los usuarios:", error);
      mostrarNotificacion('No se pudieron cargar los usuarios.', 'error');
  } finally {
      isLoading.value = false;
  }
};


const cambiarPagina = (nuevaPagina) => {
  // Verificamos que la nueva página esté dentro de los límites.
  if (nuevaPagina >= 1 && nuevaPagina <= totalPaginas.value) {
    obtenerUsuarios(nuevaPagina);
  }
};

// Esta función ahora será llamada por el evento 'eliminar' del hijo UserList.
const manejarEliminarUsuario = async (id) => {
  if (window.confirm('¿Estás seguro?')) {
    isLoading.value = true;
    try {
      await axios.delete(`${API_BASE_URL}/usuarios/${id}`);
      usuarios.value = usuarios.value.filter(u => u._id !== id);
      mostrarNotificacion('Usuario eliminado.', 'success');
    } catch (error) {
      console.error("Error al eliminar:", error);
      mostrarNotificacion('Error al eliminar.', 'error');
    } finally {
      isLoading.value = false;
    }
  }
};

// Esta función ahora será llamada por el evento 'enviar' del hijo UserForm.
const manejarGuardarUsuario = async (datosFormulario) => {
  isLoading.value = true;
  try {
    if (usuarioParaEditar.value) {
      // Lógica de Actualizar
      const response = await axios.put(`${API_BASE_URL}/usuarios/${usuarioParaEditar.value._id}`, datosFormulario);
      const index = usuarios.value.findIndex(u => u._id === usuarioParaEditar.value._id);
      if (index !== -1) usuarios.value[index] = response.data;
      mostrarNotificacion('Usuario actualizado.', 'success');
    } else {
      // Lógica de Crear
      const response = await axios.post(`${API_BASE_URL}/usuarios`, datosFormulario);
      usuarios.value.push(response.data);
      mostrarNotificacion('Usuario creado.', 'success');
    }
  } catch (error) {
    console.error("Error al guardar:", error);
    mostrarNotificacion('Error al guardar.', 'error');
  } finally {
    isLoading.value = false;
    cerrarModal();
  }
};

// --- FUNCIONES DE CONTROL DEL MODAL ---
const abrirModalParaCrear = () => {
  usuarioParaEditar.value = null;
  isModalVisible.value = true;
};

// Esta función ahora será llamada por el evento 'editar' del hijo UserList.
const abrirModalParaEditar = (usuario) => {
  usuarioParaEditar.value = usuario;
  isModalVisible.value = true;
};

const cerrarModal = () => {
  isModalVisible.value = false;
};
</script>

<template>
  <div v-if="notificacion.visible" :class="['notificacion', `notificacion--${notificacion.tipo}`]">
    {{ notificacion.mensaje }}
  </div>
  <div v-if="isLoading" class="loading-overlay">
    <div class="spinner"></div>
  </div>

  <main>
    <div class="header">
      <h1>Lista de Usuarios</h1>
      <button class="add-btn" @click="abrirModalParaCrear">Agregar Nuevo Usuario</button>
    </div>

    <UserList 
      :usuarios="usuarios"
      @editar="abrirModalParaEditar" 
      @eliminar="manejarEliminarUsuario" 
    />

     <!-- AÑADIMOS LOS CONTROLES DE PAGINACIÓN -->
     <div class="pagination-controls" v-if="totalPaginas > 1">
      <button @click="cambiarPagina(paginaActual - 1)" :disabled="paginaActual === 1">
        &laquo; Anterior
      </button>
      <span>Página {{ paginaActual }} de {{ totalPaginas }}</span>
      <button @click="cambiarPagina(paginaActual + 1)" :disabled="paginaActual === totalPaginas">
        Siguiente &raquo;
      </button>
    </div>
    

    <UserForm 
      v-if="isModalVisible" 
      :usuario="usuarioParaEditar" 
      @enviar="manejarGuardarUsuario" 
      @cerrar="cerrarModal" 
    />
  </main>
</template>

<style scoped>
/* Ahora los estilos en App.vue son solo los generales y de layout. */
:root {
  font-family: Inter, system-ui, Avenir, Helvetica, Arial, sans-serif;
  color-scheme: light dark;
  color: rgba(255, 255, 255, 0.87);
  background-color: #242424;
}
main {
  max-width: 960px;
  margin: 2rem auto;
  padding: 1rem;
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}
h1 {
  color: #fafafa;
}
.add-btn {
  background-color: #28a745;
  color: white;
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}


/* Notificación flotante */
.notificacion {
  position: fixed;
  top: 20px;
  right: 20px;
  padding: 1rem 1.5rem;
  border-radius: 8px;
  color: white;
  font-weight: bold;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
  z-index: 2000; /* Por encima de todo */
}
.notificacion--success {
  background-color: #28a745; /* Verde */
}
.notificacion--error {
  background-color: #dc3545; /* Rojo */
}

/* Fondo oscuro y spinner para el estado de carga */
.loading-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 3000; /* El más alto de todos */
}
.spinner {
  border: 4px solid rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  border-top: 4px solid #fff;
  width: 50px;
  height: 50px;
  animation: spin 1s linear infinite;
}

/* Animación para el spinner */
@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
/* Estilos de Notificación y Carga (sin cambios) */


/* 5. NUEVOS ESTILOS PARA LOS CONTROLES DE PAGINACIÓN */
.pagination-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  margin-top: 2rem;
}

.pagination-controls button {
  background-color: #4a4a4a;
  color: white;
  padding: 0.5rem 1rem;
  border: 1px solid #666;
}

.pagination-controls button:disabled {
  background-color: #333;
  color: #777;
  cursor: not-allowed;
}
</style>