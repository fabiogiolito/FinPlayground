<script>
	let svgWidth = 600;
	let svgHeight = 400;
	let svgPadding = 40;

	let width = $state(160);
	let thickness = $state(28);
	let gap = $state(24);
	let spread = $state(40);
	let curveMultiplier = $state(0.5);
	let fTipSize = $state(36);
	let curve = $derived(Math.min(thickness * curveMultiplier, thickness));

	let sharpF = $state(false);

	let svg;

	async function handleCopySVG() {
		await navigator.clipboard.writeText(svg.outerHTML);
	}

	async function handleCopyValues() {
		const values = {
			width: width,
			thickness: thickness,
			gap: gap,
			curve: curveMultiplier,
			tip: fTipSize,
			sharp: sharpF
		};
		await navigator.clipboard.writeText(JSON.stringify(values, null, 4));
	}
</script>

<p>
	<span>Width:</span>
	<input type="range" min="40" max="200" step="8" bind:value={width} />
	<small>{width}</small>
</p>
<p>
	<span>Thickness:</span>
	<input type="range" min="10" max="80" step="8" bind:value={thickness} />
	<small>{thickness}</small>
</p>
<p>
	<span>Gap:</span>
	<input type="range" min="4" max="40" step="4" bind:value={gap} />
	<small>{gap}</small>
</p>
<p>
	<span>Spread:</span>
	<input type="range" min="4" max="80" step="4" bind:value={spread} />
	<small>{spread}</small>
</p>
<p>
	<span>Curve:</span>
	<input type="range" min="0" max="1.5" step="0.1" bind:value={curveMultiplier} />
	<small>{curve}</small>
</p>
<p>
	<span>Tip:</span>
	<input type="range" min={thickness * 0.5} max={thickness * 2} step="8" bind:value={fTipSize} />
	<small>{fTipSize}</small>
</p>
<p>
	<span>Sharp:</span>
	<input type="checkbox" bind:checked={sharpF} />
</p>
<br />
<p>	
	<button onclick={handleCopySVG}>Copy SVG</button>
	<button onclick={handleCopyValues}>Copy values</button>
</p>

<hr />

<svg bind:this={svg} width={svgWidth} height={svgHeight} viewBox="0 0 {svgWidth} {svgHeight}">

	<!-- F -->
	{#if sharpF}
	<path d="
		M {svgPadding}, {svgPadding + fTipSize}
		l {width - thickness}, 0
		l 0, -{fTipSize}
		l {thickness}, 0
		l 0, {fTipSize + thickness - curve}
		q 0, {curve}
			-{curve}, {curve}
		l -{width - curve}, 0
		z
		m {width}, {thickness + gap}
		l -{width - curve}, 0
		q -{curve}, 0
			-{curve}, {curve}
		l 0, {thickness - curve + fTipSize}
		l {thickness}, 0
		l 0, -{fTipSize}
		l {width - thickness}, 0
		Z
	"/>
	{:else}
	
	<path d="
		M {svgPadding}, {svgPadding + fTipSize}
		l {width - thickness - curve}, 0
		q {curve}, 0
			{curve}, -{curve}
		l 0, -{fTipSize - curve}
		l {thickness}, 0
		l 0, {fTipSize - curve}
		q 0, {curve + thickness}
			-{curve + thickness}, {curve + thickness}
		l -{width - curve - thickness}, 0
		z
		m {width}, {thickness + gap}
		l -{width - curve - thickness}, 0
		q -{curve + thickness}, 0
			-{curve + thickness}, {curve + thickness}
		l 0, {fTipSize - curve}
		l {thickness}, 0
		l 0, -{fTipSize - curve}
		q 0, -{curve}
			{curve}, -{curve}
		l {width - thickness - curve}, 0
		Z
	"/>
	{/if}

	<!-- I -->
	<path d="
		M {svgPadding + width + spread}, {svgPadding + fTipSize}
		l {thickness}, 0
		l 0, {thickness * 2 + gap}
		l -{thickness}, 0
		Z
	" />

	<!-- N -->
	<path d="
		M {svgPadding + width + spread + thickness + spread + thickness}, {svgPadding + fTipSize + thickness}
		l 0, {gap + thickness}
		l -{thickness}, 0
		l 0, -{thickness * 2 + gap}
		l {width - (curve + thickness)}, 0
		q {curve + thickness}, 0
			{curve + thickness}, {curve + thickness}
		l 0, {(thickness * 2) + gap - (curve + thickness)}
		l -{thickness}, 0
		l 0, -{thickness + gap - curve}
		q 0, -{curve}
			-{curve}, -{curve}
		Z
	" />

</svg>

<style>
	p {
		margin: 0;
	}
	span {
		display: inline-block;
		width: 100px;
	}
	input {
		vertical-align: middle;
	}
	small {
		display: inline-block;
		opacity: 0.5;
		padding: 0 1em;
	}
	hr {
		border: 0;
		border-bottom: 1px solid #ccc;
		margin: 2em 0
	}
</style>
