<template>
  <!--<RouterView/>-->
  <Store/>
</template>

<script>
  //import LoginPage from './components/LoginPage.vue';
  //import SignupPage from './components/SignupPage.vue';
  import Store from './components/Store.vue';
  export default {
    components: {
      //LoginPage,
      //SignupPage
      Store
    }
  }
</script>

<style>
  body{
    font-family: Arial;
  }
</style>