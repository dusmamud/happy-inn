<script lang="ts">
	// Scroll-reveal wrapper powered by Motion (motion.dev — the Framer Motion
	// team's framework-agnostic successor). Animates transform + opacity only,
	// honours prefers-reduced-motion, and is progressively enhanced: without
	// JS the content is simply visible.
	import { animate, inView } from 'motion';
	import type { Snippet } from 'svelte';

	type Props = { children: Snippet; delay?: number; class?: string };
	let { children, delay = 0, class: className = '' }: Props = $props();
	let el: HTMLDivElement | undefined = $state();

	$effect(() => {
		if (!el) return;
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		el.style.opacity = '0';
		let revealed = false;
		let fallback: number | undefined;
		const reveal = () => {
			if (revealed || !el) return;
			revealed = true;
			if (fallback) window.clearInterval(fallback);
			animate(
				el,
				{ opacity: [0, 1], y: [26, 0] },
				{ duration: 0.7, delay, ease: [0.22, 1, 0.36, 1] }
			);
		};
		const stop = inView(el, reveal, { amount: 0.2 });
		// Fallback: inView can miss an element (very fast scroll, observer
		// quirks). Never leave content stuck at opacity: 0 — once an element
		// has reached (or scrolled past) the near-viewport zone, reveal it
		// even if the observer never fired.
		fallback = window.setInterval(() => {
			if (revealed || !el) return;
			if (el.getBoundingClientRect().top < window.innerHeight * 1.5) {
				reveal();
			}
		}, 300);
		return () => {
			stop();
			if (fallback) window.clearInterval(fallback);
		};
	});
</script>

<div bind:this={el} class={className}>
	{@render children()}
</div>
