<script setup>
import { ref, watch } from 'vue';

// 1. Definimos las props. 'usuario' será el objeto para editar (puede ser null).
const props = defineProps({
  usuario: {
    type: Object,
    default: null
  }
});

// 2. Definimos los emits. 'enviar' para el submit, 'cerrar' para cancelar.
const emit = defineEmits(['enviar', 'cerrar']);

// 3. Estado local para los datos del formulario.
const form = ref({ nombre: '', ciudad: '', email:'', password:'' });

// 4. 'watch' es una herramienta de Vue que "observa" cambios en una variable.
// Aquí, observamos la prop 'usuario'. Si cambia (ej. al hacer clic en "Editar"),
// actualizamos nuestro formulario local con los nuevos datos.
watch(() => props.usuario, (nuevoValor) => {
  if (nuevoValor) {
    // Al EDITAR, llenamos los datos existentes. No incluimos la contraseña.
    form.value = { 
      nombre: nuevoValor.nombre, 
      ciudad: nuevoValor.ciudad,
      email: nuevoValor.email,
      password: '' // El campo de la contraseña siempre empieza vacío al editar.
     };
  } else {
      // Al CREAR, reseteamos todo el formulario.
      form.value = { nombre: '', ciudad: '', email: '', password: '' };
  }
}, { immediate: true }); // 'immediate' hace que se ejecute una vez al inicio.

const onEnviar = () => {
  // Creamos una copia de los datos para no modificar el estado directamente.
  const datosAEnviar = { ...form.value };

  // Si estamos creando, todos los campos se envían.
  // Si estamos editando y el campo de la contraseña está vacío, no lo enviamos.
  if (props.usuario && !datosAEnviar.password) {
    delete datosAEnviar.password;
  }
  
  emit('enviar', datosAEnviar);
};

const onCerrar = () => {
  emit('cerrar');
};
</script>

<template>
  <div class="modal-overlay" @click.self="onCerrar">
    <div class="modal-content">
      <form @submit.prevent="onEnviar">
        <h2>{{ props.usuario ? 'Editar Usuario' : 'Agregar Nuevo Usuario' }}</h2>
        
        <input v-model="form.nombre" type="text" placeholder="Nombre" required />
        <input v-model="form.ciudad" type="text" placeholder="Ciudad" required />
         
        <!-- 2. AÑADIMOS LOS NUEVOS INPUTS PARA EMAIL Y CONTRASEÑA -->
         <input v-model="form.email" type="email" placeholder="Correo Electrónico" required />
        
        <!-- El input de la contraseña solo es obligatorio si estamos creando un nuevo usuario. -->
        <input 
          v-model="form.password" 
          type="password" 
          :placeholder="props.usuario ? 'Nueva contraseña (opcional)' : 'Contraseña'"
          :required="!props.usuario" 
        />
        
        <div class="modal-actions">
          <button type="button" @click="onCerrar">Cancelar</button>
          <button type="submit">{{ props.usuario ? 'Actualizar' : 'Agregar' }}</button>
        </div>
      </form>
    </div>
  </div>
</template>


<style scoped>
/* Los estilos del modal y el formulario se mueven aquí. */
.modal-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-color: rgba(0, 0, 0, 0.7);
  display: flex; justify-content: center; align-items: center; z-index: 1000;
}
.modal-content {
  background: #2f2f2f; padding: 2rem; border-radius: 8px;
  width: 90%; max-width: 500px; box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}
h2 { margin-top: 0; }
input {
  width: 100%; padding: 0.75rem; margin-bottom: 1rem;
  border: 1px solid #444; background: #242424; color: #fafafa;
  border-radius: 4px; box-sizing: border-box;
}
.modal-actions {
  display: flex; justify-content: flex-end; gap: 1rem; margin-top: 1rem;
}
button { 
    padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}
</style>