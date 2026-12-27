<script lang="ts">
	import { Button, Heading } from 'lav-svelte';
	import type { Snippet } from 'svelte';
	import { onMount } from 'svelte';
	import { page } from '$app/state';
	import { consumeNote, existsNote } from '$lib/api';
	import { decrypt } from '$lib/crypto';
	import { t } from '$lib/i18n/index.svelte';

	type View =
		| { kind: 'checking' }
		| { kind: 'ready' }
		| { kind: 'gone' }
		| { kind: 'no-key' }
		| { kind: 'revealing' }
		| { kind: 'revealed'; text: string }
		| { kind: 'error'; message: string };

	let view = $state<View>({ kind: 'checking' });
	let keyFragment = $state('');

	const noteId = $derived(page.params.id ?? '');

	onMount(async () => {
		keyFragment = location.hash.replace(/^#/, '');
		if (!keyFragment) {
			view = { kind: 'no-key' };
			return;
		}
		if (!noteId) {
			view = { kind: 'gone' };
			return;
		}
		const ok = await existsNote(noteId);
		view = ok ? { kind: 'ready' } : { kind: 'gone' };
	});

	async function reveal() {
		view = { kind: 'revealing' };
		try {
			const r = await consumeNote(noteId);
			if (r === 'gone') {
				view = { kind: 'gone' };
				return;
			}
			const text = await decrypt(r.ciphertext, r.iv, keyFragment);
			view = { kind: 'revealed', text };
			history.replaceState(null, '', location.pathname);
		} catch (err) {
			view = { kind: 'error', message: err instanceof Error ? err.message : String(err) };
		}
	}
</script>

<!-- NotificationBanner は h2 以下のみ。ここではページ見出しの h1 を使う。 -->
{#snippet notice(variant: 'error' | 'info-2' | 'success', title: string, body: string, extra?: Snippet)}
	<div class="dads-notification-banner" data-style="standard" data-type={variant} role={variant === 'error' ? 'alert' : 'status'}>
		<h1 class="dads-notification-banner__heading">
			<span class="dads-notification-banner__icon" aria-hidden="true">
				{variant === 'success' ? '✓' : variant === 'error' ? '!' : 'ⓘ'}
			</span>
			<span class="dads-notification-banner__heading-text">{title}</span>
		</h1>
		<div class="dads-notification-banner__body">
			<p>{body}</p>
			{@render extra?.()}
		</div>
	</div>
{/snippet}

{#if view.kind === 'checking'}
	<p role="status">{t('reveal.checking')}</p>
{:else if view.kind === 'no-key'}
	{@render notice('error', t('reveal.no_key_title'), t('reveal.no_key_body'))}
{:else if view.kind === 'gone'}
	{@render notice('info-2', t('reveal.gone_title'), t('reveal.gone_body'))}
{:else if view.kind === 'ready'}
	<Heading headingLevel={1} size={28} class="mb-4">{t('reveal.ready_title')}</Heading>
	<p class="mb-6">{t('reveal.ready_body')}</p>
	<Button size="lg" onclick={reveal}>{t('reveal.reveal_button')}</Button>
{:else if view.kind === 'revealing'}
	<p role="status">{t('reveal.revealing')}</p>
{:else if view.kind === 'revealed'}
	{@const text = view.text}
	{#snippet secret()}<pre class="secret-text">{text}</pre>{/snippet}
	{@render notice('success', t('reveal.destroyed_title'), t('reveal.destroyed_note'), secret)}
{:else if view.kind === 'error'}
	{@const message = view.message}
	{#snippet detail()}<p class="detail">{message}</p>{/snippet}
	{@render notice('error', t('reveal.error_title'), t('reveal.error_body'), detail)}
{/if}

<style>
	.secret-text {
		white-space: pre-wrap;
		overflow-wrap: anywhere;
		border: 1px solid var(--lav-color-border-control);
		border-radius: var(--border-radius-8);
		background-color: var(--lav-color-bg);
		padding: 1rem;
		font-family: var(--font-family-mono);
		font-size: var(--font-size-16);
		line-height: var(--line-height-170);
		color: var(--lav-color-text);
	}

	.detail {
		color: var(--lav-color-text-muted);
		font-family: var(--font-family-mono);
	}
</style>
