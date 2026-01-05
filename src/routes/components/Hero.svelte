<script>
	import { Section, HeroHeader } from 'flowbite-svelte-blocks';
	import { Button } from 'flowbite-svelte';
	import { ArrowRightOutline, PlaySolid } from 'flowbite-svelte-icons';

	import docterImage from '$lib/assets/images/heroImages/isolated-1188036_1280.png';

	import video1 from '$lib/assets/images/heroVideos/189681-886028714_small.mp4';
	import video2 from '$lib/assets/images/heroVideos/57691-486767244_small.mp4';
	import video3 from '$lib/assets/images/heroVideos/heroVideo.mp4';
	import video4 from '$lib/assets/images/heroVideos/1210-143977098_small.mp4';
	import video5 from '$lib/assets/images/heroVideos/5506-184226968_small.mp4';
	import video6 from '$lib/assets/images/heroVideos/141412-777708076_small.mp4';
	import video7 from '$lib/assets/images/heroVideos/143567-782758325_small.mp4';
	import video8 from '$lib/assets/images/heroVideos/206173_small.mp4';
	import video9 from '$lib/assets/images/heroVideos/218955_small.mp4';
	import video10 from '$lib/assets/images/heroVideos/31522-386957694_small.mp4';
	import video11 from '$lib/assets/images/heroVideos/5448-183788663_small.mp4';
	import video12 from '$lib/assets/images/heroVideos/91633-629213975_small.mp4';

	import { onMount } from 'svelte';

	let videoContainer;
	let playIcon;

	function playVideo() {
		const allVideos = [
			video1,
			video2,
			video3,
			video4,
			video5,
			video6,
			video7,
			video8,
			video9,
			video10,
			video11,
			video12
		];
		const randomIndex = Math.floor(Math.random() * allVideos.length);
		return allVideos[randomIndex];
	}

	onMount(() => {
		let videoElement = document.createElement('video');
		videoElement.muted = true;
		videoElement.playsInline = true;
		videoElement.preload = 'auto';
		videoElement.disablePictureInPicture = true;
		videoElement.className = 'video-fade absolute top-0 left-0 -z-50 h-full w-full object-cover';

		videoContainer.appendChild(videoElement);

		switchVideo();

		videoElement.addEventListener('ended', fadeToNext);

		playIcon.addEventListener('click', () => {
			videoElement.paused ? videoElement.play() : videoElement.pause();
		});

		function switchVideo() {
			videoElement.src = playVideo();
			videoElement.load();

			requestAnimationFrame(() => {
				videoElement.classList.add('show');
				videoElement.play();
			});
		}

		function fadeToNext() {
			// Fade out
			videoElement.classList.remove('show');

			setTimeout(() => {
				switchVideo(); // Change video after fade-out
			}, 100); // must match CSS transition time
		}
	});

	// onMount(() => {
	// 	function createVideo() {
	// 		const videoElement = document.createElement('video');
	// 		videoElement.src = playVideo();
	// 		videoElement.autoplay = true;
	// 		videoElement.muted = true;
	// 		videoElement.loop = false;
	// 		videoElement.playsInline = true;
	// 		videoElement.preload = 'auto';
	// 		videoElement.loading = 'eager';
	// 		videoElement.disablePictureInPicture = true;
	// 		videoElement.className = 'absolute top-0 left-0 -z-50 h-full w-full max-w-full object-cover';

	// 		if (videoContainer) {
	// 			videoContainer.innerHTML = '';
	// 			videoContainer.appendChild(videoElement);
	// 		}

	// 		// videoElement.addEventListener('playing', (e) => {

	// 		// 	console.log('Video is playing');
	// 		// 	// createVideo();
	// 		// });

	// 		videoElement.addEventListener('ended', (e) => {
	// 			// console.log('Video has ended');
	// 			createVideo();
	// 			videoElement.currentTime = 0;
	// 			videoElement.play();
	// 		});

	// 		playIcon.addEventListener('click', () => {
	// 			// console.log('You clicked the play icon');
	// 			videoElement.paused ? videoElement.play() : videoElement.pause();
	// 		});
	// 		// console.log(playIcon);
	// 	}

	// 	createVideo();
	// 	// console.log(videoContainer.innerHTML);

	// 	// document.querySelector('video').addEventListener('ended', () => console.log('You clicked me'));
	// 	// console.log(document.querySelector('video'));
	// });
</script>

<div id="wrapper" class=" mx-auto min-h-screen max-w-7xl">
	<div
		id="heroSection"
		class=" absolute top-0 left-0 flex h-full w-full flex-col justify-center px-5 md:px-10 lg:p-20 2xl:pl-50"
	>
		<div bind:this={videoContainer}></div>
		<div class=" mr-auto place-self-center lg:col-span-8">
			<HeroHeader
				h1Class=" max-w-3xl mb-4 text-4xl font-extrabold tracking-tight leading-none md:text-5xl xl:text-6xl text-white lg:text-[#101828] 2xl:text-8xl 2xl:max-w-5xl"
				pClass="text-left max-w-2xl mb-6 font-light lg:text-gray-500 lg:mb-8 md:text-lg lg:text-xl text-gray-400 sm:px-0 lg:px-0 xl:px-0"
			>
				{#snippet h1()}<span class="text-[#078585]">Leading</span> the Way in Personalized Healthcare{/snippet}
				{#snippet paragraph()}Powering Access. Elevating Care. Delivering Confidence in Every Dose.{/snippet}
				<a href="/"
					><Button size="xl" color="primary" class="mr-3 inline-flex items-center justify-center"
						>Contact us<ArrowRightOutline size="md" class="-mr-1 ml-2" /></Button
					></a
				>
				<a href="/"
					><Button color="light" size="xl" class="mt-3 inline-flex items-center justify-center"
						>Our Products</Button
					></a
				>
			</HeroHeader>
		</div>

		<div bind:this={playIcon} class="absolute right-10 bottom-10 cursor-pointer">
			<PlaySolid class=" h-10 w-10 shrink-0 text-[#d6205980]" />
		</div>
	</div>
</div>

<style>
	/* #heroSection {
		background:
			linear-gradient(90deg, #ffffff 0%, hsla(0, 0%, 100%, 0) 100%),
			url('../../lib/assets/images/heroImages/syringe-5904302_1280.jpg');
		background-repeat: no-repeat;
		background-position: center;
		background-size: cover;
	} */

	#heroSection {
		background: linear-gradient(90deg, hsla(0, 0%, 100%, 0.9) 30%, hsla(0, 0%, 100%, 0) 100%);
		background-repeat: no-repeat;
		background-position: center;
		background-size: cover;
	}

	.video-fade {
		opacity: 0;
		transition: opacity 600ms ease-in-out;
	}

	.video-fade.show {
		opacity: 1;
	}

	@media screen and (max-width: 768px) {
		#heroSection {
			background: linear-gradient(90deg, hsla(0, 0%, 0%, 0.9) 30%, hsla(0, 0%, 0%, 0) 100%);
		}
	}
</style>
