<script>
	import { onMount } from 'svelte';
	import { ArrowRightOutline, PlaySolid } from 'flowbite-svelte-icons';
	import healthCareVidio from '$lib/assets/images/heroVideos/heroVideo.mp4';

	let videoContainer;
	let playIcon;

	onMount(() => {
		const videoElement = document.createElement('video');
		videoElement.src = healthCareVidio;
		videoElement.autoplay = false;
		videoElement.muted = true;
		videoElement.loop = false;
		videoElement.playsInline = true;
		videoElement.preload = 'auto';
		videoElement.loading = 'eager';
		videoElement.disablePictureInPicture = true;
		videoElement.className = 'h-full w-full max-w-full object-cover';

		if (videoContainer) {
			videoContainer.appendChild(videoElement);
		}

		playIcon.addEventListener('click', () => {
			videoElement.paused ? videoElement.play() : videoElement.pause();
		});
	});
</script>

<section
	class="container mx-auto mt-40 flex h-[800px] flex-col justify-between gap-8 p-5 sm:h-[400px] sm:flex-row sm:justify-center"
>
	<div>
		<h2 class="leading-non mb-2 text-center text-xl font-extrabold tracking-tight text-[#03a194]">
			Featured Services
		</h2>
		<ul class="list-style-none flex flex-col space-y-5">
			<li class="border-b-4 border-[#078585] px-5 py-2 font-bold text-[#078585]">
				Prescription Medicines
			</li>
			<li class="border-b-4 border-[#078585] px-5 py-2 font-bold text-[#078585]">OTC</li>
			<li class="border-b-4 border-[#078585] px-5 py-2 font-bold text-[#078585]">
				Vitamins & Supplements
			</li>
		</ul>
	</div>
	<div class="relative h-[400px] max-w-[700px] overflow-hidden rounded-xl sm:h-auto">
		<div
			id="featuredText"
			class=" relative z-20 flex h-full w-full flex-col justify-end space-y-2 p-5 text-white"
		>
			<p>
				Lorem ipsum dolor sit, amet consectetur adipisicing elit. Ipsam molestias eum consequuntur
				rerum minus tempore?
			</p>
			<a href="/about">
				<span class="flex w-[150px] rounded-lg bg-[#03a194] px-5 py-2 text-center">
					<span>Learn More</span>
					<ArrowRightOutline size="md" class="-mr-1 ml-2" />
				</span>
			</a>

			<div bind:this={playIcon} class="absolute top-10 right-10 cursor-pointer bg-transparent">
				<PlaySolid class=" h-10 w-10 shrink-0 text-[#d6205980]" />
			</div>
		</div>
		<div bind:this={videoContainer} class="absolute top-0 left-0 h-full w-full"></div>
	</div>
</section>

<style>
	#featuredText {
		background: linear-gradient(to top, hsla(0, 0%, 0%, 0.8), hsla(0, 0%, 0%, 0));
		background-repeat: no-repeat;
		background-position: center;
		background-size: cover;
	}
</style>
