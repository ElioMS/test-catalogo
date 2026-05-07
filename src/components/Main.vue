<script>
  import Carrousel from './Carrousel.vue'
  import products from '../assets/products.json'
  import CarrouselSwiper from './CarrouselSwiper.vue';

  export default {
    components: { Carrousel, CarrouselSwiper },
     data() {
      return {
        products: products
      }
    }
  }

</script>

<template>
  <main>
    <div class="title">
      <h1>Maybelline Super Stay Matte Ink</h1>
      <h2>Dale a tus labios un acabado mate saturado de hasta 16 horas de duracion</h2>
    </div>

    <div class="products">
      <CarrouselSwiper :products="products"/>
    </div>

  </main>
</template>

<style lang="scss">

  main {
    position: absolute;
    top: 60px;              /* justo debajo del header */
    left: 0;
    width: 100%;
    height: calc(100% - 60px); /* ocupa el resto de la pantalla */
    display: flex;
    flex-direction: column;

    .title {
      
      display: flex;
      flex: 0 0 15%;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      line-height: 0px;

      h1 {
        font-size: 45px;
      }
    }

    .products {
      display: flex;
      flex: 1;
      position: relative;
      align-items: center;
      justify-content: center;
    }

    .btn {
        position: absolute;
        top: 50%;
        transform: translateY(-50%);
        background: rgba(0,0,0,0.5);
        color: white;
        border: none;
        padding: 5px 10px;
        cursor: pointer;
        z-index: 10;
      }

      .btn.prev { left: 5px; }
      .btn.next { right: 5px; }

    

    /* Responsive: en pantallas pequeñas solo 1 item visible */
    @media (max-width: 768px) {
   
      .title {
        h1 {
        font-size: 25px;
        }
        h2 {
          font-size: 15px;
          line-height: 15px;
          text-align: center;
        }
      }
      
    }

    @media (min-width: 769px) {

    }
  }

</style>