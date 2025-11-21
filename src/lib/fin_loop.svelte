<script>
	let ghost = $state(false);
	let stretch = $state(false);
</script>

<p><label><input type="checkbox" bind:checked={ghost} /> Show Ghost</label></p>
<p><label><input type="checkbox" bind:checked={stretch} /> Stretch</label></p>

{#key stretch}
	<svg class:stretch width="405" height="415" viewBox="0 0 405 415" fill="none" xmlns="http://www.w3.org/2000/svg">
		{#if ghost}
			<rect x="5" y="5" width="260" height="200" rx="55" opacity="0.1" fill="black" />
			<rect x="140" y="205" width="260" height="200" rx="55" opacity="0.1" fill="black" />
		{/if}
	
		<!-- Top -->
		<path class="path1" stroke="black" stroke-width="40" pathLength="100"
			d="
				M 140, 185
				l 65, 0
				q 40, 0
					40, -40
				l 0, -80
				q 0, -40
					-40, -40
				l -140, 0
				q -40, 0
					-40, 40 
				l 0, 100
				q 0, 40
					40, 40
				l 140, 0
			"
		/>
	
		<!-- Bottom -->
		<path class="path2" stroke="black" stroke-width="40" pathLength="100"
			d="
				M 265, 225
				l -65, 0
				q -40, 0
					-40, 40
				l 0, 80
				q 0, 40
					40, 40
				l 140, 0
				q 40, 0
					40, -40
				l 0, -100
				q 0, -40
					-40, -40
				l -135, 0
			"
		/>
	
		<!-- Sharp corner masks -->
		<rect width="180" height="120" fill="white" x="45" y="45" />
		<rect width="180" height="120" fill="white" x="180" y="245" />
	</svg>
{/key}

<style>
	@keyframes draw {
		75% { stroke-dashoffset: 0; }
		to { stroke-dashoffset: 0; }
	}

	@keyframes drawSlower {
		50% { stroke-dashoffset: 0; }
		to { stroke-dashoffset: 0; }
	}
	
	@keyframes stretch {
		0% { stroke-dasharray: 70 100; }
		40% { stroke-dasharray: 70 100; }
		95% { stroke-dasharray: var(--array); }
	}
	
	.path1 { --array: 16.5 100; }
	.path2 { --array: 20 100;   }


	path {
		stroke-dasharray: var(--array);
		stroke-dashoffset: -100;
		animation: draw 3s ease infinite forwards;
	}

	/* .path1 {
		animation: drawSlower 3s ease infinite forwards;
	} */

	.stretch path {
		stroke-color: red;
		animation: 
			draw 3s ease infinite forwards, 
			stretch 3s ease infinite forwards;
	}

	svg {
		border: 1px solid;
		display: block;
	}
</style>
