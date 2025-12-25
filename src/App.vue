<template>
  <!-- <img alt="Vue logo" src="./assets/logo.png"> -->
  <div class="main">
    {{ $store.getters.total }}
    <br /><br />

    <AppProducts />
    <br /><br />

    {{ $store.state.cart }}

    <br><br>
    <br><br>

    {{ $store.state.user.first_name }} {{ $store.state.user.last_name }} <br>
    <button @click="updateUser()">
        Atualizar perfil
    </button>
    <br><br><br>


  </div>
</template>

<script>
import AppProducts from "@/components/Products/AppProducts.vue";

export default {
  name: "App",
  components: {
    AppProducts,
  },
  data() {
    return {};
  },
  methods: {
    updateUser() {
            const newUser = {
                first_name: 'Tiago',
                last_name: 'Matos',
                email: 'tiago@tiago.com'
            }
            // this.$store.commit('storeUser', newUser)
            this.$store.dispatch('storeUser', newUser).then(() => {
                console.log('terminou com sucesso');
            })
        }
  },
  created() {
    // console.log(this.$store.state.user);
  },
};
</script>

<style>
.carrinho-container {
  display: flex; /* Ativa o modo flex */
  flex-direction: column; /* Empilha os itens um embaixo do outro */
  align-items: flex-start; /* Alinha tudo à esquerda */
  width: 100%; /* Garante que o container ocupe a largura total */
}
/* #app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
  justify-content: left;
} */
</style>