<template>
  <div id="app">
    <h1>Booklist</h1>

    <!-- Nombre del usuario -->
     <p class="usuario">
      Bienvenido {{ nombreUsuario }}
     </p>

     <!-- Contador -->
      <div class="contador">
        <p>Contador: {{ contador }}</p>

        <button @click="incrementar">
          +
        </button>

        <button @click="disminuir">
          -
        </button>
      </div>

    <nav>
      <router-link to="/">Inicio</router-link>
      <router-link to="/libros">Libros</router-link>
    </nav>

    <router-view />

  </div>
</template>

<script>
export default {
  name: "App",

  data() {
    return {
      nombreUsuario: "Juan",
      contador: 0
    }
  },

  methods : {
    incrementar() {
      this.contador++
    },

    disminuir() {
      this.contador--
    }
  }
}
</script>

<style>
body {
  background: #f4f6f8;;
}

#app {
  font-family: Arial;
  text-align: center;
}

.usuario {
  font-size: 18px;
  margin-bottom: 10px;
}

.contador {
  margin: 15px;
}

.contador button {
  margin: 5px;
  padding: 6px 10px;
  border: none;
  background: #42b983;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

.contador button:hover {
  background: #2c9f6f;
}

nav {
  margin: 20px;
}

nav a {
  margin: 10px;
  font-weight: bold;
  text-decoration: none;
  color: #2c3e50;
}

nav a.router-link-active {
  color: #42b983;
}
</style>
