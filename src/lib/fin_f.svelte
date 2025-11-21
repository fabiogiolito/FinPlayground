<script>

</script>

<svg width="143" height="178" viewBox="0 0 143 178" fill="none" xmlns="http://www.w3.org/2000/svg">
	<path d="M114 0V39.5C114 48.3366 106.837 55.5 98 55.5H0" stroke="black" stroke-width="56"/>
	<path d="M28.5 177.5V138C28.5 129.163 35.6634 122 44.5 122H142.5" stroke="black" stroke-width="56"/>
</svg>

<style>

	svg {
		/* border: 1px solid; */
	}
	
	path {
		stroke-dasharray: 200;
		stroke-dashoffset: 200;
		animation: draw 1s infinite alternate;
	}

	@keyframes draw {
		to {
			stroke-dashoffset: 0;
		}
	}
</style>
