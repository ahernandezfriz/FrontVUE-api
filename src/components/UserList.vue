<script setup>
// 1. Definimos las "props" que este componente espera recibir del padre.
// En este caso, espera un array llamado 'usuarios'.
const props = defineProps({
  usuarios: {
    type: Array,
    required: true
  }
});

// 2. Definimos los "emits" que este componente puede enviar al padre.
// Puede emitir un evento 'editar' y otro 'eliminar'.
const emit = defineEmits(['editar', 'eliminar']);

// 3. Estas funciones locales simplemente toman los datos y los emiten hacia arriba.
const onEditar = (usuario) => {
  emit('editar', usuario); // Emite el evento 'editar' con el objeto del usuario.
};

const onEliminar = (id) => {
  emit('eliminar', id); // Emite el evento 'eliminar' con el ID del usuario.
};
</script>

<template>
  <table class="user-table">
    <thead>
      <tr>
        <th>Nombre</th>
        <th>Ciudad</th>
        <th>Acciones</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="usuario in props.usuarios" :key="usuario._id">
        <td>{{ usuario.nombre }}</td>
        <td>{{ usuario.ciudad }}</td>
        <td class="actions">
          <button class="edit-btn" @click="onEditar(usuario)">Editar</button>
          <button class="delete-btn" @click="onEliminar(usuario._id)">Eliminar</button>
        </td>
      </tr>
    </tbody>
  </table>
  <p v-if="props.usuarios.length === 0">No hay usuarios para mostrar.</p>
</template>

<style scoped>
/* Los estilos de la tabla se mueven aquí, ya que son su responsabilidad. */
.user-table {
  width: 100%;
  border-collapse: collapse;
  background-color: #2f2f2f;
  border-radius: 8px;
  overflow: hidden;
}
.user-table th, .user-table td {
  padding: 1rem;
  text-align: left;
  border-bottom: 1px solid #444;
}
.user-table th {
  background-color: #3a3a3a;
}
.user-table td.actions {
  display: flex;
  gap: 0.5rem;
}
button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}
.edit-btn { background-color: #ffc107; color: #333; }
.delete-btn { background-color: #dc3545; color: white; }
</style>