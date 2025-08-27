<template>
  <RouterView/>
</template>

<script>
  import LoginPage from './components/LoginPage.vue';
  import SignupPage from './components/SignupPage.vue';
  export default {
    components: {
      LoginPage,
      SignupPage
    }
  }
</script>

<style>
  body{
    font-family: Arial;
  }
</style>