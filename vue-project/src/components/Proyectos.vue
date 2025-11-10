<script setup>
import proyecto1 from '/src/assets/laptop.svg';
import proyecto2 from '/src/assets/chart.svg';
import proyecto3 from '/src/assets/calendar.svg';


// Este componente muestra una galería de proyectos con información sobre cada proyecto
import { ref } from 'vue';
//.ref es una función que se utiliza para crear una referencia reactiva en Vue 3
var misProyectos = ref([]);
//.value es una propiedad que se utiliza para acceder al valor de una referencia reactiva en Vue 3
misProyectos.value = ([
    //esto es un array de objetos que contiene información sobre los proyectos
    {
        id: 1,
        src: proyecto1,
        titulo: "Plataforma de E-commerce Modular (2024)",
        descripcion: "Diseño responsive completo con filtros de búsqueda por categoría, precio y valoración.",
        projectoLink: "https://www.google.com.ar",
        githubLink: "https://github.com/usuario/proyecto"
    },
    {
        id: 2,
        src: proyecto2,
        titulo: "Aplicación de Gestión de Proyectos (2023)",
        descripcion: "Implementación de la interfaz principal con tableros (Kanban)",
        projectoLink: "https://www.google.com.ar",
        githubLink: "https://github.com/usuario/proyecto"
    },
    {
        id: 3,
        src: proyecto3,
        titulo: "Sistema de Reservas de Turnos con Notificaciones (2022)",
        descripcion: "Un calendario interactivo que muestra la disponibilidad de horarios y permite al usuario seleccionar una fecha y hora.",
        projectoLink: "https://www.google.com.ar",
        githubLink: "https://github.com/usuario/proyecto"
    },
    
])

</script>
<template>
    <div class="galeria">
        <div class="proyecto" v-for="proyecto in misProyectos" :key="proyecto.id">
            <div class="img-wrapper">
                 <img :src="proyecto.src" :alt="proyecto.titulo" class="card-img">
            </div>
            <div class="proyecto-info">
                <h3>{{ proyecto.titulo }}</h3>
                <p>{{ proyecto.descripcion }}</p>
                <div class="proyecto-links">
                    <a :href="proyecto.projectoLink" class="btn-ver-mas" target="_blank" rel="noopener noreferrer">
                        Ver Proyecto
                    </a>
                    <a :href="proyecto.githubLink" class="btn-secundario github-link" target="_blank" rel="noopener noreferrer">
                        Código en GitHub
                    </a>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* Colores basados en el gradiente:
   - Primario (Fondo oscuro): #004D40 (Verde Bosque)
   - Secundario (Botón/Acento): #8BC34A (Verde Lima Claro)
   - Fondo Galería: Gradiente
*/

/* --- Galería Contenedor --- */
.galeria {
    width: 100%;
    /* Altura mínima para que el gradiente sea visible, usar 100vh si es el fondo de toda la página */
    min-height: 80vh; 
    display: flex;
    flex-wrap: wrap;
    gap: 30px; /* Más espacio entre tarjetas */
    padding: 40px 20px;
    justify-content: center;
    
    /* Gradiente y animación mantenidos */
    background: linear-gradient(-45deg, #004D40, #388E3C, #8BC34A, #DCEDC8);
    background-size: 400% 400%;
    animation: gradient 15s ease infinite;
}
@keyframes gradient {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

/* --- Tarjeta Individual de Proyecto --- */
.proyecto {
    display: flex;
    flex-direction: column;
    /* Ancho fijo para consistencia, o usar flex-basis: 300px; */
    width: 300px; 
    border-radius: 12px;
    overflow: hidden;
    /* Fondo Blanco para contraste */
    background-color: #ffffff;
    
    /* Sombra profesional y elegante */
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
    
    /* Efecto de transición para el hover */
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    
    /* Eliminar list-style, ya que se usó <li> */
    list-style: none;
    margin: 0;
}

/* Efecto Hover: Elevar y aumentar sombra */
.proyecto:hover {
    transform: translateY(-5px); /* Se eleva ligeramente */
    box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3); /* Sombra más pronunciada */
}

/* --- Imagen del Proyecto --- */
.img-wrapper {
    background-color: #f0f0f0; /* Fondo sutil para la imagen */
    padding: 30px 10px;
    height: 180px;
    display: flex;
    justify-content: center;
    align-items: center;
}
.card-img {
    width: 120px !important; /* Más grande y con !important para anular estilos previos */
    height: auto;
    object-fit: contain;
    transition: transform 0.3s;
}
.proyecto:hover .card-img {
    transform: scale(1.05); /* Zoom ligero en la imagen al hacer hover */
}

/* --- Información del Proyecto --- */
.proyecto-info {
    padding: 20px;
    text-align: left; /* Alineamos el texto a la izquierda para mejor lectura */
    flex-grow: 1; /* Permite que este div ocupe el espacio restante */
}

.proyecto-info h3 {
    margin: 0 0 8px 0;
    font-size: 1.25em;
    font-weight: 700;
    color: #004D40; /* Título en Verde Oscuro */
}

.proyecto-info p {
    margin: 0;
    font-size: 0.95em;
    color: #666;
    line-height: 1.4;
    min-height: 40px; /* Asegura que la tarjeta no salte si la descripción es corta */
}

/* --- Enlaces y Botones --- */
.proyecto-links {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 20px;
}

/* Botón Primario: Ver Proyecto */
.btn-ver-mas {
    background-color: #004D40; /* Color primario: Verde Oscuro */
    color: #fff;
    padding: 12px;
    border-radius: 6px;
    text-decoration: none;
    transition: background-color 0.3s, transform 0.2s;
    font-weight: 600;
    text-align: center;
}
.btn-ver-mas:hover {
    background-color: #388E3C; /* Verde un poco más claro en hover */
    transform: translateY(-1px);
}

/* Botón Secundario: GitHub */
.btn-secundario {
    background-color: transparent;
    color: #004D40; /* Texto en Verde Oscuro */
    border: 2px solid #8BC34A; /* Borde con el color de acento */
    padding: 10px 12px;
    border-radius: 6px;
    text-decoration: none;
    font-size: 0.95em;
    font-weight: 500;
    transition: background-color 0.3s, color 0.3s;
    text-align: center;
}

.github-link:hover {
    background-color: #8BC34A; /* Relleno con el color de acento en hover */
    color: #004D40; /* Texto en Verde Oscuro */
    text-decoration: none;
}
</style>