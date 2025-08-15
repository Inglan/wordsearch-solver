<script lang="ts">
    let wordsearchScreenshotFiles = $state() as FileList | null | undefined;
    let rows = $state(0);
    let cols = $state(0);

    let imageGrid = $state() as string[][];

    $effect(() => {
        if (wordsearchScreenshotFiles) {
            imageGrid = [];
            const reader = new FileReader();
            reader.onload = (event) => {
                const image = event.target?.result as string;
                imageGrid.push([image]);
            };
            reader.readAsDataURL(wordsearchScreenshotFiles[0]);
        }
    });
</script>

<div class="flex flex-col">
    <input type="file" bind:files={wordsearchScreenshotFiles} />
    <input type="number" placeholder="Rows" bind:value={rows} />
    <input type="number" placeholder="Cols" bind:value={cols} />
</div>

<div class="flex flex-col gap-1 max-w-96">
    {#each imageGrid as imageRow}
        <div class="flex flex-row gap-1">
            {#each imageRow as image}
                <img src={image} alt="Wordsearch Image" class="w-full" />
            {/each}
        </div>
    {/each}
</div>
