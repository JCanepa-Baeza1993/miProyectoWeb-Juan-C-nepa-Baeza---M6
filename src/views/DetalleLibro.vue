<template>
    <div>
        <h2>Detalle del libro</h2>

        <div v-if="libro">

            <h3>{{ libro.titulo }}</h3>
            <p><strong>Autor:</strong> {{ libro.autor }}</p>
            <p><strong>Categoría:</strong> {{ libro.categoria }}</p>

            <p v-if="libro.disponible">
                Disponible
            </p>

            <p v-else>
                No disponible
            </p>
        </div>
    </div>
</template>

<script>
export default {
    name: "DetalleLibro",
    props: ["id"],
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
            ]
        }
    },

    computed: {
        libro() {
            return this.libros[this.id]
        }
    }
}
</script>