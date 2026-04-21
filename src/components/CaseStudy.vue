<template>
  <section class="case-study">
    <div class="case-study__container">
      <article class="case-study__card">
        <header class="case-study__header">
          <h2 class="case-study__main-title">{{ tituloEstudio }}</h2>
          <div class="case-study__divider"></div>
        </header>
        
        <div class="case-study__body">
          <p class="case-study__text--journal">
            {{ contenido }}
          </p>
        </div>
      </article>
    </div>
  </section>
</template>

<script>
export default {
  name: 'CaseStudy',
  props: {
    tituloEstudio: {
      type: String,
      default: 'Estudio de Caso'
    },
    contenido: {
      type: String,
      required: true
    }
  }
}
</script>

<style lang="scss" scoped>
.case-study {
  padding: 40px 0; /* Un poco más compacto */
  display: flex;
  justify-content: center;

  &__container {
    width: 100%;
    max-width: 750px; /* Reduje el ancho para que las líneas no sean tan largas */
    padding: 0 20px;
  }

  &__card {
    background-color: #ffffff;
    padding: 40px;
    border-radius: 40px 5px; 
    box-shadow: 0 10px 30px rgba(109, 76, 65, 0.03);
    border: 1px solid var(--color-cuadro);
  }

  &__header {
    margin-bottom: 25px;
    text-align: center;
  }

  &__main-title {
    font-family: var(--font-titulos);
    color: var(--color-caoba);
    font-size: 1.8rem; /* Título un poco más discreto */
    font-style: italic;
    margin-bottom: 12px;
  }

  &__divider {
    width: 40px;
    height: 2px;
    background-color: var(--color-ocre);
    margin: 0 auto;
    opacity: 0.6;
  }

  /* Estilo de relato en cursiva */
  &__text--journal {
    font-family: var(--font-cuerpo);
    color: var(--color-texto);
    font-style: italic; /* Cursiva para el efecto relato */
    font-size: 0.95rem;  /* Letra más pequeña */
    line-height: 1.7;    /* Espaciado armónico */
    white-space: pre-line;
    text-align: center;  /* El relato centrado suele verse muy elegante */
    opacity: 0.9;        /* Un toque más suave */
    letter-spacing: 0.3px;
  }
}

@media (max-width: 768px) {
  .case-study__card {
    padding: 25px;
  }
  .case-study__main-title {
    font-size: 1.5rem;
  }
}
</style>