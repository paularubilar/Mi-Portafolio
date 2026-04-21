<template>
    <footer class="footer">
      <div class="footer__container">
        <p class="footer__text">© 2026 - Paula Rubilar | Front-end Developer</p>
        <div class="footer__socials">
          <a href="#" class="footer__link" target="_blank">LinkedIn</a>
          <a href="#" class="footer__link" target="_blank">GitHub</a>
        </div>
      </div>
    </footer>
  </template>
  
  <style lang="scss">
  .footer {
    background-color: #5d4037; // Tono caoba que te gusta
    color: #f9f7f2;
    padding: 30px 0;
    margin-top: 50px;
    text-align: center;
  
    &__container {
      max-width: 1000px;
      margin: 0 auto;
    }
  
    &__socials {
      margin-top: 10px;
    }
  
    &__link {
      color: #a8dadc; // Verde agua nilo para resaltar
      text-decoration: none;
      margin: 0 10px;
      font-weight: bold;
      
      &:hover {
        text-decoration: underline;
      }
    }
  }
  </style>