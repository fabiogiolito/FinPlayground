<script>
  import FinF from "$lib/fin_f.svelte"
  import FinVariable from "$lib/fin_variable.svelte"
  import FinThickness from "$lib/fin_thickness.svelte"
  import FinV2 from "$lib/fin_v2.svelte";
  import FinLoop from "$lib/fin_loop.svelte";
  import FinMask from "$lib/fin_mask.svelte";
</script>

<div class="list">
  <div class="flex w-full">
    <div class="slide">
      <FinMask />
    </div>
    <div class="slide">
      <FinLoop />
    </div>
  </div>
  <div class="slide">
    <FinV2 />
  </div>
  <div class="slide">
    <FinThickness />
  </div>
  <div class="slide">
    <FinVariable />
  </div>
  <div class="slide">
    <FinF />
  </div>

</div>


<style>
  .list {
    background: #000;
    width: 100%;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 4em;
    padding: 4em;
  }
  
  .slide {
    flex: 1;
    padding: 4em;
    background: #fff;
  }
</style>
