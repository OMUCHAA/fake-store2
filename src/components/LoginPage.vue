<template>
  <div id="wrapper1" class="flex items-center justify-center">
    <div id="wrapper2" class="bg-purple-700 
	mt-20 p-12 
	rounded w-[70%] 
	sm:w-[70%] 
	md:w-[50%]">
      <div id="h1wrapper" class="mt-[-35px] mb-4 ml-[-30px]">
        <h1 class="text-white font-bold size-8">STORE</h1>
      </div>

      <div id="wrapper3" class="rounded bg-white ml-[-30px] p-3">
        <h1 class="font-bold mb-2 text-purple-800">Login</h1>
        <input
          class="w-full text-sm font-serif border-2 p-[4px] pl-2 outline-[0.3px] outline-purple-600 text-purple-800"
          type="email" placeholder="Email" name="Email" v-model="email"><br><br>
        <input
          class="w-full text-sm font-serif border-2 p-[4px] pl-2 outline-[0.3px] outline-purple-600 text-purple-800"
          type="password" placeholder="Password" name="Password" v-model="password">
        <button type="submit" @click="getUser"
          class="w-full bg-purple-700 text-sm rounded p-[4px] mt-4 text-white font-bold">Sign
          In</button>
        <p class="font-bold text-red-500 text-xl" v-if="errorMessage == true">Invalid Email or Password!</p>
        <div class="flex items-center justify-center">
          <p class="text-[12px] mt-4 place-content-center text-purple-900">You Don't have an acc? <router-link
              class="text-purple-950 underline" to="/register">Register Here</router-link></p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
export default {
  name: 'LoginPage',
  data() {
    return {
      email: '',
      password: '',
      errorMessage: false,
    }
  },
  methods: {

    async getUser() {
      try {
        //Check if fields are empty.
        if (!this.email || !this.password) {
          this.errorMessage = true;
          return;
        }

        //Send request to json server
        const result = await axios.get(`http://localhost:3000/users?email=${this.email}&password=${this.password}`);

        // Handle successful login
        if (result.status === 200 && result.data.length > 0) {
          localStorage.setItem('user-info', JSON.stringify(result.data[0]));
          this.$router.push({ name: 'Store' });
        } else {
          this.errorMessage = true;
        }
      } catch (err) {
        console.warn(err.message);
        this.errorMessage = true;
      }
    },
    mounted() {
      const userInfo = localStorage.getItem('user-info');
      if (userInfo) {
        this.$router.push({ name: 'Store' });
      }
    }
  }
}
</script>
