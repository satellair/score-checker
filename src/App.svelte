<script lang="ts">
	import { copy } from "svelte-copy";
	import copyIcon from "./assets/copy.svg";
	const id = import.meta.env.VITE_ADMIN_ID;

	let pScore: number[] = $state([]);
	let dxScore: number[] = $state([]);
	let pScoreDisplay: string = $derived(`{${pScore.filter(Number).toString()}}`);
	let dxScoreDisplay: string = $derived(
		`{${dxScore.filter(Number).toString()}}`,
	);
	let sumPScore: number = $derived.by(() =>
		pScore.filter(Number).reduce((acc, curr) => +(acc + curr).toFixed(4), 0),
	);
	let sumDxScore: number = $derived.by(() =>
		dxScore.length
			? dxScore.filter(Number).reduce((acc, curr) => acc + curr)
			: 0,
	);
	let linkInput = $state("");
	let loading = $state(false);
	let images: string[] = $state([]);
	let scoreManual: string = $state("");
	let scoreManualSum = $derived.by(() =>
		scoreManual
			.replace(/[{}]/g, "")
			.split(",")
			.map(Number)
			.filter(Number)
			.reduce((acc, curr) => +(acc + curr).toFixed(4), 0),
	);
	function clearField() {
		pScore = [];
		dxScore = [];
	}

	async function handleSubmit(e: Event) {
		e.preventDefault();
		loading = true;
		const urls = linkInput
			.replace(/[{}""'']/g, "")
			.split(",")
			.map((u) => u.trim().replace(/\s/g, "%20"))
			.filter((u) => u.length > 0);
		console.log(urls);
		images = urls;
		linkInput = "";
		loading = false;
	}
</script>

<main>
	<h1>Donmai amateur league Temp Score Checker</h1>
	<form onsubmit={handleSubmit}>
		<input type="text" bind:value={linkInput} />
		<button type="submit">Get Images</button>
	</form>
	{#if images.length > 0}
		<p>images: {images.length}</p>
		<div class="image-container">
			{#each images as img, i}
				<div class="image-wrapper">
					<img src={img} alt="score image" class="score-image" />
					<div>
						<label for={`pScore-${i}`}>%:</label>
						<input type="number" bind:value={pScore[i]} id={`pScore-${i}`} />
					</div>
					<div>
						<label for={`dxScore-${i}`}>DX:</label>
						<input type="number" bind:value={dxScore[i]} />
					</div>
				</div>
			{/each}
		</div>
	{:else}
		<p>No images 4 display yet</p>
	{/if}
	<button type="button" onclick={clearField}>clear score</button>
	<div class="score-container">
		<p>
			score is
			<span class="codeblock">
				{pScoreDisplay}
				<button use:copy={pScoreDisplay} class="copy-button">
					<img src={copyIcon} alt="copy" class="copy-icon" />
				</button>
			</span>
		</p>
		<p>
			dx is
			<span class="codeblock">
				{dxScoreDisplay}
				<button use:copy={dxScoreDisplay} class="copy-button">
					<img src={copyIcon} alt="copy" class="copy-icon" />
				</button>
			</span>
		</p>
		<p>
			sum score is
			<span class="codeblock">
				{sumPScore}
				<button use:copy={sumPScore.toString()} class="copy-button">
					<img src={copyIcon} alt="copy" class="copy-icon" />
				</button>
			</span>
		</p>
		<p>
			sum dx is
			<span class="codeblock">
				{sumDxScore}
				<button use:copy={sumDxScore.toString()} class="copy-button">
					<img src={copyIcon} alt="copy" class="copy-icon" />
				</button>
			</span>
		</p>
		<p>
			id:
			<span class="codeblock">
				**************************
				<button use:copy={id} class="copy-button">
					<img src={copyIcon} alt="copy" class="copy-icon" />
				</button>
			</span>
		</p>
		<input type="text" bind:value={scoreManual} />
		<p>
			manual score sum
			<span class="codeblock">
				{scoreManualSum}
				<button use:copy={scoreManualSum.toString()} class="copy-button">
					<img src={copyIcon} alt="copy" class="copy-icon" />
				</button>
			</span>
		</p>
	</div>
</main>

<style>
	form {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
	}
	.codeblock {
		background-color: #f5f5f5;
		width: fit-content;
		padding: 0.5rem;
		border-radius: 4px;
		font-family: monospace;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}
	.score-container {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0rem;
		padding-top: 3rem;
	}
	.score-container > p {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
	}
	.image-container {
		display: grid;
		grid-auto-flow: column;
		align-items: center;
		gap: 1rem;
	}
	.score-image {
		max-width: 350px;
	}
	.copy-icon {
		width: 1rem;
		height: 1rem;
	}
	.copy-button {
		background-color: transparent;
		border: none;
		padding: 2px;
		cursor: pointer;
		display: grid;
		width: fit-content;
		height: fit-content;
		place-items: center;
	}
</style>
