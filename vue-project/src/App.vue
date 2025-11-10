<script setup>
  import NavBar from './NavBar.vue';
  import DatosPersonales from './components/DatosPersonales.vue';
  import Educación from './components/Educación.vue';
  import Experiencia from './components/Experiencia.vue';
  import Proyectos from './components/Proyectos.vue';
  import Habilidades from './components/Habilidades.vue';
  import Intereses from './components/Intereses.vue';

</script>

<template>
  <header id="top">
    <!--Barra de navegación-->
    <NavBar />
    <DatosPersonales />

  </header>
  <main>
    <section id="educacion"><h2>Educación - Cursos</h2>
    <Educación/>
    </section>

    <section id="experiencia"><h2>Experiencia</h2>
      <Experiencia/>
    </section>

    <section id="proyectos"><h2>Proyectos</h2>
      <Proyectos/>
    </section>
    <section id="habilidades"><h2>Habilidades</h2>
      <Habilidades/>
    </section>
    <section id="intereses"><h2>Intereses</h2>
    <Intereses/>
    </section>

  </main>
  <footer>
     <a href="#top">Inicio</a>
        <p>© 2025 Maria Jose Sela - Portafolio web - UTN FRSR</p>
  </footer>
</template>

<style scoped>
footer {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2rem;
    font-size: 1.3rem;
}
</style>
