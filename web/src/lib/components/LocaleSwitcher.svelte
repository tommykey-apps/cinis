<script lang="ts">
	import { Select } from 'lav-svelte';
	import { localeState, type Locale } from '$lib/i18n/index.svelte';

	function onChange(e: Event) {
		const v = (e.currentTarget as HTMLSelectElement).value as Locale;
		localeState.set(v);
	}
</script>

<div class="flex items-center gap-2">
	<label for="locale-select" class="locale-label">Language</label>
	<Select id="locale-select" size="sm" value={localeState.current} onchange={onChange}>
		<option value="ja" lang="ja">日本語</option>
		<option value="en" lang="en">English</option>
	</Select>
</div>

<style>
	.locale-label {
		color: var(--lav-color-text-muted);
	}
</style>
