<script>
	let svgWidth = $state(800);
	let svgHeight = $state(800);

	let shapeWidth = $state(400);
	let shapeHeight = $state(240);
	let outerRadius = $state(50);
	let innerRadius = $state(0);
	let thickness = $state(40);

	let maskPaddingTop = $state(15);
	let maskPaddingBottom = $state(30);
	
	let gap = $state(-1);
	let overlap = $state(50);

	let clip = $state(true);

	let svg;

	async function handleCopySVG() {
		await navigator.clipboard.writeText(svg.outerHTML);
	}
	
</script>

<p><span>Thickness</span><input type="range" min={0} max={Math.min(shapeWidth, shapeHeight) / 2} bind:value={thickness} /> {thickness}</p>
<p><span>Outer Radius</span><input type="range" min={0} max={Math.min(shapeWidth, shapeHeight) / 2} bind:value={outerRadius} /> {outerRadius}</p>
<p><span>Inner Radius</span><input type="range" min={0} max={Math.min(shapeWidth, shapeHeight) / 2} bind:value={innerRadius} /> {innerRadius}</p>
<p><span>Gap</span><input type="range" min={thickness * -1} max={thickness} bind:value={gap} /> {gap}</p>
<p><span>Overlap</span><input type="range" min={0} max={shapeWidth / 2} bind:value={overlap} /> {overlap}</p>
<p><span>Top</span><input type="range" min={0} max={shapeHeight / 2} bind:value={maskPaddingTop} /> {maskPaddingTop}</p>
<p><span>Bottom</span><input type="range" min={0} max={shapeHeight / 2} bind:value={maskPaddingBottom} /> {maskPaddingBottom}</p>
<p><label><input type="checkbox" bind:checked={clip} /> Clip Shape</label></p>

<br />
<button onclick={handleCopySVG}>Copy SVG</button>

<svg class="v2" bind:this={svg} width={svgWidth} height={svgHeight} viewBox="0 0 {svgWidth} {svgHeight}" xmlns="http://www.w3.org/2000/svg">

	<rect width="100%" height="100%" fill="white"/>

	<g clip-path={clip ? "url(#mask)" : ''}>
	
		<!-- Outer Shape Top -->
		<rect fill="black" width={shapeWidth} height={shapeHeight} rx={outerRadius}
			x={svgWidth / 2 - shapeWidth + overlap} 
			y={svgHeight / 2 - shapeHeight - gap}
		/>
	
		<!-- Outer Shape Bottom -->
		<rect fill="black" width={shapeWidth} height={shapeHeight} rx={outerRadius}
			x={svgWidth / 2 - overlap} 
			y={svgHeight / 2 + gap}
		/>
	
		<!-- Inner Shape Top -->
		<rect fill="white" width={shapeWidth - (thickness * 2)} height={shapeHeight - (thickness * 2)} rx={innerRadius}
			x={svgWidth / 2 - shapeWidth + overlap + thickness} 
			y={svgHeight / 2 - shapeHeight - gap + thickness}
		/>
	
		<!-- Inner Shape Bottom -->
		<rect fill="white" width={shapeWidth - (thickness * 2)} height={shapeHeight - (thickness * 2)} rx={innerRadius} 
			x={svgWidth / 2 - overlap + thickness} 
			y={svgHeight / 2 + gap + thickness}
		/>

	</g>

	<!-- Mask -->
	{#if !clip}
		<rect id="mask" fill="none" stroke="red"
			x={svgWidth / 2 - overlap} 
			y={svgHeight / 2 - gap - thickness - maskPaddingTop}
			width={overlap * 2}
			height={(thickness * 2) + maskPaddingTop + maskPaddingBottom + (gap * 2)}
		/>
	{/if}
	<defs>
		<clipPath id="mask">
			<rect id="mask" fill="none" stroke="red"
				x={svgWidth / 2 - overlap} 
				y={svgHeight / 2 - gap - thickness - maskPaddingTop}
				width={overlap * 2}
				height={(thickness * 2) + maskPaddingTop + maskPaddingBottom + (gap * 2)}
			/>
		</clipPath>
	</defs>
	
</svg>


<style>
  .v2 {
    svg {
      margin-top: 1em;
      display: block;
      border: 1px solid;
    }
    p, label {
      margin: 0;
      display: flex;
      align-items: center;
      gap: 1em;
    }
    p:nth-child(even) {
      background: #fafafa;
    }
    span {
      width: 120px;
    }
  }
</style>
