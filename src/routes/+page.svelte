<script lang="ts">
    let wordsearchScreenshotFiles = $state() as FileList | null | undefined;
    let rows = $state(0);
    let cols = $state(0);
</script>

<div class="flex flex-col">
    <input type="file" bind:files={wordsearchScreenshotFiles} />
    <input type="number" placeholder="Rows" bind:value={rows} />
    <input type="number" placeholder="Cols" bind:value={cols} />
</div>
