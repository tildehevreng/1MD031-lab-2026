<template>
  <div>
    <header>
      <h1>Välkommen till Tildurs Burgir</h1>
      <img src="/img/restaurang.2.png" alt="Restaurangmiljö">
    </header>

    <main>
      <hr>
      <section id="burgers">
        <h2>Välj burgare</h2>
        <p>Välj burgare från menyn nedan. Alla hamburgare serveras med pommes och valfri dryck.</p>
        <div class="wrapper">
          <Burger
            v-for="burger in burgers"
            v-bind:burger="burger"
            v-bind:key="burger.name"
            v-on:orderedBurger="addToOrder($event)"
          />
        </div>
      </section>

      <hr>
      <section id="contact">
        <h2>Kundinformation</h2>
        <p>Fyll i dina uppgifter som krävs för hemleverans nedan</p>
        <h3>Leveransinformation:</h3>
        <form class = "form-grid">
          <div>
            <p>
              <label for="fullname">Namn</label><br>
              <input type="text" id="fullname" v-model="fullName" required="required" placeholder="Fullständigt namn">
            </p>

            <p>
              <label for="email">E-mail</label><br>
              <input type="email" id="email" v-model="email" required="required" placeholder="E-mail address">
            </p>
          </div>
          <div>
            <p>
              <label for="payment">Betalningsmetod</label><br>
              <select id="payment" v-model="payment">
                <option value="swish" selected="selected">Swish</option>
                <option value="card">Bankkort</option>
                <option value="klarna">Klarna</option>
               <option value="applepay">Apple Pay</option>
              </select>
            </p>

            <p>Kön:<br>
              <input type="radio" id="male" v-model="gender" value="male">
              <label for="male">Man</label><br>

              <input type="radio" id="female" v-model="gender" value="female">
              <label for="female">Kvinna</label><br>

              <input type="radio" id="hen" v-model="gender" value="hen">
              <label for="hen">Annat</label><br>

              <input type="radio" id="undisclosed" v-model="gender" value="undisclosed" checked="checked">
              <label for="undisclosed">Vill ej ange</label>
            </p>
          </div>
        </form>
        <h3>Välj leveransadress på kartan nedan genom att klicka på den önskade platsen.</h3>
        <div id="map-container">
          <div id="map" v-on:click="setLocation">
            <div id="dots">
              <div v-bind:style="{ left: location.x + 'px', top: location.y + 'px'}">
                T
              </div>
            </div>
          </div>
        </div>
      </section>

      <button type="button" v-on:click="placeOrder">
        <img src="/img/order-icon.jpg" alt="Skicka" style="width: 20px;">
        Skicka beställning
      </button>
    </main>

    <hr>
    <footer>
      <p>&copy; 2026 TildursBurgir Online</p>
    </footer>
  </div>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

function MenuItem(name, url, kCal, gluten, lactose) {
  this.name = name;
  this.url = url;
  this.kCal = kCal;
  this.gluten = gluten;
  this.lactose = lactose;
}

const socket = io("localhost:3000");

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data() {
    return {
      burgers: menu,
      fullName: '',
      email: '',
      address: '',
      city: '',
      payment: 'swish',
      gender: 'undisclosed',
      orderedBurgers:{},
      location: {
        x: 0,
        y: 0
      }
    }
  },
  methods: {
    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    },
    setLocation: function(event){
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top
      };
      this.location = {
        x: event.clientX - 10 - offset.x,
        y: event.clientY - 10 - offset.y
      }
    },
    placeOrder: function() {
      if (!this.fullName || !this.email || Object.keys(this.orderedBurgers).length === 0) {
        alert("Fyll i namn, e-post och välj minst en burgare!");
        return;
      }
      console.log(
        "Namn:", this.fullName,
        "E-mail:", this.email,
        "Betalningsmetod:", this.payment,
        "Kön:", this.gender,
        "Beställda burgare:", this.orderedBurgers,
        "Plats:", this.location
      );
      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: {
          x: this.location.x,
          y: this.location.y,
        },
        orderItems: this.orderedBurgers,
        customerInfo: {
          name: this.fullName,
          email: this.email,
          payment: this.payment,
          gender: this.gender
        }
      });
    },
    getOrderNumber: function () {
      return Math.floor(Math.random()*1000000);
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Alfa+Slab+One&family=DM+Sans:wght@400;700&display=swap');
body {
    font-family:"DM Sans", serif;
    font-size: 18px;
    background-color: #030302;
    color: #222;
    margin: 0;
}
#burgers {
    background-color: rgb(1, 1, 1);
    color: rgb(250, 194, 152);
    border: 2px dashed rgb(248, 246, 246);
}
button {
    margin: 20px;
}
button:hover {
    background-color: #ff7438; 
    color: white;
    cursor: pointer;
}
section {
    margin: 20px;
    padding: 20px;
}
.wrapper {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-gap: 20px;
}
#contact {
    border: 2px dashed black;
}

p {
    color: rgb(113, 67, 27)
}

h1 {
    font-family: 'Alfa Slab One';
    font-size: 46pt;
}
main, header, footer {
    max-width: 100%;
    margin: 0 auto;
}
main {
    background-color: bisque;
}
header {
    position: relative;
    margin: 20px;
    height: 250px; 
    overflow: hidden;
}
header img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    opacity: 1;
}
header h1 {
    position: absolute;
    top: 50%; 
    left: 50%; 
    transform: translate(-50%, -50%); 
    width: 100%;
    text-align: center;
    margin: 0;
    color: rgb(255, 254, 254);
}
.form-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-gap: 90px;
    max-width: 750px;
}
input[type="text"],
input[type="email"],
select {
  width: 100%;
  padding: 10px 12px;
  margin-top: 6px;
  font-size: 16px;
  font-family: inherit;
  border: 1px solid #999;
  border-radius: 6px;
  box-sizing: border-box;
}
#map-container{
  width: 100%;
  height: 450px;
  overflow:scroll;
  border: 1px solid black;

}
#map {
  position: relative;  
  width: 1920px;
  height: 1078px;
  background: url("/img/polacks.jpg");
  cursor: crosshair; 
} 
</style>
