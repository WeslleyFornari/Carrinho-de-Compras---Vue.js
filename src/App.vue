<template>
  <!-- <img alt="Vue logo" src="./assets/logo.png"> -->
  <AppProducts/>
  <br><br>

  <!-- <button @click="updateUser()">
    Atualizar Perfil
  </button> -->
  

</template>

<script>

import AppProducts from '@/components/Products/AppProducts.vue'

export default {
  name: 'App',
  components: {
    AppProducts
  },
    data() {
      return {

      }
    },
    methods: {
      updateUser(){

        const newUSer = {
        first_name: 'Weslley',
        last_name: 'Fornari',
        email: 'weslley@snow.com'
      }
      this.$store.commit('storeUser', newUSer)

      }
    },
    created(){
      // console.log(this.$store.state.user);
     
    }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>