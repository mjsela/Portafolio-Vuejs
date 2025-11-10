<script setup>
import linkedin from '/src/assets/linkedin_icon.svg';
import instagram from '/src/assets/instagram_icon.svg';
import github from '/src/assets/github_icon.svg';
import cv from '/src/assets/cv_resume_icon.svg';
import imagenPersonal from '/src/assets/Foto1.jpg';

const title = 'Maria Jose Sela';
const descripcion = 'Estudiante de Tecnicatura Universitaria en Programación - UTN Regional San Rafael';
const residencia = 'Malargüe, Mendoza, Argentina';
const presentacion = 'Hola, Bienvenido a mi portafolio de proyectos. Soy una desarrolladora web con experiencia en el desarrollo de aplicaciones web y móviles.';
const redesSociales = [
  { id: 1, name: 'linkedin', src: linkedin, url: 'https://www.linkedin.com/in/mar%C3%ADa-jos%C3%A9-sela/' },
  { id: 2, name: 'Instagram', src: instagram, url: 'https://www.instagram.com/mjselaalias/' },
  { id: 3, name: 'github', src: github, url: 'https://github.com/mjsela' },
  { id: 4, name: 'curriculum', src: cv, url: '' },
];
const telefono = '+54 9 2604-320053';
</script>

<template>
  <section class="datos-personales">
    <div class="card">
      <img :src="imagenPersonal" alt="Foto de perfil de María José Sela" class="imagen-perfil" width="150" height="150">
      <h1>{{ title }}</h1>
      <h2>{{ descripcion }}</h2>
      <p>{{ presentacion }}</p>
      <ul class="container-lista">
        <li v-for="red in redesSociales" :key="red.id">
          <a :href="red.url"><img class="icon-redsocial" :src="red.src" width="35rem" :alt="red.name"></a>
        </li>
      </ul>
      <h3>☎ Mi Teléfono personal: {{ telefono }}</h3>
      <h4>{{ residencia }}</h4>
    </div>
  </section>
</template>


<style scoped>
/* ESTILOS DE LA IMAGEN DE PERFIL (Mantenidos y pulidos) */
.imagen-perfil {
  width: 150px; 
  height: 150px;
  border-radius: 50%;
  display: block; 
  /* Margen inferior aumentado para separar el nombre */
  margin: 0 auto 20px auto; 
  border: 4px solid #FFEB3B; /* Borde más visible (Amarillo Brillante) */
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.3); /* Sombra más fuerte y profesional */
  object-fit: cover; 
}

/* --- Estilos de la Tarjeta (Esquema Magenta/Púrpura y Blanco) --- */

.card {
  /* Fondo mantenido en DarkMagenta */
  background-color: #E24A68; 
  /* Borde redondeado más suave */
  border-radius: 20px;
  /* Espaciado interno aumentado para un look más "aireado" */
  padding: 30px; 
  /* Tarjeta centrada y anclada a un ancho máximo para no estirarse demasiado */
  margin: 20px auto;
  max-width: 450px; 
  text-align: center;
  color: #ffffff; 
  /* Añadido un sutil gradiente o sombra para la propia tarjeta */
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.4); 
}

/* Tipografía y Jerarquía */
h1 {
  /* El nombre es más grande y pesado */
  font-size: 2.8rem;
  font-weight: 900; /* Extra bold */
  color: #ffffff; 
  margin-bottom: 5px; /* Menos espacio con el h2 para agrupar nombre y cargo */
  text-transform: uppercase;
}

h2 {
  /* Descripción de cargo/estudio más pequeña y menos pesada que el h1 */
  font-size: 1.1rem;
  font-weight: 400; 
  color: #f0f0f0; 
  margin-bottom: 25px; /* Más espacio para separar del párrafo de presentación */
}

p {
  font-size: 1.1rem;
  /* Peso normal para facilitar la lectura del bloque de texto */
  font-weight: 300; 
  /* Márgenes mejorados */
  margin-bottom: 30px; 
  line-height: 1.6; /* Espaciado de línea mejorado para legibilidad */
  color: #f0f0f0; 
}

/* Estilos para el contacto y residencia (h3, h4) */
h3, h4 {
  font-size: 1rem;
  font-weight: 500;
  color: #FFEB3B; /* Resaltamos el contacto y ubicación con el color de acento */
  margin-top: 15px;
  margin-bottom: 5px;
}
h4 {
    color: #f0f0f0; /* Color más sutil para la ubicación */
}

/* Lista de Redes Sociales (sin cambios importantes) */
.container-lista {
  display: flex;
  justify-content: center;
  list-style: none;
  padding: 10px 0;
  margin: 20px 0; /* Margen vertical para separar de los otros bloques */
  text-align: center;
}

.icon-redsocial {
  /* Fondo del icono para que se integre en el DarkMagenta de la tarjeta */
  background-color: rgba(255, 255, 255, 0.1); /* Fondo blanco transparente */
  border-radius: 50%;
  padding: 8px; /* Padding aumentado para un toque más grande */
  margin: 0 8px; 
  /* Sombra de resalte: Amarillo brillante */
  box-shadow: 0 0 8px rgba(255, 235, 59, 0.934);
}

.icon-redsocial:hover {
  background-color: #FFEB3B; /* Fondo al pasar el ratón: Amarillo brillante */
  box-shadow: 0 0 15px #FFEB3B; /* Sombra más intensa en hover */
}
</style>