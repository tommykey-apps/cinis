<script lang="ts">
	import { Select } from 'lav-svelte';
	import { themeState, type Theme } from '$lib/theme.svelte';
	import { t } from '$lib/i18n/index.svelte';

	function onChange(e: Event) {
		const v = (e.currentTarget as HTMLSelectElement).value as Theme;
		themeState.set(v);
	}
</script>

<div class="flex items-center gap-2">
	<label for="theme-select" class="switcher-label">{t('theme.label')}</label>
	<Select id="theme-select" size="sm" value={themeState.current} onchange={onChange}>
		<option value="system">{t('theme.system')}</option>
		<option value="light">{t('theme.light')}</option>
		<option value="dark">{t('theme.dark')}</option>
	</Select>
</div>

<style>
	.switcher-label {
		color: var(--lav-color-text-muted);
	}
</style>
