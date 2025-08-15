<script lang="ts">
    let wordsearchScreenshotFiles = $state() as FileList | null | undefined;
    let rows = $state(0);
    let cols = $state(0);

    let imageGrid = $state() as string[][];
    $effect(() => {
        if (wordsearchScreenshotFiles && rows > 0 && cols > 0) {
            console.log("Loading image");
            imageGrid = [];
            const reader = new FileReader();
            reader.onload = (event) => {
                const img = new Image();
                img.src = event.target?.result as string;
                img.onload = () => {
                    console.log("Image loaded");
                    let width = img.width;
                    let height = img.height;
                    let tileWidth = width / cols;
                    let tileHeight = height / rows;

                    console.log(`
                      ${width}x${height} image
                      ${cols}x${rows} grid
                      ${tileWidth}x${tileHeight} tiles
                    `);

                    for (let row = 0; row < rows; row++) {
                        let rowImages = [] as string[];
                        for (let col = 0; col < cols; col++) {
                            const canvas = document.createElement("canvas");
                            canvas.width = tileWidth;
                            canvas.height = tileHeight;
                            const ctx = canvas.getContext("2d");
                            ctx?.drawImage(
                                img,
                                0 - col * tileWidth,
                                0 - row * tileHeight,
                                width,
                                height,
                            );

                            // Convert to black and white
                            if (ctx) {
                                const imageData = ctx.getImageData(
                                    0,
                                    0,
                                    tileWidth,
                                    tileHeight,
                                );
                                const data = imageData.data;

                                for (let i = 0; i < data.length; i += 4) {
                                    // Calculate grayscale value using luminance formula
                                    const grayscale =
                                        data[i] * 0.299 +
                                        data[i + 1] * 0.587 +
                                        data[i + 2] * 0.114;

                                    // Convert to pure black or white (threshold at 128)
                                    const blackOrWhite =
                                        grayscale > 128 ? 255 : 0;

                                    data[i] = blackOrWhite; // Red
                                    data[i + 1] = blackOrWhite; // Green
                                    data[i + 2] = blackOrWhite; // Blue
                                    // Alpha channel (data[i + 3]) remains unchanged
                                }

                                ctx.putImageData(imageData, 0, 0);
                            }

                            rowImages.push(canvas.toDataURL());
                        }
                        imageGrid.push(rowImages);
                    }
                };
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

{#if imageGrid?.length > 0}
    <div class="flex flex-col gap-1 p-1 max-w-96 bg-red-500">
        {#each imageGrid as imageRow}
            <div class="flex flex-row gap-1">
                {#each imageRow as image}
                    <img src={image} alt="Wordsearch Image" class="w-full" />
                {/each}
            </div>
        {/each}
    </div>
{/if}
