<script lang="ts">
	import { Button, FormControlLabel, Heading, InputText, NotificationBanner, Select, Textarea } from 'lav-svelte';
	import { encrypt } from '$lib/crypto';
	import { createNote } from '$lib/api';
	import { t } from '$lib/i18n/index.svelte';

	const MAX_LENGTH = 8000;

	let plaintext = $state('');
	let expiresIn = $state(3600);
	let url = $state<string | null>(null);
	let submitting = $state(false);
	let error = $state<string | null>(null);
	let copied = $state(false);

	const expiryOptions = [
		{ key: '5m', value: 300 },
		{ key: '1h', value: 3600 },
		{ key: '1d', value: 86400 },
		{ key: '7d', value: 604800 }
	] as const;

	const exceeded = $derived(plaintext.length > MAX_LENGTH);

	async function handleSubmit(e: SubmitEvent) {
		e.preventDefault();
		if (!plaintext.trim() || exceeded) return;
		submitting = true;
		error = null;
		copied = false;
		try {
			const { ciphertext, iv, key } = await encrypt(plaintext);
			const res = await createNote(ciphertext, iv, expiresIn);
			url = `${location.origin}/s/${res.id}#${key}`;
		} catch (err) {
			error = err instanceof Error ? err.message : String(err);
		} finally {
			submitting = false;
		}
	}

	async function copyUrl() {
		if (!url) return;
		await navigator.clipboard.writeText(url);
		copied = true;
		setTimeout(() => (copied = false), 2000);
	}

	// lav のアイコン名は日本語固定。意味は翻訳済みの見出しで伝える。
	function decorativeIcon(banner: HTMLElement) {
		banner.querySelector('svg[role="img"]')?.setAttribute('aria-hidden', 'true');
	}

	function reset() {
		plaintext = '';
		url = null;
		error = null;
		copied = false;
	}
</script>

<Heading headingLevel={1} size={28} class="mb-6">{t('create.heading')}</Heading>

{#if url}
	<NotificationBanner
		variant="success"
		heading={t('create.result_title')}
		closeButton={false}
		role="status"
		{@attach decorativeIcon}
	>
		<p>{t('create.result_note')}</p>
		<FormControlLabel for="share-url" size="sm" label={t('create.result_label')}>
			<InputText type="text" readonly value={url} onclick={(e) => e.currentTarget.select()} />
		</FormControlLabel>
		{#snippet actions()}
			<Button variant="text" onclick={reset}>{t('create.reset')}</Button>
			<Button variant="outline" onclick={copyUrl}>
				{copied ? t('create.copied') : t('create.copy')}
			</Button>
		{/snippet}
	</NotificationBanner>
{:else}
	<form onsubmit={handleSubmit} novalidate class="flex flex-col gap-8">
		<FormControlLabel
			for="secret"
			label={t('create.label_secret')}
			status={t('create.required')}
			support={t('create.secret_support')}
		>
			<Textarea
				rows={8}
				bind:value={plaintext}
				aria-required="true"
				aria-invalid={error || exceeded ? 'true' : undefined}
				aria-describedby={error ? 'secret-error secret-counter' : 'secret-counter'}
			/>
			<span id="secret-counter" class="dads-textarea__counter" data-exceeded={exceeded ? '' : undefined}>
				{t('create.counter', { count: plaintext.length.toLocaleString(), max: MAX_LENGTH.toLocaleString() })}
			</span>
			{#if error}
				<span id="secret-error" class="dads-textarea__error-text" role="alert">{error}</span>
			{/if}
		</FormControlLabel>

		<FormControlLabel for="expires" label={t('create.label_expires')} support={t('create.expires_support')}>
			<Select bind:value={expiresIn}>
				{#each expiryOptions as opt (opt.key)}
					<option value={opt.value}>{t(`create.expiry.${opt.key}`)}</option>
				{/each}
			</Select>
		</FormControlLabel>

		<div>
			<Button type="submit" size="lg" disabled={submitting || !plaintext.trim() || exceeded}>
				{submitting ? t('create.submitting') : t('create.submit')}
			</Button>
		</div>
	</form>
{/if}

<style>
	:global(#secret), :global(#share-url) {
		width: 100%;
	}

	:global(#share-url) {
		font-family: var(--font-family-mono);
	}
</style>
