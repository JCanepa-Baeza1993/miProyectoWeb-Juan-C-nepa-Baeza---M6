<template>
  <div>

    <h2>Lista de libros</h2>

    <!-- Formulario -->
    <form @submit.prevent="agregarLibro">
      <input 
        placeholder="Título"
        v-model="nuevoLibro.titulo"
        @keyup.enter="agregarLibro"
        :class="{ error: enviado && !nuevoLibro.titulo }"
      />

      <input
        placeholder="Autor"
        v-model="nuevoLibro.autor"
        :class="{ error: enviado && !nuevoLibro.autor }"
      />

      <select 
        v-model="nuevoLibro.categoria"
        :class="{ error: enviado && !nuevoLibro.categoria }"
      >
        <option disabled value="">Categoría</option>
        <option>Novela</option>
        <option>Clásico</option>
        <option>Distopía</option>
        <option>Ensayo</option>
      </select>

      <textarea
        placeholder="Descripción del libro"
        v-model="nuevoLibro.descripcion"
      ></textarea>

      <button type="submit">
        Agregar libro
      </button>

    </form>

    <!-- Vista previa en tiempo real -->
     <div class="preview">

      <h3>Vista previa</h3>

      <p><strong>Título:</strong> {{ nuevoLibro.titulo }}</p>
      <p><strong>Autor:</strong> {{ nuevoLibro.autor }}</p>
      <p><strong>Categoría:</strong> {{ nuevoLibro.categoria }}</p>
      <p><strong>Descripción:</strong> {{ nuevoLibro.descripcion }}</p>

     </div>

    <hr>

    <!-- Mensaje si no hay libros -->
    <div v-if="libros.length === 0">
      No hay libros disponibles
    </div>

    <!-- Lista de libros -->
    <div v-for="(libro, index) in libros" :key="index">

      <router-link 
        class="link-libro"
        :to="'/libros/' + index"
      >

        <LibroItem
          :titulo="libro.titulo"
          :autor="libro.autor"
          :categoria="libro.categoria"
          :disponible="libro.disponible"
        />

      </router-link>

      <button @click="eliminarLibro(index)">
        Eliminar libro
      </button>

    </div>

  </div>

</template>

<script>
import LibroItem from '../components/LibroItem.vue'

export default {

  name: 'ListaLibros',

  components: {
    LibroItem
  },

  data() {
    return {

      libros: [
        {
          titulo: "Cien años de soledad",
          autor: "Gabriel García Márquez",
          categoria: "Novela",
          disponible: true
        },
        {
          titulo: "Don Quijote de la Mancha",
          autor: "Miguel de Cervantes",
          categoria: "Clásico",
          disponible: false
        },
        {
          titulo: "1984",
          autor: "George Orwell",
          categoria: "Distopía",
          disponible: true
        }
      ],

      nuevoLibro: {
        titulo: "",
        autor: "",
        categoria: "",
        descripcion: ""
      },

      enviado: false
    }
  },

  mounted() {
    const datosGuardados = localStorage.getItem("libros")

    if (datosGuardados) {
      this.libros = JSON.parse(datosGuardados)
    }
  },

  watch: {
    libros: {
      handler(nuevosLibros) {
        localStorage.setItem("libros", JSON.stringify(nuevosLibros))
      },
      deep: true
    }
  },

  methods: {
    agregarLibro() {

      this.enviado = true

      if (
        this.nuevoLibro.titulo &&
        this.nuevoLibro.autor &&
        this.nuevoLibro.categoria
      ){

        this.libros.push({

          titulo: this.nuevoLibro.titulo,
          autor: this.nuevoLibro.autor,
          categoria: this.nuevoLibro.categoria,
          disponible: true

        })

        this.nuevoLibro.titulo = ""
        this.nuevoLibro.autor = ""
        this.nuevoLibro.categoria = ""
        this.nuevoLibro.descripcion = ""

        this.enviado = false
      }
    },

    eliminarLibro(index) {
      this.libros.splice(index, 1)
    }
  }
}
</script>

<style>
form {
  margin: 20px auto;
  width: 250px;
}

input, select, textarea {
  display: block;
  width: 100%;
  margin: 10px 0;
  padding: 8px;
}

.preview {
  background: #f8f9fa;
  padding: 10px;
  border-radius: 6px;
  width: 250px;
  margin: 10px auto;
}

.error {
  border: 2px solid red;
}

.link-libro {
  text-decoration: none;
  color: inherit;
  display: block;
}
</style>