<template>
  <div class="carousel">
    <button class="btn prev" @click="prevSlide">◀</button>
    <div class="carousel-window">
      <div class="carousel-track" :style="{ transform: `translateX(-${index * step}px)` }">
        <Item :products="items"/>
      </div>
    </div>
    <button class="btn next" @click="nextSlide">▶</button>
  </div>
</template>

<script>
import Item from './Item.vue'

export default {
  name: 'Carousel',
  components: { Item },
  props: ['products'],
  data() {
    return {
      index: 0,
      step: 0,
      items: this.products // ejemplo de data local
    }
  },
  mounted() {
    // calcular el ancho de un item al montar
    this.updateStep()
    window.addEventListener('resize', this.onResize)
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.onResize)
  },
  methods: {
    getItemStep() {
      const item = this.$el.querySelector('.item')
      if (!item) return 0
      const rect = item.getBoundingClientRect()
      const marginRight = parseInt(window.getComputedStyle(item).marginRight)
      console.log("margin" + marginRight)
      console.log("rect.width" + rect.width)
      return rect.width + marginRight
    },
    getVisibleItems() {
      return window.innerWidth <= 768 ? 1 : 3
    },
    getMaxIndex() {
      const totalItems = this.items.length
      console.log('TOTAL ITEMS', totalItems)
      const visible = this.getVisibleItems()
      return Math.max(0, totalItems - visible)
    },
    updateStep() {
      this.step = this.getItemStep()
    },
    nextSlide() {
      if (this.index < this.getMaxIndex()) {
        this.index++
      } else {
        this.index = 0
      }
    },
    prevSlide() {
      if (this.index > 0) {
        this.index--
      } else {
        this.index = this.getMaxIndex()
      }
    },
    onResize() {
      this.index = 0
      this.updateStep()
    }
  }
}
</script>

<style scoped>

  .carousel {
    height: 100%;
    width: 100%;
    display: flex;
    flex: 1;
    position: relative;
    align-items: center;
    justify-content: center;
    background-color: black;
  }

  .carousel-window {
    overflow: hidden;    
    background-color: yellow;
  }

  .carousel-track {
    display: flex;
    transition: transform 0.5s ease;
    height: 100%;
    width: 100%;
    /* background-color: aquamarine; */
    /* gap: 5px; */
    /* align-items: center; */
  }

  @media (max-width: 768px) {
      .carousel-window {
        width: 95%;
        height: 100%; /* ancho para mostrar 1 item */
      }
    }

    @media (min-width: 769px) {
      .carousel-window {
        width: 55%;           
        height: 100%;
      }
    }

</style>
