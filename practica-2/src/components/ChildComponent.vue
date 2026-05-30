<script setup>
import { ref } from 'vue';
const emit = defineEmits(["login"])
const userName = ref("Adrian");

const login = () =>{
    emit("login",userName.value)
}
// defineProps({
//     msg: String,
//     person: {
//         sex: String,
//         age: Number
//     }
// })
</script>

<template>
     <div class="child">
    <h2>Este es un componente hijo</h2>
    <p>Nombre de usuario : {{ userName }}</p>
    <button @click="login"> login</button>

  </div>
    <!-- <h2>Este es el componente hijo</h2>
    <p>{{ msg }}</p>
    <div>{{ person.sex }} - {{ person.age }}</div> -->
</template>