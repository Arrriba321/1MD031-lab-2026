<template>
  <header>
    <img src="/img/header.jpg" />
    <h1>Hurger Bouse</h1>
  </header>
  <main>
    <section class="welcome">
      <h3>Select your burger</h3>
      <p>This is where you should (and must) choose your burger</p>
    </section>

    <section class="burgers">
      <Burger
        v-for="burger in menu"
        v-bind:burger="burger"
        v-bind:key="burger.name"
        v-on:orderedBurger="addToOrder($event)"
      />
    </section>

    <section class="order">
      <div class="order-form">
        <h3>Customer details</h3>
        <p>Enter sensitive information</p>
        <h4>Delivery information</h4>
        <form>
          <div>
            <label for="fullname">Full Name</label><br />
            <input
              type="text"
              v-model="fullname"
              id="fullname"
              required="required"
              placeholder="First- and Last name"
            />
            <label for="email">E-mail</label><br />
            <input
              type="email"
              v-model="email"
              id="email"
              required="required"
              placeholder="E-mail adress"
            />
            <!-- <label for="street">Street</label><br>
              <input type="text" v-model="street" id="street" required="required" placeholder="Street name">
              <label for="houseNumber">House</label><br>
              <input type="number" v-model="houseNumber" id="houseNumber" required="required" placeholder="House number"> -->
          </div>
          <div class="payment">
            <label for="payment">Payment options</label><br />
            <select id="payment" v-model="payment">
              <option>Debit card</option>
              <option>Credit card</option>
              <option>Apple pay</option>
              <option>Klarna</option>
              <option>Cash</option>
            </select>
          </div>
          <div>
            <label for="gender">Gender</label><br />
            <input type="radio" v-model="gender" value="male" /> Male<br />
            <input type="radio" v-model="gender" value="female" /> Female<br />
            <input type="radio" v-model="gender" value="non-binary" /> Non-binary<br />
            <input type="radio" v-model="gender" value="undisclosed" /> Undisclosed<br />
          </div>
        </form>

        <button type="button" value="Send" v-on:click="placeOrder">
          <img src="/img/checkmark.png.webp" /> Place order
        </button>
      </div>
      <div class="mapSection">
        <h3>Please mark location of delivery</h3>
        <div class="mapArea">
          <div id="map" v-on:click="setLocation">
            <div v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }">
              T
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>
  <footer>&copy; 2026 Super duper burger house</footer>
</template>

<script>
import Burger from "../components/OneBurger.vue";
import menu from "../assets/menu.json";
import io from "socket.io-client";

const socket = io("localhost:3000");

/*function MenuItem(name, URL, kCal, allergens) {
  this.name = name;
  this.url = URL;
  this.kCal = kCal;
  this.allergens = allergens;
}

const burg1 = new MenuItem("Nasty Patty", "/img/nastypatty.jpeg", 20, "nuts")
const burg2 = new MenuItem("Real Burger", "/img/realburger.jpeg", 0, "gluten")
const burg3 = new MenuItem("Jhon", "/img/faceburger.jpeg", 801, "lactose")

const burgs = [burg1, burg2, burg3]*/

export default {
  name: "HomeView",
  components: {
    Burger,
  },
  data: function () {
    return {
      menu: menu,
      fullname: "",
      email: "",
      /*street: "",
      houseNumber: "",*/
      payment: "Klarna",
      gender: "undisclosed",
      orderedBurgers: {},
      location: { x: 0, y: 0 },
    };
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random() * 100000);
    },
    placeOrder: function () {
      console.log(
        this.fullname,
        this.email,
        /*this.street, this.houseNumber,*/ this.payment,
        this.gender
      );
      console.log(this.orderedBurgers);

      var total = 0;
      for (var name in this.orderedBurgers) {
        total += this.orderedBurgers[name];
      }

      if (!this.fullname || !this.email) {
        alert("Please enter name and email");
        return;
      }

      if (total === 0) {
        alert("No items selected");
        return;
      }

      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: { x: this.location.x, y: this.location.y },
        orderItems: this.orderedBurgers,
        customer: {
          name: this.fullname,
          email: this.email,
          payment: this.payment,
          gender: this.gender,
        },
      });
    },
    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    },
    setLocation: function (event) {
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top,
      };

      this.location = {
        x: event.clientX - 10 - offset.x,
        y: event.clientY - 10 - offset.y,
      };
    },
  },
};
</script>

<style>
.allergens {
  color: red;
}

.allergens span span {
  text-transform: uppercase;
  font-weight: bolder;
}

body {
  background-color: rgb(94, 41, 41);
}

body {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  margin: 0;
  font-family: arial;
}

.burgers {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  border-style: dashed;
  border-color: rgb(252, 115, 115);

  margin-bottom: 30px;
  padding-top: 20px;
  padding-bottom: 20px;
  padding-left: 30px;
  padding-right: 30px;
}

button {
  margin-top: 20px;
  margin-bottom: 20px;
  margin-left: 20px;
  background-color: white;
}

button:hover {
  background-color: blue;
  border-color: blue;
  color: white;
  cursor: pointer;
}

button img {
  height: 20px;
  width: 20px;
}

footer {
  padding: 20px 40px;
  background-color: #2b2b2b;
  color: white;
  font-size: 14px;
}

header {
  position: relative;
  width: 100%;
  height: 250px;
  font-family: "Agbalumo";
}

header h1 {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  margin: 0;
  color: white;
  font-family: "Agbalumo";
  font-size: 60px;
}

header img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  object-position: center bottom;
  opacity: 0.5;
}

input {
  display: block;
  margin-bottom: 15px;
}

input[type="radio"] {
  display: inline;
  margin-bottom: 5px;
}

main {
  flex: 1;
}

.mapArea {
  overflow: scroll;
  width: 1000px;
  height: 500px;
  position: relative;
}
.map-section h3 {
  color: white;
  margin-left: 10px;
}
#map {
  width: 1920px;
  height: 1078px;
  position: relative;
  background: url("/img/polacks.jpg");
}

#map div {
  position: absolute;
  background: black;
  color: white;
  border-radius: 10px;
  width: 20px;
  height: 20px;
  text-align: center;
}

.order {
  display: grid;
  grid-template-columns: 1fr 1000px;
  gap: 30px;
  background-color: black;
  color: white;
  border-style: dashed;
  border-color: rgb(252, 115, 115);
  padding: 20px;
  align-items: start;
}

.order h3,
.order h4,
.order p,
.order form {
  margin-left: 20px;
}

.payment {
  margin-bottom: 10px;
}

p {
  color: red;
}

.welcome {
  text-align: center;
}
</style>
