<script>
</script>

<template>
  <header>
    <div class="left">Kath MAKE UP</div>
    <div class="right">Catalogo de labiales 2026</div>
  </header>
</template>

<style lang="scss">
  header {
    position: fixed;       /* Hace que el header quede fijo */
    top: 0;                /* Lo coloca en la parte superior */
    left: 0;
    width: 100%;           /* Ocupa todo el ancho */
    height: 60px;          /* Altura aproximada */
    background-color: #fae4e4; /* Color de fondo */
    color: rgb(134, 108, 69);          /* Color del texto */
    text-align: center;    /* Centra el texto */
    line-height: 20px;     /* Alinea verticalmente el texto */
    display: flex;  
    justify-content: space-between;  
    align-items: center;
    z-index: 1000; 
    font-size: 20px;
    overflow: hidden;

    .left {
        margin-left: 10px;
    }

    .right {
        margin-right: 10px;
    }
  }
</style>