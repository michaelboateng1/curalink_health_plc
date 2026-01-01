<script>
	import { Navbar, NavBrand, NavHamburger, NavUl, NavLi, Button } from 'flowbite-svelte';
	import curalinkLogo from '$lib/assets/images/curalink_health.png';
</script>

<header class="fixed top-0 left-0 z-20 w-full">
	<Navbar>
		<NavBrand href="/">
			<div class="h-[90px] w-32 overflow-hidden rounded-lg md:h-[90px] md:w-34 lg:h-[90px] lg:w-50">
				<img src={curalinkLogo} class="mr-3 h-full w-full object-cover" alt="Flowbite Logo" />
			</div>
		</NavBrand>
		<div class="flex items-center lg:order-2">
			<Button href="/" class="ml-2 hidden capitalize sm:block" color="secondary"
				>Partner with us</Button
			>
			<NavHamburger />
		</div>
		<NavUl class="spayce-y-0 rounded-lg border-2  border-[#03a194] bg-[#078585]">
			<NavLi href="/">Home</NavLi>
			<NavLi href="/">About us</NavLi>
			<NavLi href="/">Products</NavLi>
			<NavLi href="/">Our Services</NavLi>
			<NavLi href="/">Our Team</NavLi>
			<NavLi href="/">Contact us</NavLi>
		</NavUl>
	</Navbar>
</header>

<style>
	:global(nav ul li a) {
		color: white !important;
		transition:
			color 0.3s ease,
			background-color 0.3s ease;
		text-transform: capitalize;
	}

	:global(nav ul li a:hover) {
		color: #bafdf4 !important; /* secondary */
		background-color: transparent !important;
	}

	:global(nav ul) {
		padding: 5px 10px !important;
	}
</style>
