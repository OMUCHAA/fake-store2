<template>
	<div class="bg-purple-600 w-full fixed top-0 z-10">
		<nav class="bg-purple-700 grid md:grid-cols-3 sm:grid-cols-2 text-white sm:p-2 md:p-2 w-full place-items-center">
			<p class="text-[24px] font-semibold"><span class="text-purple-950">OMUCHA</span> STORE</p>
			<ul class="flex">
				<li class="mr-4 text-sm"><a href="#Home">Home</a></li>
				<li class="mr-4 text-sm"><a href="#Shop">Shop</a></li>
				<li class="mr-4 text-sm"><a href="#About">About</a></li>
				<li class="mr-4 text-sm"><a href="#Contact">Contact</a></li>
			</ul>
			<div class="flex gap-6 cursor-pointer">
				<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"
					class="size-6">
					<path stroke-linecap="round" stroke-linejoin="round"
						d="M15.75 6a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0ZM4.501 20.118a7.5 7.5 0 0 1 14.998 0A17.933 17.933 0 0 1 12 21.75c-2.676 0-5.216-.584-7.499-1.632Z" />
				</svg>
				<div class="flex place-items-center">
					<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
						stroke="currentColor" class="size-6">
						<path stroke-linecap="round" stroke-linejoin="round"
							d="M2.25 3h1.386c.51 0 .955.343 1.087.835l.383 1.437M7.5 14.25a3 3 0 0 0-3 3h15.75m-12.75-3h11.218c1.121-2.3 2.1-4.684 2.924-7.138a60.114 60.114 0 0 0-16.536-1.84M7.5 14.25 5.106 5.272M6 20.25a.75.75 0 1 1-1.5 0 .75.75 0 0 1 1.5 0Zm12.75 0a.75.75 0 1 1-1.5 0 .75.75 0 0 1 1.5 0Z" />
					</svg>
					<span>0</span>
				</div>
			</div>
		</nav>
		<div class="mt-4 text-white place-items-center sm:p-4 md:p-4">
			<p class="font-semibold text-[30px]">Shop</p>
			<p class="text-[18px]">Discover our latest products</p>
		</div>
	</div>
	<div class="sm:flex md:flex pt-[167px] sm:pt-48 md:pt-40">

		<div
			class="grid place-content-center w-full md:w-[25%] shadow md:top-52 sm:top-[210px] sm:w-[30%] p-4 md:fixed sm:fixed">
			<div class="flex place-items-center">
				<input class="md:w-[75%] rounded p-[6px] sm:w-[75%]" type="text" placeholder="Item Name"><button
					class="bg-white text-sm font-bold text-purple-800 p-2 rounded">Search</button>
			</div>

			<div id="category" class="place-items-center mt-4 shadow">
				<p class="font-bold mb-3 text-white bg-purple-800 rounded p-1 shadow cursor-pointer">Category</p>
				<p class="font-bold text-sm mb-3 text-purple-800 cursor-pointer">Clothing</p>
				<p class="font-bold mb-3 text-sm text-purple-800 cursor-pointer">Electronics</p>
				<p class="font-bold mb-3 text-sm text-purple-800 cursor-pointer">Books</p>
				<p class="font-bold mb-3 text-sm text-purple-800 cursor-pointer">Home</p>
			</div>
		</div>

		<div id="products" class="bg-neutral-200 w-full p-6 md:pl-72 sm:pl-52">
			<ul class="flex flex-wrap justify-center place-items-center gap-6">
				<li class="transition-transform duration-300 ease-in-out hover:scale-110 p-3 rounded md:h-72 md:w-64 sm:h-72 sm:w-56 shadow-md h-60 w-52" v-for="item in items">
					
						<img class="h-2/3 w-2/3 cursor-pointer" v-bind:src="item.image" alt="Product Image">
						<p class="text-sm font-bold text-purple-950">{{ item.title }}</p>
						<p class="text-lg font-bold text-purple-800">{{ item.price + '$' }}</p>
					
				</li>
			</ul>
		</div>
	</div>

</template>

<script>
import axios from 'axios';
export default {
	name: 'Store',
	data() {
		return {
			items: [],
		}
	},
	methods: {
		async fetchProducts() {
			const results = await axios.get('https://fakestoreapi.com/products');
			console.warn(results.data);
			this.items = results.data;
		}
	},
	mounted() {
		this.fetchProducts();
		const userInfo = localStorage.getItem('user-info');
		if (!userInfo) {
			this.$router.push({ name: 'SignupPage' });
		}
	}
}
</script>