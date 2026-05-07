<script>
  export default {
    props: ['product'],
    setup(props) {
      // setup() receives props as the first argument.
    },
    computed: {
      dynamicBg() {
        return {
          '--background': `url(${this.product.background})`
        }
      }
    }
  }
</script>

<template>
    <div class="item">
      <div class="item-content" :style="dynamicBg">
        <div class="item-content__header">
          <img :src="`${product.brand}-logo.jpg`" alt="">
          <div class="item-content__header-text">
            <h2>{{ product.subtitle }}</h2>
            <h1>{{ product.title }}</h1>
          </div>
        </div>
        <div class="item-content__description">
          <div>
            <img :src="product.image" alt="">
          </div>
          <div class="item-content__description-right">
            <p>{{ product.description }}</p>
            <span>{{  product.extraDescription }}</span>
          </div>
        </div>
        <div class="item-content__footer">
          <div class="item-content__footer-left">
            <div class="item-content__footer-left__tag"><span>OFERTA</span></div>
            <span class="item-content__footer-left__offer">S/ {{ product.offerPrice }}</span>
            <span class="item-content__footer-left__price">P.Regular S/ {{ product.price }}</span>
          </div>
          <div class="item-content__footer-right">
            <img :src="product.imageMini" alt="">
          </div>
        </div>
      </div>
      
    </div>
</template>

<style lang="scss">
  .item {
    height: 100%;
    width: 100%;
    // background-color: red;
    margin: 0;
    // border: #333;
    // border-style: dotted;
    display: flex;
    align-items: center;
    justify-content: center;


    &-content {
      z-index: -1;
      height: 90%;
      width: 100%;
      background: var(--background) center/cover no-repeat;
      // background-color: pink;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      font-size: 16px;
      // border: #333;
      // border-style: dotted;

      // &::after {
      //   content: "";
      //   height: 90%;
      //   position: absolute;
      //   inset: 0;
      //   background-color: var(--color-producto);
      //   mix-blend-mode: multiply; /* mantiene textura y contraste */
      //   opacity: 0.2; /* ajusta intensidad del color */
      //   transition: background-color 0.3s ease;
      // }

      &__header {
      display: flex;
      flex-direction: column;
      flex: 1;
      width: 90%;
      justify-content: flex-end;
      // background-color: blue;
      img {
        width: 220px;
        height: 50px;
        margin-bottom: 10px;
      }

      &-text {
        // border: green 1px solid;
        background: rgba(0, 0, 0, 0.25);
        color: white;
        padding: 5px 5px 5px 20px;
      }

      h1 {
        font-size: 36px;
        font-weight: bold;
        line-height: 20px;
      }
      h2 {
        font-size: 24px;
        font-weight: 500;
        line-height: 15px;
      }

    }

    &__description {
      flex: 2;
      width: 100%;
      display: flex;
      flex-direction: row;
      justify-content: space-between;
      // background-color: green;
      align-items: center;
      color: white;
      img {
        width: 200px;
        height: 400px;
      }
      
      &-right {
        background: rgba(0, 0, 0, 0.25);
        display: flex;
        flex-direction: column;
        align-items: left;
        padding: 0 0px 15px 15px;
        p {
          font-size: 30px;
          font-weight: bold;
          text-transform: uppercase;
          line-height: 30px;
          white-space: pre-line;
          margin-bottom: 0px;
        }
        span {
          font-size: 28px;
          line-height: 30px;
        }
      }
    }

      &__footer {
        flex: 1;
        width: 100%;
        color: white;
        display: flex;
        flex-direction: row;
        justify-content: space-around;
        align-items: center;
        &-left {
          display: flex;
          flex-direction: column;
          &__tag {
            flex: 1;
            font-size: 25px;
            background-color: rgb(143, 45, 45);
            width: 140px;
            span {
              margin-left: 20px;
            }
          }
          &__offer {
            flex: 2;
            font-size: 50px;
          }
          &__price {
            flex: 1;
            font-size: 25px;
            text-decoration: line-through;
          }
        }
        &-right {

        }
      }
    }
  }

  @media (max-width: 768px) {
    .item {
      flex: 0 0 99%;
      height: 100%;

      &-content {
        height: 100%;

        &__header {
          h1 {
            font-size: 28px;
          }
          h2 {
            font-size: 20px;
            font-weight: 500;
            line-height: 15px;
          }
        }
      }
    }
  }
    
  @media (min-width: 769px) {
    .item {
      flex: 0 0 33%; 

      
    }
  }
</style>