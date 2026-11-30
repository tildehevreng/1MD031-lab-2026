<template>
  <div class="burger-box">
    <div>
      <h3>{{ burger.name }}</h3>
      <img v-bind:src="burger.img" v-bind:alt="burger.name">
      <h4 v-if="burger.tag">{{ burger.tag }}</h4>
      <ul>
        <li v-if="burger.description">{{ burger.description }}</li>
        <li>{{ burger.kCal }} kcal</li>
        <li v-if="burger.lactose">Innehåller <span class="allergen">laktos</span></li>
        <li v-if="burger.gluten">Innehåller <span class="allergen">gluten</span></li>
        <li v-if="burger.legumes">Innehåller <span class="allergen">baljväxter</span></li>
      </ul>
    </div>

    <div class="order-controls">
      <button type="button" v-on:click="decreaseOrder">-</button>
      <span>Antal: {{ amountOrder }}</span>
      <button type="button" v-on:click="increaseOrder">+</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data : function(){
    return {
      amountOrder:0
    }
  },
  methods : {
    increaseOrder : function (){
      this.amountOrder += 1;
      this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrder
      });
    },
    decreaseOrder : function (){
      if  (this.amountOrder > 0){
        this.amountOrder -= 1;
        this.$emit('orderedBurger', {
          name: this.burger.name,
          amount: this.amountOrder
        });
      }
    }
  }
}
</script>

<style scoped>
.burger-box {
  background-color: #1e1e1e;
  border: 1px solid rgb(250, 194, 152);
  border-radius: 12px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}
.burger-box h3{
  margin-top:10px;
  font-size: 22px;
  color:rgb(250, 194, 152);
}
.burger-box img{
  width: 100%;
  height:320px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 12px;
}
.burger-box h4{
  color: #f5f5f5;
  font-size: 18px;
  font-weight: normal;
  line-height: 1.5;
  margin: 0 0 14px 0;
  min-height: 68px;
}
.burger-box ul {
  padding-left: 20px;
  color: #e5e3e3;
  line-height: 1.5;

}
.allergen {
  font-weight: bold;
  color:rgb(250, 194, 152); 
}
.order-controls {
  margin-top: 16px;
  padding-top: 10px;
  border-top: 1px solid rgb(250, 194, 152);  
  display:flex;
  align-items: center;
  justify-content: space-between;
}
.order-controls button{
  background-color: rgb(250, 194, 152);
  color: #000;
  border: none;
  border-radius: 8px;
  width: 40px;
  height: 40px;
  padding: 8px 12px;
  font-size: 16px;
  font-weight: bold;
  margin:0;
  cursor: pointer;
}
</style>