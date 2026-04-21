<template>
  <div class="card">
    <div class="card__image-wrapper">
      <img :src="imagen" :alt="titulo" class="card__image">
    </div>

    <div class="card__body">
      <h3 class="card__title">{{ titulo }}</h3>
      <p class="card__description">{{ descripcion }}</p>
      <div class="card__tags">
        <span v-for="tag in tags" :key="tag" class="card__tag">
          {{ tag }}
        </span>
      </div>
    </div>
    <div class="card__actions">
      <a :href="link" target="_blank" class="card__link">
        Ver código en GitHub 
      </a>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProjectCard',
  props: {
    titulo: String,
    descripcion: String,
    tags: Array,
    link: String,
    imagen: String // NUEVA PROP
  }
}
</script>

<style lang="scss">
.card {
  display: flex;
  flex-direction: column;
  height: 100%;
  background-color: #ffffff;
  border-radius: 25px; // Mucho más redondeado
  border: none;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.03); /* Sombra muy suave */
  transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);

  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(212, 163, 115, 0.15); /* Brillo ocre al pasar */  }

  // Estilos de la nueva Imagen
  &__image-wrapper {
    height: 220px;
    overflow: hidden;
    border-radius: 25px 25px 0 0;
    /* Un ligero filtro sepia para que cualquier imagen combine con tu estética */
    filter: sepia(0.2) contrast(0.9);
  }

  &__image {
    width: 100%;
    height: 100%;
    object-fit: cover; // Escala la imagen profesionalmente
    object-position: top;
    filter: sepia(0.2) contrast(0.9);
  }

  &__body {
    padding: 20px;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
  }

  &__title {
    color: #5d4037; // Caoba
    margin-bottom: 12px;
    font-size: 1.25rem;
  }

  &__description {
    font-size: 0.95rem;
    color: #666;
    margin-bottom: 20px;
    line-height: 1.6;
  }

  &__tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  &__tag {
    background-color: var(--color-cuadro);
    color: var(--color-musgo);
    font-style: italic;
    font-family: var(--font-cuerpo);
    font-size: 0.8rem;
    border-radius: 20px;
    padding: 4px 12px;
  }

  &__actions {
    padding: 15px 20px;
    background-color: #fdfdfd;
    border-top: 1px solid #eee;
  }

  &__link {
    color: var(--color-musgo);
    text-decoration: none;
    font-weight: bold;
    font-size: 0.9rem;
    &:hover { color: var(--color-ocre); }
  }

  &__button {
    background-color: var(--color-musgo);
    border-radius: 30px; // Botón ovalado, más delicado
    text-transform: lowercase; // Se ve más sutil
    font-style: italic;
  }
}
</style>