<template>
     <nav class="navbar">
        <div class="navbar-menu">
          <ul>
          <a v-for="nav in navegacion" :key="nav.nombre":href="nav.enlace" class="nav-item" >{{nav.nombre}}</a>  

          </ul>
        </div>
     </nav>
</template>

<script setup>
import { ref } from 'vue';
const navegacion= ref([
  {id: 1, nombre: 'Educación', enlace: '#educacion'},
  {id: 2, nombre: 'Experiencia', enlace: '#experiencia'},
  {id: 3, nombre: 'Proyectos', enlace: '#proyectos'},
  {id: 4, nombre: 'Habilidades', enlace: '#habilidades'}
]);


</script>

<style scoped>
/* Colores utilizados:
   - Fondo Principal: #004D40 (Verde Oscuro, Teal/Hunter Green)
   - Texto Principal: #FFFFFF (Blanco)
   - Hover/Borde: #C6FF00 (Verde Lima Brillante)
*/

.navbar {
    /* Fondo principal: Verde Oscuro */
    background-color:transparent; 
    /* Color de texto predeterminado en la barra: Blanco */
    color: #FFFFFF; 
    padding: 0.5rem 1rem;
    align-items: center;
}
.navbar-item {
    /* Color de texto para elementos de la barra: Blanco */
    color: #FFFFFF; 
    text-decoration: none;
    margin-right: 1rem;
}
.navbar-menu {
    display: flex;
    justify-content: flex-end;
}
.nav-list{
    list-style: none;
}

/* Estilos de los enlaces de navegación */
a {
    /* Color de texto para los enlaces: Blanco */
    color: #FFFFFF; 
    /* Borde: Verde Lima Brillante */
    border: 1px solid #C6FF00; 
    border-radius: 5px;
    /* Elimina la subrayado de los enlaces */
    text-decoration: none; 
    transition: 0.4s;
    padding: 5px;
    margin: 0 5px; 
}

a:hover {
    /* Cambia el color de fondo al pasar el mouse: Verde Lima Brillante */
    background-color: #C6FF00; 
    /* Asegura que el texto siga siendo Oscuro (Negro) sobre el fondo de hover claro */
    color: #000000; 
}

@media (max-width: 768px) {
    .navbar-menu {
    display: flex;
    justify-content: flex-end;
    width: 100%;
}
}

</style>