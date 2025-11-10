<script setup>
import icono1 from '/src/assets/compu.svg';
import icono2 from '/src/assets/compu.svg';
import icono3 from '/src/assets/compu.svg';
import icono4 from '/src/assets/compu.svg';

import { ref } from 'vue';
const titulo = 'Desarrollador Full Stack Jr. (Trainee)';
const fecha = 'Enero 2025 – Julio 2025';
const experiencias = ref([
    { id: 1, src: icono1, parrafo: 'Participé en el desarrollo de componentes reutilizables en el Frontend (React/Vue), asegurando la adhesión a los estándares de codificación y diseño definidos por el equipo.' },
    { id: 2, src: icono2, parrafo: 'Realicé la integración y manejo de bases de datos (MongoDB/PostgreSQL) para nuevas funcionalidades.' },
    { id: 3, src: icono3, parrafo: 'Gestioné el control de versiones del código fuente utilizando Git y GitHub/GitLab, incluyendo branching, merging y resolución de conflictos.' },
    { id: 4, src: icono4, parrafo: 'Trabajé en la optimización de la experiencia del usuario en el Frontend, asegurando que los componentes fueran compatibles con diferentes navegadores.' },
]);
</script>

<template>
    <div class="card experiencia-card">
        <div class="header-info">
            <h3 class="titulo">{{ titulo.toLocaleUpperCase() }}</h3>
            <p class="fecha">🗓 {{ fecha }}</p>
        </div>
        <ul class="listado">
            <li class="item" v-for="experencia in experiencias" :key="experencia.id">
                <div class="icon-wrapper">
                    <img class="imagen-svg" :src="experencia.src" width="30" height="30" :alt="experencia.parrafo">
                </div>
                <p class="parrafo-experiencia">{{ experencia.parrafo }}</p>
            </li>
        </ul>
    </div>
</template>

<style scoped>
/* Colores: Fondo Oscuro #1C2934, Acento Coral #FF6F61, Texto Claro #ECEFF1 */

/* --- Contenedor Principal (Card) --- */
.experiencia-card {
    background-color: #1C2934; 
    border-radius: 15px;
    padding: 2.5rem; 
    box-shadow: 0 8px 15px rgba(0, 0, 0, 0.4);
    max-width: 800px;
    margin: 20px auto;
}

/* --- Títulos y Fecha --- */
.header-info {
    border-bottom: 2px solid rgba(255, 255, 255, 0.1);
    padding-bottom: 15px;
    margin-bottom: 25px;
}

.titulo {
    font-size: 1.8rem;
    font-weight: 700;
    color: #ECEFF1; 
    margin-bottom: 5px;
    letter-spacing: 1px;
}

.fecha {
    font-size: 1rem;
    font-weight: 500;
    color: #FF6F61; 
    margin-bottom: 0;
}

/* --- Listado de Experiencias --- */
.listado {
    display: flex;
    flex-direction: column;
    list-style: none;
    padding: 0;
    margin: 0;
}

.item {
    display: flex;
    align-items: flex-start;
    padding: 15px 0;
    gap: 15px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08); 
}
.item:last-child {
    border-bottom: none;
}

/* Wrapper para el icono */
.icon-wrapper {
    flex-shrink: 0;
    width: 45px;
    height: 45px;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: #384C62; 
    border-radius: 50%;
    border: 2px solid #FF6F61;
    /* Cursor para indicar interactividad */
    cursor: pointer; 
    /* Transición para efectos hover suaves */
    transition: all 0.3s ease-in-out;
}
/* Efecto hover en el wrapper: un ligero crecimiento y cambio de color */
.icon-wrapper:hover {
    transform: scale(1.1);
    background-color: #FF6F61; /* Cambia a coral en hover */
    border-color: #ECEFF1; /* Borde más claro en hover */
}


.imagen-svg {
    filter: invert(1); /* Si los SVGs son oscuros, invertirlos a blanco */
    /* Animación de carga (fade-in) */
    animation: fadeIn 1s ease-out forwards;
    /* Transición para efectos hover suaves en la imagen (ej: rotación) */
    transition: transform 0.3s ease-in-out;
}

/* Efecto de rotación al hacer hover directamente sobre la imagen (o su wrapper) */
.icon-wrapper:hover .imagen-svg {
    transform: rotate(360deg); /* Rotación completa */
}


.parrafo-experiencia {
    font-size: 1rem;
    line-height: 1.6;
    color: #B0BEC5; 
    margin: 0;
    padding-top: 5px; 
}

/* --- Keyframes de Animación --- */

/* Animación de Fade-in para los iconos al cargar */
@keyframes fadeIn {
    0% {
        opacity: 0;
        transform: translateY(10px);
    }
    100% {
        opacity: 1;
        transform: translateY(0);
    }
}


</style>