<script lang="ts">
  import MyButton from "$lib/components/miscellaneous/MyButton.svelte";
  import type { categories, produits } from "@prisma/client";
  import { enhance } from "$app/forms";
  import Icon from "@iconify/svelte";
  import { triggerPopupForm } from "$lib/stores/popupStore.js";
  import { oneshotform } from "$lib/utils.js";

  export let data;
  export let form: { success: boolean; message: string };

  let quantite = 1;

  let proms: number | null = null;
  const listProms = Object.keys(data.proms)
    .map((e) => parseInt(e))
    .sort((a, b) => a - b);
  const listFams = Array.from({ length: 50 }, (_, i) => i + 1);

  let fams: number | null = null;
  let pg: { nums: number; id_pg: number; anciens_autorises: string[] } | null =
    null;
  // acheteur choisi : une fam's, ou un pg (proms + num)
  $: ready = fams != null || (!!proms && !!pg);

  const listNums = () =>
    data.proms[proms as keyof typeof data.proms].sort(
      (a, b) => a.nums - b.nums,
    );
  let categorie: categories | null;
  $: categorie = null;
  let product: produits | null = null;
  $: getProducts = data.products.filter(
    (e) => e.id_categorie == categorie?.id_categorie,
  );
  let rhopse_ancien: string | null = null;

  const reset = () => {
  pg = null;
    proms = null;
    fams = null;
    product = null;
    quantite = 1;
    (categorie = null), (isLoading = false);
  };
  const buttonClass = "bg-white h-14 text-black w-80 rounded-md";
  const choicesContainerClass =
    "mt-5 flex-grow w-full flex flex-col justify-center items-center gap-1";
  const coloredClass = "p-3 bg-fuchsia-500 text-4xl rounded-md";

  let isLoading = false;

  $: triggerPopupForm(form);
</script>

<a
  href={data.USER?.pg.proms == 224 ? `/boquette-${data.boquette.id_boquette}` : "/"}
  class="absolute top-3 left-3 w-8"
>
  <Icon icon="mdi:house" class="w-8 h-8" />
</a>

<div class="h-full w-full flex flex-col items-center p-1 text-white">
  <div class=" flex justify-center items-center">
    <p class="text-5xl font-zagoth mt-5">Rhopse {data.boquette.nom}</p>
  </div>

  {#if proms == undefined && fams == null}
    <p class="text-3xl font-zagoth mt-5">
      {data.famsBloque ? "Choix Prom's" : "Choix Prom's/Fam's"}
    </p>
    <div class="mt-5 w-full flex justify-around items-center">
      {#each listProms as p}
        <button
          on:click={() => (proms = p)}
          class="h-28 aspect-square rounded-md bg-red-700">{p}</button
        >
      {/each}
    </div>
    {#if !data.famsBloque}
      <div class="mt-5 flex-grow w-full grid gap-1 grid-cols-10">
        {#each listFams as f}
          <button
            on:click={() => (fams = f)}
            class="aspect-square rounded-md bg-fuchsia-700">{f}</button
          >
        {/each}
      </div>
    {/if}
  {/if}

  {#if proms && pg == undefined}
    <div class="mt-5 flex-grow w-full grid gap-1 grid-cols-10 grid-rows-[15]">
      {#each listNums() as n}
        {#if n.can_buy}
          <button
            on:click={() => (pg = n)}
            class="aspect-square rounded-md bg-red-700">{n.nums}</button
          >
        {:else}
          <div
            class="aspect-square rounded-md bg-gray-700 flex justify-center items-center"
          >
            {n.nums}
          </div>
        {/if}
      {/each}
    </div>
  {/if}

  {#if ready && categorie == null}
    <p class="text-3xl font-zagoth mt-5">Choix Categorie</p>
    <div class={choicesContainerClass}>
      {#each data.categories as cat}
        <button class={buttonClass} on:click={() => (categorie = cat)}>
          {cat.nom}
        </button>
      {/each}
    </div>
  {/if}

  {#if ready && categorie && product == null}
    <p class="text-3xl font-zagoth mt-5">Choix Boisson</p>
    <div class={choicesContainerClass}>
      {#each getProducts as prod}
        <button class={buttonClass} on:click={() => (product = prod)}>
          {prod.nom}
        </button>
      {/each}
    </div>
  {/if}

  <form
    use:oneshotform
    use:enhance={({ formData }) => {
      const q = Math.max(1, Math.floor(Number(quantite)) || 1);
      formData.set("produits", JSON.stringify([[product?.id_produit, q]]));
      return async ({ update }) => {
        reset();
        await update();
      };
    }}
    method="post"
    action={`?/rhopse`}
  >
    <!-- Validation -->
    {#if product && ready}
      <div hidden={product == null} class={choicesContainerClass}>
        <div class="text-4xl flex flex-col justify-center items-center gap-5">
          <p>Veux-tu rhopser</p>
          {#if fams != null}
            <div class="flex justify-center items-center text-3xl">
              <p class="mr-2">la fam's</p>
              <select bind:value={fams} class={coloredClass}>
                {#each listFams as f}
                  <option value={f}>{f}</option>
                {/each}
              </select>
            </div>
          {:else}
            <div class="flex justify-center items-center text-3xl">
              {#key proms}
                <select bind:value={pg} class={coloredClass}>
                  {#each listNums() as n}
                    <option value={n}>{n.nums}</option>
                  {/each}
                </select>
              {/key}
              <p class="mr-2 ml-2">ch</p>
              <select bind:value={proms} class={coloredClass}>
                {#each listProms as n}
                  <option value={n}>{n}</option>
                {/each}
              </select>
            </div>
          {/if}
          <p>pour un</p>
          <select bind:value={product} class="{coloredClass} w-80 text-center">
            {#each getProducts as n}
              <option value={n}>{n.nom}</option>
            {/each}
          </select>
          de la catégorie
          <select
            bind:value={categorie}
            class="{coloredClass} w-80 text-center"
          >
            {#each data.categories as n}
              <option value={n}>{n.nom}</option>
            {/each}
          </select>
          {#if fams != null}
            <input type="hidden" name="id_fams" value={`${fams}`} />
          {:else if pg != null}
            <select
              bind:value={rhopse_ancien}
              name="rhopse_ancien"
              class="{coloredClass} w-80 text-center"
            >
              {#each pg.anciens_autorises as n}
                <option value={n}>{n}</option>
              {/each}
            </select>
            <input type="hidden" name="id_pg" value={`${pg.id_pg}`} />
          {/if}
          <label class="flex items-center gap-3 text-3xl">
            <span>Quantité</span>
            <input
              type="number"
              min="1"
              step="1"
              bind:value={quantite}
              on:blur={() => (quantite = Math.max(1, Math.floor(Number(quantite)) || 1))}
              class="{coloredClass} w-28 text-center"
            />
          </label>
          <button type="submit" class="btn variant-filled-secondary text-3xl text-white">RHOPSER</button>
        </div>
      </div>
    {/if}

    <button type="button" class="w-14 mb-10" on:click={reset}>
      <Icon class="text-6xl" icon="mdi:circle-arrows" />
    </button>
  </form>
</div>