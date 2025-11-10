<script setup>
import img1 from '/src/components/icons/js.svg';
import img2 from '/src/components/icons/python.svg';
import img3 from '/src/components/icons/html-css.svg';
import img4 from '/src/components/icons/java.svg';
import img5 from '/src/components/icons/sql.svg';
import img6 from '/src/components/icons/react.svg';
import img7 from '/src/components/icons/vue.svg';
import img8 from '/src/components/icons/node.svg';
import img9 from '/src/components/icons/django.svg';
import img10 from '/src/components/icons/bootstrap.svg';
import img11 from '/src/components/icons/git.svg';
import img12 from '/src/components/icons/docker.svg';
import img13 from '/src/components/icons/cypress.svg';
import img14 from '/src/components/icons/figma.svg';
import img15 from '/src/components/icons/visual.svg';
import img16 from '/src/components/icons/mongo.svg';
import img17 from '/src/components/icons/mysql.svg';
import img18 from '/src/components/icons/postgres.svg';
import img19 from '/src/components/icons/arg.svg';
import img20 from '/src/components/icons/eeuu.svg';

//Se importa ref de vue para poder usarlo
import { ref } from 'vue';
//Se crea un array de objetos con las habilidades
//Este es un array de objetos con habilidades que se pueden modificar o agregar
const habilidades = ref([
    {// Se crea un objeto con id, nombre y habilidades
        id: 1, nombre: 'Lenguajes de Programación', habilidades: [
            //Se crea un objeto con id, nombre, nivel e icono
            { id: 1, nombre: 'JavaScript', nivel: 'Básico', icono: img1 },
            { id: 2, nombre: 'Python', nivel: 'Básico', icono: img2 },
            { id: 3, nombre: 'HTML/CSS', nivel: 'Básico', icono: img3 },
            { id: 4, nombre: 'Java', nivel: 'Básico', icono: img4 },
            { id: 5, nombre: 'SQL', nivel: 'Básico', icono: img5 }
        ]
    },
    {
        id: 2, nombre: 'Frameworks y Librerías', habilidades: [
            /*{ id: 1, nombre: 'React.js', nivel: 'Básico', icono: img6 },*/
            { id: 2, nombre: 'Vue.js', nivel: 'Básico', icono: img7 },
            { id: 3, nombre: 'Node.js', nivel: 'Básico', icono: img8 },
            /*{ id: 4, nombre: 'Django', nivel: 'Básico', icono: img9 },
            { id: 5, nombre: 'Bootstrap', nivel: 'Básico', icono: img10 }*/
        ]
    },
    {
        id: 3, nombre: 'Herramientas y Software', habilidades: [
            { id: 1, nombre: 'Git', nivel: 'Básico', icono: img11 },
            /*{ id: 2, nombre: 'Docker', nivel: 'Intermedio', icono: img12 },
            { id: 3, nombre: 'Cypress', nivel: 'Intermedio', icono: img13 },
            { id: 4, nombre: 'Figma', nivel: 'Intermedio', icono: img14 },*/
            { id: 5, nombre: 'Visual Studio Code', nivel: 'Básico', icono: img15 }
        ]
    },
    {
        id: 4, nombre: 'Bases de Datos', habilidades: [
            /*{ id: 1, nombre: 'MongoDB', nivel: 'Avanzado', icono: img16 },*/
            { id: 2, nombre: 'MySQL', nivel: 'Básico', icono: img17 },
            /*{ id: 3, nombre: 'PostgreSQL', nivel: 'Intermedio', icono: img18 }*/
        ]
    },
    {
        id: 5, nombre: 'Idiomas', habilidades: [
            { id: 1, nombre: 'Español', nivel: 'Nativo', icono: img19 },
            { id: 2, nombre: 'Inglés', nivel: 'Avanzado (C1)', icono: img20 }
        ]
    }
]);

</script>


<template>
    <!--Este componente vue funciona de esta forma:-->
    <div class="skills-contenedor">
        <!--Se recorre el array habilidades con v-for y se asigna la key habilidad.id-->
        <div v-for="habilidad in habilidades" :key="habilidad.id" class="skills-categoria">
            <!--Se muestra el nombre de la habilidad-->
            <h3>{{ habilidad.nombre }}</h3>
            <ul class="skills">
                <!--Se recorre el array habilidades con v-for y se asigna la key habilidad.id-->
                <li v-for="habilidad in habilidad.habilidades" :key="habilidad.id" class="skill">
                    <!--Se muestra el icono de la habilidad y el nombre de la habilidad con su nivel-->
                    <img :src="habilidad.icono" :alt="habilidad.nombre">
                    <!--Se muestra el icono de la habilidad y el nombre de la habilidad con su nivel-->
                    <span>{{ habilidad.nombre }}: {{ habilidad.nivel }}</span>
                </li>
            </ul>
        </div>
    </div>

    <!-- <div class="skills-contenedor">
        <div class="skills-categoria">
            <h3>Lenguajes de Programación</h3>
            <ul class="skills">
                <li class="skill">
                    <img src="/src/components/icons/js.svg" alt="JavaScript">
                    <span>JavaScript: Avanzado</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/python.svg" alt="Python">
                    <span>Python: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/html-css.svg" alt="HTML/CSS">
                    <span>HTML/CSS: Avanzado</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/java.svg" alt="Java">
                    <span>Java: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/sql.svg" alt="SQL">
                    <span>SQL: Intermedio</span>
                </li>
            </ul>
        </div>

        <div class="skills-categoria">
            <h3>Frameworks y Librerías</h3>
            <ul class="skills">
                <li class="skill">
                    <img src="/src/components/icons/react.svg" alt="React.js">
                    <span>React.js: Avanzado</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/vue.svg" alt="Vue.js">
                    <span>Vue.js: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/node.svg" alt="Node.js">
                    <span>Node.js: Avanzado</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/django.svg" alt="Django">
                    <span>Django: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/bootstrap.svg" alt="Bootstrap">
                    <span>Bootstrap: Avanzado</span>
                </li>
            </ul>
        </div>

        <div class="skills-categoria">
            <h3>Herramientas y Software</h3>
            <ul class="skills">
                <li class="skill">
                    <img src="/src/components/icons/git.svg" alt="Git">
                    <span>Git: Avanzado</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/docker.svg" alt="Docker">
                    <span>Docker: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/cypress.svg" alt="Cypress">
                    <span>Cypress: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/figma.svg" alt="Figma">
                    <span>Figma: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/visual.svg" alt="Visual Studio Code">
                    <span>Visual Studio Code: Avanzado</span>
                </li>
            </ul>
        </div>

        <div class="skills-categoria">
            <h3>Bases de Datos</h3>
            <ul class="skills">
                <div class="skill">
                    <img src="/src/components/icons/mongo.svg" alt="MongoDB">
                    <span>MongoDB: Avanzado</span>
                </div>
                <div class="skill">
                    <img src="/src/components/icons/mysql.svg" alt="MySQL">
                    <span>MySQL: Intermedio</span>
                </div>
                <div class="skill">
                    <img src="/src/components/icons/postgres.svg" alt="PostgreSQL">
                    <span>PostgreSQL: Intermedio</span>
                </div>
            </ul>
        </div>

        <div class="skills-categoria">
            <h3>Idiomas</h3>
            <ul class="skills">
                <li class="skill">
                    <img src="/src/components/icons/arg.svg" alt="Español">
                    <span>Español: Nativo</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/eeuu.svg" alt="Inglés">
                    <span>Inglés: Avanzado (C1)</span>
                </li>
            </ul>
        </div>
    </div> -->
</template>

<style scoped>
/* Paleta de colores:
   - Fondo Principal: Gradiente Púrpura Oscuro
   - Acento/Sombra: #D1C4E9 (Lavanda Claro)
   - Fondo Tarjeta (skill): Blanco Sutil (#FFFFFF)
   - Texto Principal: #FFFFFF (Blanco)
   - Texto de Habilidad: #424242 (Gris Oscuro)
*/
.skills-contenedor {
    padding: 2.5rem;
    /* Fondo con gradiente de Púrpura Oscuro a Azul Profundo */
    background: linear-gradient(-45deg, #26023d, #4A148C, #673AB7, #B39DDB);
    min-height: 100vh;
}

.skills-categoria {
    margin-bottom: 30px;
}

.skills-categoria h3 {
    display: flex;
    justify-content: center; /* Centrado para un mejor diseño */
    margin-bottom: 15px;
    font-size: 1.8em;
    color: #FFFFFF; /* Texto blanco */
    font-weight: 700;
    padding-bottom: 5px;
    /* Subrayado con el color de acento Lavanda */
    border-bottom: 2px solid #D1C4E9;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.skills {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.skill {
    display: flex;
    justify-content: flex-start; /* Alineado a la izquierda */
    align-items: center;
    gap: 15px;
    /* Fondo de tarjeta blanco sólido (Alto Contraste) */
    background-color: #FFFFFF;
    padding: 0.8em 1.2em;
    border-radius: 10px;
    /* Sombra con el color de acento Lavanda */
    box-shadow: 0px 4px 15px rgba(209, 196, 233, 0.9);
    flex: 1 1 250px;
    max-width: 300px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.skill:hover {
    /* Fondo al pasar el ratón: Púrpura Profundo (del gradiente) */
    background-color: #4A148C;
    /* Sombra más brillante en hover */
    box-shadow: 0px 4px 20px #D1C4E9;
    transform: translateY(-3px);
}

.skill img {
    width: 35px;
    height: 35px;
    /* Aplicar un filtro si las imágenes son oscuras y necesitas que resalten sobre el fondo púrpura en hover */
    /* filter: invert(0); sobre fondo blanco */
    transition: filter 0.3s ease;
}

.skill:hover img {
    /* Si los iconos necesitan ser blancos en hover: */
     filter: invert(1);
}

.skill span {
    font-size: 1em;
    font-weight: 500;
    color: #424242; /* Texto Gris Oscuro sobre fondo blanco */
    flex-grow: 1;
    white-space: nowrap;
    transition: color 0.3s ease;
}

.skill:hover span {
    color: #FFFFFF; /* Texto Blanco sobre fondo púrpura en hover */
    /* Eliminado el cambio de font-size en hover para mayor estabilidad visual */
    font-weight: 600;
}

@media (max-width: 768px) {
    .skills-categoria h3 {
        justify-content: center;
    }

    .skill {
        justify-content: flex-start;
    }
}
</style>