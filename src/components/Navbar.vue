<template>
  <nav class="navbar">
    <div class="navbar__container">
      <div class="navbar__logo">PR</div>

      <button class="navbar__toggle" @click="toggleMenu" aria-label="Abrir menú">
        <span class="navbar__toggle-icon"></span>
        <span class="navbar__toggle-icon"></span>
        <span class="navbar__toggle-icon"></span>
      </button>

      <ul class="navbar__menu" :class="{ 'navbar__menu--open': isMenuOpen }">
        <li class="navbar__item">
          <a href="#about" class="navbar__link" @click="closeMenu">Sobre mí</a>
        </li>
        <li class="navbar__item">
          <a href="#projects" class="navbar__link" @click="closeMenu">Proyectos</a>
        </li>
        <li class="navbar__item">
          <a href="#contact" class="navbar__link" @click="closeMenu">Contacto</a>
        </li>
      </ul>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'Navbar',
  data() {
    return {
      isMenuOpen: false
    }
  },
  methods: {
    toggleMenu() {
      this.isMenuOpen = !this.isMenuOpen;
    },
    closeMenu() {
      this.isMenuOpen = false;
    }
  }
}
</script>

<style lang="scss">
// Paleta: Caoba (#5d4037), Lino (#f9f7f2), Verde Nilo (#a8dadc)
.navbar {
  background-color: #ffffff;
  box-shadow: 0 2px 10px rgba(0,0,0,0.03);
  padding: 15px 0;
  position: sticky;
  top: 0;
  z-index: 1000;
  border-bottom: 1px solid rgba(0,0,0,0.05);

  &__container {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 20px;
  }

  &__logo {
    font-family: 'Lora', serif;
    font-weight: 800;
    font-size: 1.8rem;
    color: var(--color-caoba); // Caoba
    text-decoration: none;
    letter-spacing: -1px;
  }

  // Estilos del botón Hamburguesa
  &__toggle {
    display: none; // Oculto por defecto (escritorio)
    background: none;
    border: none;
    cursor: pointer;
    flex-direction: column;
    gap: 5px;
    padding: 5px;

    @media (max-width: 768px) {
      display: flex; // Visible en móviles
    }
  }

  &__toggle-icon {
    display: block;
    width: 25px;
    height: 3px;
    background-color: #5d4037; // Caoba
    border-radius: 3px;
    transition: all 0.3s ease;
  }

  // Estilos del Menú (Escritorio y Móvil)
  &__menu {
    list-style: none;
    display: flex;
    gap: 30px;
    margin: 0;
    transition: all 0.4s ease;

    // Configuración para Móvil (Desplegable)
    @media (max-width: 768px) {
      position: absolute;
      top: 100%; // Justo debajo del navbar
      left: 0;
      width: 100%;
      background-color: #ffffff;
      flex-direction: column;
      gap: 0;
      padding: 20px 0;
      box-shadow: 0 10px 15px rgba(0,0,0,0.05);
      border-top: 1px solid #eee;
      
      // Estado Oculto (Móvil)
      opacity: 0;
      visibility: hidden;
      transform: translateY(-10px);

      // Estado Abierto (Móvil)
      &--open {
        opacity: 1;
        visibility: visible;
        transform: translateY(0);
      }
    }
  }

  &__item {
    @media (max-width: 768px) {
      text-align: center;
      width: 100%;
    }
  }

  &__link {
    text-decoration: none;
    color: #769772;
    font-weight: 300;
    font-size: 1rem;
    transition: color 0.3s;
    padding: 10px 15px;
    display: block;

    &:hover {
      color: #00796b; // Verde Agua Nilo oscuro
    }

    @media (max-width: 768px) {
      padding: 15px;
      border-bottom: 1px solid #f9f9f9;
      &:hover { background-color: #f9f7f2; } // Fondo lino suave al pasar
    }
  }
}
</style>