<template>
  <header>
        <h1>Hurger Bouse</h1>
    </header>
    <main>
        <section class="welcome">
        <h3>
            Select your burger
        </h3>
        <p>
            This is where you should (and must) choose your burger
        </p>
        </section>

        <section class="burgers">
          <Burger v-for="burger in menu"
            v-bind:burger="burger"
            v-bind:key="burger.name"/>
        </section>

        <section class="order">

            <h3>
                Customer details
            </h3>
            <p>
                Enter sensitive information
            </p>
            <h4>
                Delivery information
            </h4>
            <form>
                <div>
                    <label for="fullname">Full Name</label><br>
                    <input type="text" v-model="fullname" id="fullname" required="required" placeholder="First- and Last name">

                    <label for="email">E-mail</label><br>
                    <input type="email" v-model="email" id="email" required="required" placeholder="E-mail adress">

                    <label for="street">Street</label><br>
                    <input type="text" v-model="street" id="street" required="required" placeholder="Street name">

                    <label for="houseNumber">House</label><br>
                    <input type="number" v-model="houseNumber" id="houseNumber" required="required" placeholder="House number">
                </div>
                <div class="payment">
                    <label for="payment">Payment options</label><br>
                    <select id="payment" v-model="payment">
                        <option>Debit card</option>
                        <option>Credit card</option>
                        <option>Apple pay</option>
                        <option>Klarna</option>
                        <option>Cash</option>
                    </select>
                </div>
                <div>
                    <label for="gender">Gender</label><br>
                    <input type="radio" v-model="gender" value="male"> Male<br>
                    <input type="radio" v-model="gender" value="female"> Female<br>
                    <input type="radio" v-model="gender" value="non-binary"> Non-binary<br>
                    <input type="radio" v-model="gender" value="undisclosed"> Undisclosed<br>
                </div>
            </form>
            <button type="button" value="Send" v-on:click="placeOrder">
                <img src="/img/checkmark.png.webp"> Place order
            </button>
        </section>
    </main>
    <hr>
    <footer>
        &copy; 2026 Super duper burger house
    </footer>
<div>
    <div id="map" v-on:click="addOrder">
    click here
    </div>
</div>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import menu from '../assets/menu.json'
import io from 'socket.io-client'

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
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      menu: menu,
      fullname: "",
      email: "",
      street: "",
      houseNumber: "",
      payment: "Klarna",
      gender: "undisclosed",
      orderedBurgers: 0,
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    placeOrder: function() {
      console.log(this.fullname, this.email, this.street, this.houseNumber, this.payment, this.gender)
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: event.clientX - 10 - offset.x,
                                           y: event.clientY - 10 - offset.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
    }
  }
}
</script>

<style>

.burger img{
  height: 250px;
  width:100%;
  object-fit: cover;
}
body {
  background-color: gray;
}

.burger {
  padding: 16px;
  background-color: antiquewhite;
  border: 1px solid;
  margin-left: 10px;
  margin-right: 10px;
  flex: 1;
}

.burgers {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  border-style: dashed;
  margin-bottom: 30px;
  padding-top: 20px;
  padding-bottom: 20px;
  padding-left: 30px;
  padding-right: 30px;
}


.order {
  background-color: black;
  color: white;
  border-style: dashed;
  border-color: white;

}

.order h3, .order h4, .order p, .order form {
  margin-left: 20px;
}


body {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  margin: 0;
  font-family: arial;
}
p {
    color: red;
}
header {
  background-image: url("../img/polacks.jpg");
  background-size: cover;
  overflow: hidden;
  width: 100%;
  height: 250px;
  opacity: 0.5;
  font-family: 'Agbalumo';
}

header h1 {
  flex: 1;
  text-align: center;
  margin-top: 100px;

}

main {
  flex: 1;
}

footer {
  padding: 20px 40px;
  background-color: #2b2b2b;
  color: white;
  font-size: 14px;
}

input {
  display: block;
  margin-bottom: 15px;
}

input[type="radio"] {
  display: inline;
  margin-bottom: 5px;
}

.payment {
  margin-bottom: 10px;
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

.allergens {
  color: red;
}

.allergens span span{
  text-transform: uppercase;
  font-weight: bolder;
}

.welcome {
  text-align: center;
}

  #map {
    width: 300px;
    height: 300px;
    background-color: red;
  }
</style>
