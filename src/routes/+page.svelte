<script lang="ts">
    import Button from "$lib/components/ui/button/button.svelte";
    import Input from "$lib/components/ui/input/input.svelte";
    import { createWorker, PSM } from "tesseract.js";

    import LoaderCircle from "@lucide/svelte/icons/loader-circle";
    import clsx from "clsx";
    import Textarea from "$lib/components/ui/textarea/textarea.svelte";

    let wordsearchScreenshotFiles = $state() as FileList | undefined;
    let wordListScreenshotFiles = $state() as FileList | undefined;
    let wordListInput = $state("");
    let rows = $state(0);
    let cols = $state(0);

    let page = $state(0);
    let loadingMessage = $state("");

    let imageGrid = $state() as string[][];
    let letterGrid = $state() as string[][];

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

    $effect(() => {
        (async () => {
            if (wordListScreenshotFiles) {
                loadingMessage = "Loading worker";
                const worker = await createWorker("eng");
                await worker.setParameters({
                    tessedit_char_whitelist:
                        "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz",
                });
                loadingMessage = "Loading image";
                const reader = new FileReader();
                reader.onload = async (event) => {
                    loadingMessage = "Processing images";
                    const response = await worker.recognize(
                        event.target?.result,
                    );
                    wordListInput = response.data.text.toUpperCase();
                    loadingMessage = "";
                };
                console.log(wordListScreenshotFiles[0]);
                reader.readAsDataURL(wordListScreenshotFiles[0]);
            }
        })();
    });

    async function process() {
        loadingMessage = "Loading worker";
        const worker = await createWorker("eng");
        await worker.setParameters({
            tessedit_pageseg_mode: PSM.SINGLE_CHAR,
            tessedit_char_whitelist: "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
        });
        loadingMessage = "Processing images";
        letterGrid = [];
        for (let i = 0; i < imageGrid.length; i++) {
            const rowImages = imageGrid[i];
            let rowChars = [];
            for (let j = 0; j < rowImages.length; j++) {
                loadingMessage = "Processing image " + i + "-" + j;
                const image = rowImages[j];
                const response = await worker.recognize(image);
                rowChars.push(response.data.text.trim());
            }
            letterGrid.push(rowChars);
        }
        await worker.terminate();
        loadingMessage = "";
        page = 1;
    }

    function solve() {
        const directions = [
            [-1, -1],
            [-1, 0],
            [-1, 1],
            [0, -1],
            [0, 1],
            [1, -1],
            [1, 0],
            [1, 1],
        ];

        const words = wordListInput.split("\n").map((word) => word.trim());

        words.forEach((word) => {
            console.log(word);
            for (let row = 0; row < letterGrid.length; row++) {
                for (let col = 0; col < letterGrid[row].length; col++) {
                    if (letterGrid[row][col] === word[0]) {
                        directions.forEach(([dx, dy]) => {
                            let x = row + dx;
                            let y = col + dy;
                            let match = true;
                            for (let i = 1; i < word.length; i++) {
                                if (
                                    x < 0 ||
                                    x >= letterGrid.length ||
                                    y < 0 ||
                                    y >= letterGrid[x].length ||
                                    letterGrid[x][y] !== word[i]
                                ) {
                                    match = false;
                                    break;
                                }
                                x += dx;
                                y += dy;
                            }
                            if (match) {
                                console.log(
                                    `Found ${word} at (${row}, ${col})`,
                                );
                            }
                        });
                    }
                }
            }
        });
    }
</script>

{#if loadingMessage.length > 0}
    <div
        class="w-screen h-screen p-3 flex items-center justify-center flex-row gap-1"
    >
        <LoaderCircle class="animate-spin" />
        <span>{loadingMessage}</span>
    </div>
{:else if page == 0}
    <div class="container mx-auto p-3">
        <h1 class="text-4xl">Wordsearch Solver</h1>
        <div class="flex flex-col gap-3">
            Upload a screenshot of the wordsearch
            <Input type="file" bind:files={wordsearchScreenshotFiles} />
            Rows
            <Input type="number" placeholder="Rows" bind:value={rows} />
            Cols
            <Input type="number" placeholder="Cols" bind:value={cols} />
            {#if imageGrid?.length > 0}
                <div
                    class="mx-auto flex flex-col gap-1 max-w-96 bg-red-500 rounded border-red-500 border-4 overflow-hidden"
                >
                    {#each imageGrid as imageRow}
                        <div class="flex flex-row gap-1">
                            {#each imageRow as image}
                                <img src={image} alt="" class="w-full" />
                            {/each}
                        </div>
                    {/each}
                </div>
                <Button onclick={process}>Process</Button>
            {/if}
        </div>
    </div>
{:else if page == 1}
    <div class="container mx-auto p-3">
        <h1 class="text-4xl">Wordsearch Solver</h1>
        <div class="flex flex-col gap-3">
            Confirm this is correct and fill in any missing values
            <div class="relative">
                <div
                    class="mx-auto flex flex-col gap-1 max-w-96 bg-black-500 rounded overflow-hidden"
                >
                    {#each imageGrid as imageRow, _row}
                        <div class="flex flex-row gap-1">
                            {#each imageRow as image, _col}
                                <div class="relative">
                                    <img
                                        src={image}
                                        alt=""
                                        class="w-full opacity-50"
                                    />
                                    <input
                                        class={clsx(
                                            "absolute top-0 left-0 right-0 bottom-0 flex items-center justify-center opacity-75 text-red-500 p-0 text-center",
                                            !letterGrid[_row][_col] &&
                                                "bg-red-500/25",
                                        )}
                                        bind:value={letterGrid[_row][_col]}
                                    />
                                </div>
                            {/each}
                        </div>
                    {/each}
                </div>
            </div>
            <Button
                onclick={() => {
                    page = 2;
                }}>Continue</Button
            >
        </div>
    </div>
{:else if page == 2}
    <div class="container mx-auto p-3">
        <h1 class="text-4xl">Wordsearch Solver</h1>
        <div class="flex flex-col gap-3">
            Enter word list
            <Textarea bind:value={wordListInput}></Textarea>
            Or upload an image
            <Input type="file" bind:files={wordListScreenshotFiles} />
            <Button onclick={solve}>Solve</Button>
        </div>
    </div>
{/if}
