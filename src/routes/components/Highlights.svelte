<script>
	import pillsImage from '$lib/assets/images/heroImages/pills-2770451_1280.jpg';
	import labImage from '$lib/assets/images/heroImages/lab-3498584_1280.jpg';
	import isolatedImage from '$lib/assets/images/heroImages/isolated-1188036_1280.png';
	import healthCareImage from '$lib/assets/images/heroImages/heroHealCareImage.jpg';
</script>

<section class="container mx-auto mt-40 grid grid-cols-1 gap-20 px-5 py-5 sm:grid-cols-2 sm:gap-0">
	<div
		id="cta"
		class="flex flex-col justify-center space-y-4 rounded-xl p-10 sm:rounded-[0px] sm:rounded-tl-xl"
	>
		<h2 class="leading-non text-4xl font-extrabold tracking-tight text-[#03a194]">
			Our Core Services
		</h2>
		<p class="text-white">
			Lorem ipsum dolor sit, amet consectetur adipisicing elit. Dicta totam, aperiam error at
			molestiae iusto?
		</p>
		<div class="mt-5">
			<a
				href="/contact"
				class=" transform rounded-full border-2 border-[#03a194] px-5 py-2 text-center font-bold text-[#03a194] transition-transform duration-300 hover:scale-1 sm:py-3"
				>Reach Out</a
			>
		</div>
	</div>
	<div
		id="highlightCard"
		class="relative cursor-pointer overflow-hidden rounded-xl sm:rounded-[0px] sm:rounded-tr-xl"
	>
		<img
			src={pillsImage}
			class="trasition-transform h-full w-full object-cover duration-300"
			alt="Pills"
		/>
		<div
			id="highlight"
			class="absolute top-0 left-0 flex h-full w-full flex-col justify-end px-10 py-5 text-white"
		>
			<p class="leading-non text-lg font-semibold tracking-tight">Pharma Distribution</p>
			<p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Repellat, quisquam.</p>
		</div>
	</div>
	<div
		id="highlightCard"
		class="relative cursor-pointer overflow-hidden rounded-xl sm:rounded-[0px] sm:rounded-bl-xl"
	>
		<img
			src={isolatedImage}
			class="trasition-transform h-full w-full object-cover duration-300"
			alt="Pills"
		/>
		<div
			id="highlight"
			class="absolute top-0 left-0 flex h-full w-full flex-col justify-end px-10 py-5 text-white"
		>
			<p class="leading-non text-lg font-semibold tracking-tight">Chronic care solutions</p>
			<p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Repellat, quisquam.</p>
		</div>
	</div>
	<div
		id="highlightCard"
		class="relative cursor-pointer overflow-hidden rounded-xl sm:rounded-[0px] sm:rounded-br-xl"
	>
		<img
			src={healthCareImage}
			class="trasition-transform h-full w-full object-cover duration-300"
			alt="Pills"
		/>
		<div
			id="highlight"
			class="absolute top-0 left-0 flex h-full w-full flex-col justify-end px-10 py-5 text-white"
		>
			<p class="leading-non text-lg font-semibold tracking-tight">Imports And B2B Supply</p>
			<p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Repellat, quisquam.</p>
		</div>
	</div>
</section>

<style>
	#highlightCard:hover img {
		transform: scale(1.1);
	}

	#highlight {
		background: linear-gradient(to top, hsla(0, 0%, 0%, 0.8), hsla(0, 0%, 0%, 0));
		background-repeat: no-repeat;
		background-position: center;
		background-size: cover;
	}

	#cta {
		background:
			linear-gradient(hsla(0, 0%, 0%, 0.5), hsla(0, 0%, 0%, 0.5)),
			url('../../lib/assets/images/heroImages/lab-3498584_1280.jpg');
		background-repeat: no-repeat;
		background-position: center;
		background-size: cover;
	}
</style>
