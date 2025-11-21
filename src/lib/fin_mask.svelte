<script>
	import { Tween } from 'svelte/motion';
	import { expoOut } from 'svelte/easing';
	
	let ghost = $state(false);
	let duration = $state(800);

	let offsetOpen = { x: 300, y: 50 };
	let offsetClosed = { x: 0, y: 0 };
	let offset = new Tween(offsetOpen, {
		duration: duration / 3 * 2,
		easing: expoOut
	});
	
	let maskOpen = { x: 0, y: 0, width: 405, height: 415 }
	let maskClosed = { x: 140, y: 145, width: 125, height: 140 }
	let mask = new Tween(maskOpen, {
		duration: duration,
		easing: expoOut
	});

	let timer;
	let autoInterval;

	function handleMouseEnter() {
		window.clearTimeout(timer);
		offset.target = offsetClosed;
		timer = window.setTimeout(() => mask.target = maskClosed, duration/2);
	}

	function handleMouseLeave() {
		window.clearTimeout(timer);
		mask.target = maskOpen;
		timer = window.setTimeout(() => offset.target = offsetOpen, duration/2);
	}

	$effect(() => {
		let isIn = false;
		autoInterval = window.setInterval(() => {
			isIn ? window.setTimeout(handleMouseLeave(), duration) : handleMouseEnter();
			isIn = !isIn;
		}, duration * 2);

		return () => {
			window.clearInterval(autoInterval);
		}
	});

	$effect(() => {
		
	});
</script>

<p><label><input type="checkbox" bind:checked={ghost} /> Ghost </label></p>

<svg width="405" height="415" viewBox="0 0 405 415" fill="none" xmlns="http://www.w3.org/2000/svg">

	{#if ghost}
		<g opacity="0.1"> 
			<rect x={5 - offset.current.x} y={5 - offset.current.y} width="260" height="200" rx="55" fill="black" />
			<rect x={140 + offset.current.x} y={205 + offset.current.y} width="260" height="200" rx="55" fill="black" />
			<rect x={45 - offset.current.x} y={45 - offset.current.y} width="180" height="120" fill="white" />
			<rect x={180 + offset.current.x} y={245 + offset.current.y} width="180" height="120" fill="white" />
		</g>
	{/if}

	<g clip-path="url(#mask_1)">
		<rect x={5 - offset.current.x} y={5 - offset.current.y} width="260" height="200" rx="55" fill="black" />
			<rect x={140 + offset.current.x} y={205 + offset.current.y} width="260" height="200" rx="55" fill="black" />
			<rect x={45 - offset.current.x} y={45 - offset.current.y} width="180" height="120" fill="white" />
			<rect x={180 + offset.current.x} y={245 + offset.current.y} width="180" height="120" fill="white" />
	</g>
	
	<defs>
		<clipPath id="mask_1">
			<rect {...mask.current} />
		</clipPath>
	</defs>

</svg>


<style>
	
	svg {
		border: 1px solid;
		display: block;
	}

	svg * {
		pointer-events: none;
	}
</style>
