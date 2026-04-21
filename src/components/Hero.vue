<template>
  <section id="about" class="hero">
    <div class="hero__container">
      
      <div class="hero__profile">
        <div class="hero__image-wrapper">
          <img src="../assets/img/img paula.jpg" alt="Paula Rubilar" class="hero__image">
        </div>
      </div>

      <div class="hero__content">
        <div class="hero__header-box">
          <h1 class="hero__title">Paula Rubilar</h1>
          <p class="hero__subtitle">Front-end Developer</p>
        </div>

        <p class="hero__description">
          Apasionada por el <strong>"aprender haciendo"</strong>, me especializo en construir interfaces limpias y modulares. 
          Mi enfoque une la lógica de programación con mi interés por la biodiversidad y el diseño funcional, 
          buscando siempre crear soluciones con propósito y un código ordenado bajo la metodología BEM.
        </p>
        <div class="hero__actions">
          <a href="#projects" class="hero__button hero__button--primary">Ver proyectos</a>
          <a href="https://www.linkedin.com/in/paula-rubilar-983987191/" 
   target="_blank" 
   rel="noopener noreferrer" 
   class="hero__button hero__button--secondary">
   <i class="fab fa-linkedin"></i> Ver Perfil Profesional</a> 
        </div>
      </div>

    </div>
  </section>
</template>

<style lang="scss">
.hero {
  background: linear-gradient(135deg, #fcf9f5 0%, #f3ece2 100%);
  padding: 100px 20px;

  &__container {
    max-width: 900px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 40px;

    @media (max-width: 768px) {
      flex-direction: column;
      text-align: center;
    }
  }

  &__image-wrapper {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    overflow: hidden;
    border: 4px solid #f9f7f2; // Borde suave lino
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  }

  &__image {
    width: 100%;
    height: 100%;
    object-fit: cover; // Asegura que la foto no se deforme
  }

  // Cuadro Suave Elegante para Nombre y Cargo
  &__header-box {
    background-color: rgba(255, 255, 255, 0.6); // Fondo lino suave
    backdrop-filter: blur(5px); // Como el aire húmedo del bosque
    padding: 25px 40px;
    border-radius: 50px 5px 50px 5px; // Forma orgánica, no simétrica
    border: none;
    box-shadow: 0 10px 30px rgba(109, 76, 65, 0.05);

    @media (max-width: 768px) {
      display: block; // Ocupa todo el ancho en móvil
    }
  }

  &__title {
    font-family: var(--font-titulos);
    font-style: italic;
    color: var(--color-caoba);
    font-size: 2.8rem;
  }

  &__subtitle {
    font-family: var(--font-cuerpo);
    letter-spacing: 3px;
    color: var(--color-ocre);
    font-weight: 300;
  }

  &__description {
    line-height: 1.7;
    color: #555;
    margin-bottom: 30px;
    font-size: 1rem;
  }

  &__button {
    text-decoration: none;
    padding: 12px 24px;
    border-radius: 6px;
    font-weight: bold;
    margin-right: 15px;
    display: inline-block;
    transition: all 0.3s;

    &--primary {
      background-color: var(--color-musgo);
      color: white;
      border: none;
      &:hover { background-color: var(--color-ocre);
      transform: translateY(-2px);
     }
    }

    &--secondary {
      border: 2px solid #5d4037;
      color: #5d4037;
      &:hover { background-color: #5d4037; color: white; }
    }
  }
}
</style>