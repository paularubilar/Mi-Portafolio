<template>
  <div id="app">
    <Navbar />

    <main class="container">
      <Hero />

      <section id="projects" class="projects-section">
        <h2 class="projects-section__title">Mis Proyectos</h2>
        <div class="projects-grid">
          <ProjectCard 
            v-for="project in projects" 
            :key="project.id"
            :titulo="project.titulo"
            :descripcion="project.descripcion"
            :tags="project.tags"
            :link="project.link"
            :imagen="project.imagen"
          />
        </div>

        <CaseStudy 
        tituloEstudio="Estudio de Caso: Monitor de Biodiversidad"
        :contenido="miExperienciaTexto" 
      />
      </section>
<!--Seccion de contacto-->
<section id="contact" class="contact-section">
  <div class="contact-section__container">
    <h2 class="contact-section__title">¿Hablamos?</h2>
    <p class="contact-section__text">
      Actualmente estoy abierta a nuevas oportunidades y colaboraciones.
    </p>
    
    <div class="contact-section__links">
      <a href="mailto:tu-correo@gmail.com" class="contact-link">
        <i class="icon-email"></i> tu-correo@gmail.com
      </a>
      <a href="https://github.com/paularubilar" target="_blank" class="contact-link">
        <i class="icon-github"></i> github.com/paularubilar
      </a>
    </div>
  </div>
</section>

    </main>

    <Footer />
  </div>
</template>

<script>
// Importamos todos los componentes que creamos
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import ProjectCard from './components/ProjectCard.vue'
import Footer from './components/Footer.vue'
import CaseStudy from './components/CaseStudy.vue'

export default {
  name: 'App',
  components: {
    Navbar,
    Hero,
    ProjectCard,
    Footer,
    CaseStudy
  },
  data() {
    return {
            miExperienciaTexto: `Mi objetivo principal fue diseñar un sistema que procesara variables ambientales (como la calidad del suelo y métricas de crecimiento del Quillay o el Peumo) para entregar un índice de salud inmediato, resolviendo la dificultad de traducir procesos biológicos a una lógica de programación clara y reactiva.
Para lograrlo, utilicé JavaScript para el motor de cálculo y HTML5 semántico para asegurar una base sólida. Uno de los puntos que más cuidé fue la arquitectura del proyecto; apliqué la metodología BEM en todo mi CSS para garantizar que el código fuera modular y escalable. Esto no solo mejoró la estética del sitio, sino que permitió que la aplicación fuera totalmente responsiva, logrando que el registro de una especie sea un proceso eficiente que toma menos de un minuto desde cualquier dispositivo.
Este proyecto es el que mejor representa mi perfil porque demuestra mi capacidad para resolver problemas reales con un enfoque prolijo y profesional. A través de él, aprendí a abstraer lógica compleja y a valorar la importancia de un código limpio y mantenible. Lo elegí para mi portafolio porque refleja mi compromiso con la tecnología con propósito y mi habilidad para construir soluciones que no solo funcionen técnicamente, sino que aporten valor y conciencia sobre nuestro entorno natural.
`,
// Aquí centralizamos la información de tus trabajos
      projects: [
        {
          id: 1,
          titulo: 'Monitor de Biodiversidad',
          descripcion: 'Un sistema inteligente para evaluar la salud de la flora nativa, transformando métricas biológicas en índices de crecimiento.',
          tags: ['Vue.js', 'BEM', 'Lógica'],
          link: 'https://github.com/paularubilar/Bitacora-de-bosque-Proyecto-Modulo-4.',
          imagen: '/src/assets/img/Bitacora-de-bosque..png'
        },
        {
          id: 2,
          titulo: 'Alke Wallet',
          descripcion: 'Billetera digital interactiva desarrollada para la gestión de flujos de dinero y contactos de manera intuitiva.',
          tags: ['jQuery', 'Bootstrap', 'UI'],
          link: 'https://github.com/paularubilar/AlkeWallet',
          imagen: '/src/assets/img/AlkeWallet.png'
        },
        {
          id: 3,
          titulo: 'SmartBudget',
          descripcion: 'Landing page enfocada en finanzas personales, aplicando diseño responsivo y preprocesadores de estilos.',
          tags: ['SASS', 'Bootstrap', 'Responsive'],
          link: 'https://github.com/paularubilar/Landig-Page-M3',
          imagen: './src/assets/img/SmartBudget.png'
        }
      ]

    }
  }
}
</script>

<style lang="scss">
@import "./src/style.css";

/* Estilos globales y estructura principal */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: var(--color-fonfo); /* Un tono crema muy suave */
  color: var(--color-texto);
  -webkit-font-smoothing: antialiased;
}

h1, h2, h3 {
  font-family: var(--font-titulos);
  color: var(--color-caoba);
  font-weight: 700;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 20px;
}

.projects-section {
  padding: 60px 0;

  &__title {
    font-size: 2rem;
    color: #5d4037; /* Caoba */
    margin-bottom: 40px;
    text-align: center;
    position: relative;

    &::after {
      content: '';
      display: block;
      width: 50px;
      height: 3px;
      background-color: #a8dadc; /* Verde agua nilo */
      margin: 10px auto 0;
    }
  }
}

.projects-grid {
  display: grid;
  /* Esto crea columnas automáticas que se ajustan al tamaño de la pantalla */
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}

.contact-section {
  padding: 80px 0;
  background-color: var(--color-fondo);
  display: flex;             /* Activa Flexbox */
  flex-direction: column;    /* Organiza los elementos hacia abajo */
  align-items: center;       /* Centra horizontalmente */
  text-align: center;        /* Centra el texto de los párrafos */

  &__container {
    max-width: 600px;        /* Un ancho más corto ayuda a que se vea mejor centrado */
    margin: 0 auto;
  }

  &__links {
    display: flex;
    flex-direction: column;  /* O 'row' si prefieres los links uno al lado del otro */
    align-items: center;
    gap: 15px;
    margin-top: 30px;
  }
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
  color: var(--color-caoba);
  font-family: var(--font-cuerpo);
  transition: color 0.3s ease;

  &:hover {
    color: var(--color-ocre);
  }
}
</style>