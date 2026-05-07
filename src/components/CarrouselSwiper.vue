<template>

    <swiper
    :modules="modules"
    navigation
    class="custom-swiper"
    :breakpoints="{
      0: { slidesPerView: 1 },       // móviles
      768: { slidesPerView: 2 },     // tablets
      1024: { slidesPerView: 3 }     // desktop
    }"
    :space-between="1"
    @swiper="onSwiper"
    @slideChange="onSlideChange"
  >
    <swiper-slide  v-for="(product, i) in products" :key="i">
      <Item :product="product"/>
    </swiper-slide>
  
  </swiper>

</template>

<style lang="scss">
  :root {
    /* Color de las flechas de navegación */
    --swiper-navigation-color: white;
    /* Color de la paginación (viñetas) */
    --swiper-pagination-color: white;
  }

  .custom-swiper {
    width: 100%;
    height: 100%;
    // background-color: red;

    @media (min-width: 768px) {
    width: 80%;  // tablet
    }

    @media (min-width: 1024px) {
      width: 60%;  // desktop
    }

  }
</style>

<script>
  // Import Swiper Vue.js components
  import Item from './Item.vue'
  import { Navigation } from 'swiper/modules'
  import { Swiper, SwiperSlide } from 'swiper/vue';

  // Import Swiper styles
  import 'swiper/css';
  import 'swiper/css/navigation'

  export default {
    components: {
      Swiper,
      SwiperSlide,
      Item,
      Navigation
    },
    props: ['products'],
    data() {
      return {
        index: 0,
        step: 0,
      }
    },
    setup() {
      const onSwiper = (swiper) => {
        console.log(swiper);
      };
      const onSlideChange = () => {
        console.log('slide change');
      };
      return {
        onSwiper,
        onSlideChange,
        modules: [Navigation],
      };
    },
  };
</script>