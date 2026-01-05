<script>
	import labImage from '$lib/assets/images/heroImages/lab-3498584_1280.jpg';
	import capsulesImage from '$lib/assets/images/heroImages/capsules-1079838_1280.jpg';
</script>

<div class="mt-20 grid gap-y-40">
	<section
		class="container mx-auto flex flex-col items-center justify-between gap-8 p-5 sm:flex-row"
	>
		<div class="space-y-4 px-5">
			<h2 class="leading-non text-2xl font-extrabold tracking-tight text-[#078585] sm:text-4xl">
				Welcome to Curalink Healthcare PLC
			</h2>
			<div>
				<h3 class="mb-2 text-xl font-semibold text-[#078585]">Who are we?</h3>
				<p>
					We are your trusted partener in pharmaceutical supply and healcare solutions across Ghana.
					We are committed to improving lives by ensuring reliable access to quality medical and
					innovative healthcare services.
				</p>
			</div>
			<div>
				<h3 class="mb-2 text-xl font-semibold text-[#078585]">Ghana's No.1 hospital</h3>
				<p>
					We brige the gap between quality healthcare products and the communities that need them,
					driving healthcare futures for all Ghanaians.
				</p>
			</div>
		</div>
		<div
			class="before:rigt-0 relative overflow-hidden rounded-xl before:absolute before:right-0 before:block before:h-2 before:w-[200px] before:rounded-full before:bg-[#d62059e6] before:content-[''] after:absolute after:top-10 after:-right-[97px] after:block after:h-2 after:w-[200px] after:rotate-[90deg] after:transform after:rounded-full after:bg-[#d62059e6] after:content-['']"
		>
			<img src={labImage} alt="Lab Test" class="h-full w-full object-cover" />
		</div>
	</section>

	<section
		class="container mx-auto flex flex-col items-center justify-between gap-8 p-5 sm:flex-row-reverse"
	>
		<div class="mt-5 space-y-4 px-5">
			<h2 class="leading-non text-4xl font-extrabold tracking-tight text-[#078585]">
				Wold class healthcare for global patients
			</h2>
			<div>
				<p>
					We envision to be Ghana's leading healthcare provider, renowned for excerllence,
					integrity, and partnership in pharmaceutical distribution.
				</p>

				<a
					href="/contact"
					class="mt-5 inline-block rounded-full border-2 border-[#078585] px-5 py-2 font-bold text-[#078585] sm:py-3"
					>Choose Curalink Healthcare Now</a
				>
			</div>
		</div>
		<div
			class="relative overflow-hidden rounded-xl before:absolute before:top-0 before:left-0 before:block before:h-2 before:w-[150px] before:rounded-full before:bg-[#d62059e6] before:content-[''] after:absolute after:top-10 after:-left-[97px] after:block after:h-2 after:w-[200px] after:rotate-[90deg] after:transform after:rounded-full after:bg-[#d62059e6] after:content-['']"
		>
			<img src={capsulesImage} alt="Lab Test" class="h-full w-full object-cover" />
		</div>
	</section>
</div>
