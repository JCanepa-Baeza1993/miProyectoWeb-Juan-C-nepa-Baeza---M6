<template>
    <div class="libro">

        <h3 class="titulo">
            {{ titulo }}
        </h3>

        <p class="dato">
            <span class="label">Autor:</span> {{ autor }}
        </p>

        <p class="dato">
            <span class="label">Categoría:</span> {{ categoria }}
        </p>

        <!-- Mostrar si está disponible -->
         <p 
           v-if="disponible" 
           class="estado disponible"
         >
            Disponible
         </p>

         <p 
           v-else 
           class="estado nodisponible"
         >
            No disponible
         </p>

    </div>

</template>

<script>
export default {
    name: "LibroItem",

    props: {
        titulo: String,
        autor: String,
        categoria: String,
        disponible: Boolean
    }
}
</script>

<style>
.libro {
    transition: transform 0.2s, box-shadow 0.2s;
    border: 1px solid #ddd;
    border-radius: 10px;
    padding: 20px;
    margin: 20px auto;
    width: 320px;
    background: white;
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.1);
}

.libro:hover {
    transform: translateY(-3px);
    box-shadow: 0 6px 14px rgba(0, 0, 0, 0.15);
    cursor: pointer;
}

.titulo {
    color: #2c3e50;
    font-size: 20px;
    margin-bottom: 15px;
}

.dato {
    margin: 6px 0;
    font-size: 15px;
}

.label {
    font-weight: bold;
    color: #34495e;
}

.estado {
    margin-top: 10px;
    font-weight: bold;
}

button {
    margin-top: 10px;
    padding: 8px 14px;
    background: #e74c3c;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #c0392b;
}

.disponible {
    color: green;
}

.nodisponible {
    color: red;
}
</style>