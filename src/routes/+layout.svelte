<script>
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head><link rel="icon"/></svelte:head>

<!-- TITLE -->
<h1 class="text-bold text-center uppercase text-2xl m-5"> <a href="/">Chess Openings</a></h1>

{@render children()}
