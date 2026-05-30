<script setup>
import { ref } from 'vue';
import ChildComponent from './components/ChildComponent.vue';
const userName = ref("Adrian")

// const text = "Info desde variable en el padre"
// const myValue = ref("some value")
// let myCondition = true;
// const condition = true;
// const condition2 = true;
// const movies = ["pelicula 1", "pelicula 2", "pelicula 3"];
// const person = {
//   sex: "mujer",
//   age: 26
// }

// const animals = [
//   {
//     id: 1,
//     name: "dog",
//     img: "https://nypost.com/wp-content/uploads/sites/2/2022/12/worlds-cutest-dog-comp-1.jpg",
//   },
//   {
//     id: 2,
//     name: "cat",
//     img: "https://img.freepik.com/foto-gratis/lindo-gatito-domestico-sienta-ventana-mirando-fuera-ia-generativa_188544-12519.jpg",
//   },
//   {
//     id: 3,
//     name: "bird",
//     img: "https://media.cnn.com/api/v1/images/stellar/prod/190414090035-01-cassowary.jpg",
//   },
// ];
const displayName = ref("");
const setName = (e) => {
  displayName.value = e;
}
</script>

<template>
  <h2> hola {{ displayName }}</h2>
  <ChildComponent @login="setName"></ChildComponent>
  <!-- <h2>{{ myValue }}</h2>
  <input type="text" v-model="myValue">
  <h1 :class="myCondition ? 'highlight': 'red'">Hola a todos</h1>
  <h1 :class="{highlight : myCondition, red: true}">Hola mundo</h1>
  <h2 v-if="condition">La condicion se cumple</h2>
  <h2 v-else-if="condition2"> condicion 2</h2>
  <h2 v-else>No se cumple</h2>
  <h1>Renderizado de listas</h1>
  <div>
    <p v-for="movie in movies" :key="movie">{{ movie }}</p>
  </div>
  <h1>Renderizado de listas con index</h1>
  <div>
    <p v-for="(movie, index) in movies" :key="movie">{{ index +1 }} - {{ movie }}</p>
  </div>
  <h1>Renderizado de listas de objetos</h1>
  <div>
    <li v-for="(animal, index) in animals" :key="animal.id">
      {{ index +1 }} - {{ animal.name }}
      <img :src="animal.img" width="200">
    </li>
  </div>
  <h1>Props | Comunicacion Padre-Hijo</h1>
  <ChildComponent :msg="text" :person="person"></ChildComponent>
  <ChildComponent msg="Esta es otra info con el mismo componente"></ChildComponent>
  <ChildComponent :msg="text"></ChildComponent> -->

 
</template>

<style>
  .title{
    background-color: blue;
    color: white;
  }
  .highlight {
    background-color: black;
    color: yellow;
  }
  .red {
    color:red;
  }
  .child {
    border: 5px solid black;
  }
</style>