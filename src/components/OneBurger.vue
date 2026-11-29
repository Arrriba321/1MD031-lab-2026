<template>
  <article class="burger">
    <h3>{{burger.name}}</h3>
      <img :src="burger.img">
      <ul>
        <li>{{burger.kCal}} kCal</li>

        <li class="allergens">
          <span v-if="burger.lactose || burger.gluten">
            Contains:
            <span v-if="burger.lactose">Lactose </span>
            <span v-if="burger.gluten">Gluten </span>
          </span>
          <span v-else>Gluten and lactose free</span>
        </li>
        <div>
          <button v-on:click="decrease">-</button>
            {{ amountOrdered }}
          <button v-on:click="increase">+</button>
        </div>
      </ul>
  </article>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
    return {
      amountOrdered: 0,
    }
  },
  methods: {
    increase: function() {
      this.amountOrdered++;
    },
    decrease: function() {
      if (this.amountOrdered > 0) this.amountOrdered--;
    },
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.burger img{
  height: 250px;
  width:100%;
  object-fit: cover;
}
.burger {
  padding: 16px;
  background-color: antiquewhite;
  border: 1px solid;
  margin-left: 10px;
  margin-right: 10px;
  flex: 1;
}
</style>
