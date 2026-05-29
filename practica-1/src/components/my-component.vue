<template>
    <div>
        <h1>{{ message }}</h1>
        <button @click="changeMessage">Change Message</button>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                message: 'My Component'
            }
        },
        methods: {
            changeMessage() {
                this.message = 'Hello!'
            }
        }
    }
</script>