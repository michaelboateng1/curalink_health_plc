<script>
	import { Button } from 'flowbite-svelte';
	import { ArrowRightOutline, PlaySolid } from 'flowbite-svelte-icons';
	import reserchImage from '$lib/assets/images/heroImages/research-7116736_1280.jpg';
</script>

<section
	class="container mx-auto mt-40 flex flex-col-reverse items-center justify-around gap-20 px-5 py-10 sm:flex-row"
>
	<div class="space-y-5 text-center">
		<h2
			class="leading-non text-2xl font-extrabold tracking-tight text-[#078585] capitalize sm:text-4xl"
		>
			Why Choose Curalink Health PLC
		</h2>
		<p>Let us show you why Curalink Health PLC is the best in Healcare services.</p>
		<a href="/about"
			><Button
				size="xl"
				color="primary"
				class="mr-3 inline-flex cursor-pointer items-center justify-center"
				>About us<ArrowRightOutline size="md" class="-mr-1 ml-2" /></Button
			></a
		>
	</div>
	<div class="relative max-w-[600px] drop-shadow-xl">
		<div
			class="absolute top-2 left-2 -z-20 h-full w-full rounded-xl bg-[#078585] md:top-4 md:left-4"
		></div>
		<div class=" h-full w-full overflow-hidden rounded-xl">
			<img src={reserchImage} alt="Lab" class="h-full w-full object-cover" />
		</div>
	</div>
</section>
