<script>
export default {
	data() {
		return {
			count: 0,
		};
	},
	methods: {
		increase() {
			this.count++;
		},

		decrease() {
			this.count--;
		},
	},
};
</script>

<template>
	<main>
		<h1>Counter</h1>
		<span id="value">{{ count }}</span>
		<div class="button">
			<button @click="decrease()" id="decrease">-</button>
			<button @click="increase()" id="increase">+</button>
		</div>
	</main>
</template>

<style scoped>
main {
	text-align: center;
	background-color: #636262;
	padding: 20px;
	border-radius: 10px;
	display: flex;
	flex-direction: column;
	gap: 20px;
}

#value {
	font-size: 80px;
	font-weight: bold;
}

.button {
	display: flex;
	gap: 20px;
}

button {
	background-color: #505050;
	padding: 5px 30px;
	border-radius: 10px;
	cursor: pointer;
	font-size: 20px;
	color: #fff;
	border: none;
}

button:hover {
	background-color: #949393;
}
</style>
