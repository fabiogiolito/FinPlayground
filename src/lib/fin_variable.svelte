<script>
	let svgWidth = 600;
	let svgHeight = 400;
	let svgPadding = 40;

	let hbarWidth = $state(160);
	let hbarHeight = $state(64);

	let vbarWidth = $state(64);
	
	let hbarCurveRaw = $state(40);
	let hbarCurve = $derived(Math.min(Math.min(hbarCurveRaw, hbarHeight), hbarWidth));

	let ascenderWidthRaw = $state(64);
	let ascenderWidth = $derived(Math.min(ascenderWidthRaw, hbarWidth));
	
	let ascenderHeight = $state(40);

	let gap = $state(16);

	let nCurveLeft = $state(40);
	let nCurveRight = $state(40);

</script>

<div class="prefs">
	<p>
		Ascender Width
		<input type="range" min="0" max={hbarWidth} bind:value={ascenderWidthRaw} />
		{ascenderWidthRaw}
	</p>
	<p>
		Ascender Height
		<input type="range" min="0" max={svgWidth - (2 * svgPadding)} bind:value={ascenderHeight} />
		{ascenderHeight}
	</p>
	<p>
		Horizontal Bar Width
		<input type="range" min="0" max={svgWidth - (2 * svgPadding)} bind:value={hbarWidth} />
		{hbarWidth}
	</p>
	<p>
		Horizontal Bar Height
		<input type="range" min="0" max={svgHeight - (2 * svgPadding)} bind:value={hbarHeight} />
		{hbarHeight}
	</p>
	<p>
		Horizontal Bar Curve
		<input type="range" min="0" max={hbarHeight} bind:value={hbarCurveRaw} />
		{hbarCurveRaw}
	</p>
	<p>
		Gap
		<input type="range" min="0" max={hbarHeight} bind:value={gap} />
		{gap}
	</p>
	<p>
		Vertical Bar Width
		<input type="range" min="0" max={hbarWidth} bind:value={vbarWidth} />
		{vbarWidth}
	</p>
	<p>
		N Curve Left
		<input type="range" min="0" max={(vbarWidth + gap) / 2} bind:value={nCurveLeft} />
		{nCurveLeft}
	</p>

	<p>
		N Curve Right
		<input type="range" min="0" max={(vbarWidth + gap) / 2} bind:value={nCurveRight} />
		{nCurveRight}
	</p>
</div>

<svg width={svgWidth} height={svgHeight} viewBox="0 0 {svgWidth} {svgHeight}">

	<!-- HBAR1 -->
	<path d="
		M {svgPadding}, {svgPadding + ascenderHeight}
		l {hbarWidth}, 0
		l 0, {hbarHeight - hbarCurve}
		q 0, {hbarCurve}
		  -{hbarCurve}, {hbarCurve}
	  l -{hbarWidth - hbarCurve}, 0
		Z
	"/>

	<!-- HBAR2 -->
	<path d="
		M {svgPadding + hbarWidth}, {svgPadding + ascenderHeight + hbarHeight + gap}
		l -{hbarWidth - hbarCurve}, 0
		q -{hbarCurve}, 0
			-{hbarCurve}, {hbarCurve}
		l 0, {hbarHeight - hbarCurve}
		l {hbarWidth}, 0
		Z
	"/>

	<!-- ASCENDER -->
	<path d="
		M {svgPadding + hbarWidth}, {svgPadding}
		l 0, {ascenderHeight}
		l -{ascenderWidth}, 0
		l 0, -{ascenderHeight}
	  Z
	"/>

	<!-- DESCENDER -->
	<path d="
		M {svgPadding}, {svgPadding + ascenderHeight + hbarHeight + gap + hbarHeight}
		l {ascenderWidth}, 0	
		l 0, {ascenderHeight}
		l -{ascenderWidth}, 0
	  Z
	"/>

	<!-- I vbar -->
	<path d="
		M {svgPadding + hbarWidth + gap}, {svgPadding + ascenderHeight}
		l {vbarWidth}, 0
		l 0, {hbarHeight * 2 + gap}
		l -{vbarWidth}, 0
		Z
	" />

	<!-- N vbar1 -->
	<path d="
		M {svgPadding + hbarWidth + gap + vbarWidth + gap}, {svgPadding + ascenderHeight}
		l {vbarWidth}, 0
		l 0, {hbarHeight * 2 + gap}
		l -{vbarWidth}, 0
		Z
	" />

	<!-- N vbar2 -->
	<path d="
		M {svgPadding + hbarWidth + gap + vbarWidth + gap + vbarWidth + gap}, {svgPadding + ascenderHeight + nCurveRight}
		l {vbarWidth}, 0
		l 0, {hbarHeight * 2 + gap - nCurveRight}
		l -{vbarWidth}, 0
		Z
	" />

	<!-- N curve -->
	<path d="
		M {svgPadding + hbarWidth + gap + vbarWidth + gap + vbarWidth},  {svgPadding + ascenderHeight + nCurveLeft}
		q 0, -{nCurveLeft}
			{nCurveLeft}, -{nCurveLeft}
		l {vbarWidth + gap - nCurveLeft - nCurveRight}, 0
		q {nCurveRight}, 0
			{nCurveRight}, {nCurveRight}
		l 0, {hbarHeight - nCurveRight}
		l -{vbarWidth + gap}, 0
		Z
	" />	

</svg>

<style>

	.prefs {
		width: 320px;
		float: left;
		margin-right: 40px;
	}
	
	svg {
		display: block;
		outline: 1px solid;
	}

</style>
