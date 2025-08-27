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
				<h1 class="font-bold mb-2 text-purple-800">SignUP</h1>
				<input
					class="w-full text-sm font-serif border-2 p-[4px] pl-2 outline-[0.3px] outline-purple-600 text-purple-800"
					type="text" placeholder="Name" v-model="name" name="Name"><br><br>
				<input
					class="w-full text-sm font-serif border-2 p-[4px] pl-2 outline-[0.3px] outline-purple-600 text-purple-800"
					type="email" placeholder="Email" v-model="email" name="Email"><br><br>
				<input
					class="w-full text-sm font-serif border-2 p-[4px] pl-2 outline-[0.3px] outline-purple-600 text-purple-800"
					type="password" placeholder="Password" v-model="password" name="Password">
				<button @click="newUser" type="submit"
					class="w-full bg-purple-700 text-sm rounded p-[4px] mt-4 text-white font-bold">Register</button>
					<p class="font-bold text-red-500 text-xl" v-if="errorMeso == true">Invalid Input!</p>
				<div class="flex items-center justify-center">
					<p class="text-[12px] mt-4 place-content-center text-purple-900">You Already have an account? <router-link
							class="text-purple-950 underline" to="/login">Login</router-link></p>
				</div>
			</div>
		</div>
	</div>
</template>

<script>
import axios from 'axios';
export default {
	name: 'SignupPage',
	data() {
		return {
			name: '',
			email: '',
			password: '',
			errorMeso: false
		}
	},
	methods: {
		async newUser() {
			try {
				if(!this.name || !this.email || !this.password) {
					this.errorMeso = true;
					return;
				}
				const response = await axios.post('http://localhost:3000/users', {
					name: this.name,
					email: this.email,
					password: this.password
				});
				if (response.status === 201) {
					localStorage.setItem('user-info', JSON.stringify(response.data));
					this.$router.push({ name: 'LoginPage' });
				}else {
					this.errorMeso = true;
				}
			}catch (err) {
				console.warn(err.message);
				this.errorMeso = true;
			}
			
		}
	},
}
</script>