<script>
	import { site } from '#lib/content.js';
</script>

<svelte:head>
	<title>{site.name}, психолог</title>
	<meta name="description" content={site.lead} />
</svelte:head>

<main class="mx-auto max-w-3xl px-6">
	<header class="py-6">
		<p class="font-semibold">{site.name}</p>
		<p class="text-sm">{site.role}</p>
	</header>

	<section class="py-16 sm:py-24">
		<h1 class="font-display text-4xl leading-tight text-balance sm:text-6xl">{site.title}</h1>
		<p class="mt-6 max-w-xl text-lg">{site.lead}</p>
		<a class="mt-8 inline-block rounded-full bg-sun px-6 py-3 font-semibold" href={site.telegram}>
			Написать в Telegram
		</a>
	</section>

	<section class="border-t border-pine/30 py-12">
		<h2 class="font-display text-2xl">С чем можно прийти</h2>
		<ul class="mt-4 grid gap-2 sm:grid-cols-2">
			{#each site.topics as topic (topic)}
				<li>{topic}</li>
			{/each}
		</ul>
	</section>

	<section class="border-t border-pine/30 py-12">
		<h2 class="font-display text-2xl">Обо мне</h2>
		<p class="mt-4">{site.about}</p>
	</section>

	<section class="border-t border-pine/30 py-12">
		<h2 class="font-display text-2xl">Как проходят встречи</h2>
		<dl class="mt-4 space-y-2">
			{#each site.format as item (item.label)}
				<div class="flex justify-between gap-4">
					<dt>{item.label}</dt>
					<dd class="text-right font-semibold">{item.value}</dd>
				</div>
			{/each}
		</dl>
	</section>
</main>
