<script setup>
import { ref } from 'vue'

const nombre = ref('')
const apellido = ref('')
const genero = ref('')
const carrera = ref('')
const personas = ref([])

const agregarPersona = () => {
  if (!nombre.value || !apellido.value || !genero.value || !carrera.value) {
    alert("Completa todos los campos")
    return
  }

  personas.value.push({
    nombre: nombre.value,
    apellido: apellido.value,
    genero: genero.value,
    carrera: carrera.value
  })

  // Limpiar formulario
  nombre.value = ''
  apellido.value = ''
  genero.value = ''
  carrera.value = ''
}
</script>

<template>
  <div class="container">
    <h1>Formulario de Registro</h1>

    <form @submit.prevent="agregarPersona">
      <input v-model="nombre" placeholder="Nombre" />
      <input v-model="apellido" placeholder="Apellido" />

      <div>
        <label>Género:</label>
        <input type="radio" value="Masculino" v-model="genero" /> Masculino
        <input type="radio" value="Femenino" v-model="genero" /> Femenino
      </div>

      <select v-model="carrera">
        <option disabled value="">Seleccione una carrera</option>
        <option>Ingeniería</option>
        <option>Medicina</option>
        <option>Derecho</option>
        <option>Contabilidad</option>
      </select>

      <button type="submit">Agregar</button>
    </form>

    <h2>Lista de Registros</h2>

    <table>
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Apellido</th>
          <th>Género</th>
          <th>Carrera</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="(p, index) in personas" :key="index">
          <td>{{ p.nombre }}</td>
          <td>{{ p.apellido }}</td>
          <td>{{ p.genero }}</td>
          <td>{{ p.carrera }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style>
.container {
  max-width: 600px;
  margin: auto;
  text-align: center;
  font-family: Arial;
}

input, select {
  display: block;
  margin: 10px auto;
  padding: 8px;
  width: 80%;
}

button {
  padding: 10px;
  background: blue;
  color: white;
  border: none;
  cursor: pointer;
}

button:hover {
  background: darkblue;
}

table {
  width: 100%;
  margin-top: 20px;
  border-collapse: collapse;
}

th, td {
  border: 1px solid black;
  padding: 8px;
}
</style>