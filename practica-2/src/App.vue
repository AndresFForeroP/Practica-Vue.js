<script setup>


// import { computed, ref } from 'vue';
// const userName = ref("Maria");
// const nameLength = computed(() => {
//   return userName.value.length
// }) ;

//  import ChildComponent from './components/ChildComponent.vue';


import { ref, watch } from 'vue';
const userName = ref({name: "Adrian"});
const setName = () => {
  userName.value.name = "Maria";
}
watch(userName, 
(newValue,oldValue) => {
  console.log("user name modified")
  console.log(newValue);
  console.log(oldValue);
},
{
  inmediate: true,
  deep: true
})

</script>

<template>
<!-- 
 <h1> slots </h1>

 <h2> Este es el componente padre</h2>

 <ChildComponent>
  <h3>Contenido desde el padre como slot</h3>
 </ChildComponent>

 <ChildComponent>
  <template v-slot:top>
    <h1>contenido para el slot top</h1>
  </template>
  <template v-slot:button>
    <h2>Contenido para el slot button</h2>
  </template>
 </ChildComponent>

 <ChildComponent></ChildComponent> -->


<!-- <input type="text" v-model="userName">
<h1>Computed | Propiedades computadas</h1>
<h2>hola {{ userName }}</h2>
<h3>Tu nolmbre tiene {{ nameLength }} letras</h3> -->


<h1>Watch | Vigilancia de cambios</h1>
<h2>Hola {{ userName.name }}</h2>
<button @click="setName">Cambiar de usuario</button>
</template>

<style>

</style>