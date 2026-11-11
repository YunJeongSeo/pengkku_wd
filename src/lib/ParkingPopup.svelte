<script lang="ts" module>
	const HIDE_KEY = 'parkingPopupHideDate';

	function today() {
		const d = new Date();
		return `${d.getFullYear()}-${d.getMonth() + 1}-${d.getDate()}`;
	}

	/** 오늘 하루 보지 않기를 눌렀는지 여부 */
	export function isParkingPopupHidden() {
		try {
			return localStorage.getItem(HIDE_KEY) === today();
		} catch {
			return false;
		}
	}
</script>

<script lang="ts">
	let { open = $bindable() }: { open: boolean } = $props();
	let closing = $state(false);

	function close() {
		closing = true;
		setTimeout(() => {
			open = false;
			closing = false;
		}, 280);
	}

	function hideToday() {
		try {
			localStorage.setItem(HIDE_KEY, today());
		} catch {
			/* 저장 실패 시 그냥 닫기 */
		}
		close();
	}
</script>

{#if open || closing}
	<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions -->
	<div class="pk-overlay" class:closing onclick={close}>
		<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions -->
		<div class="pk-card" class:closing onclick={(e) => e.stopPropagation()}>
			<p class="pk-title">🚗 주차 및 교통 안내 🚗</p>
			<div class="pk-body">
				<p>당일 벡스코 행사로 인해<br />주차장이 혼잡할 수 있습니다.</p>
				<p>
					🚇 가급적 대중교통을 이용해 주시거나,<br />
					차량 이용 시에는 <strong>벡스코 제2전시장 주차장</strong>을<br />
					이용해 주시면 감사하겠습니다.
				</p>
				<p>하객 여러분의 너른 양해 부탁드립니다 🙏</p>
			</div>
			<div class="pk-actions">
				<button class="pk-btn pk-hide" onclick={hideToday}>오늘 하루 보지 않기</button>
				<button class="pk-btn pk-close" onclick={close}>닫기</button>
			</div>
		</div>
	</div>
{/if}

<style>
	.pk-overlay {
		position: fixed; inset: 0;
		z-index: 500;
		display: flex; align-items: center; justify-content: center;
		background: rgba(0, 0, 0, 0.45);
		animation: fade-in 0.3s ease forwards;
		padding: 1.5rem;
	}
	.pk-overlay.closing { animation: fade-out 0.28s ease forwards; }

	.pk-card {
		width: 100%; max-width: 360px;
		background: #fff;
		border-radius: 16px;
		padding: 2.4rem 1.8rem 1.6rem;
		text-align: center;
		animation: pop-in 0.32s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
	}
	.pk-card.closing { animation: pop-out 0.26s ease forwards; }

	.pk-title {
		font-family: TmoneyRoundWind, 'Noto Serif KR', serif;
		font-size: 18px; font-weight: 600;
		color: #1a1a1a; letter-spacing: -.02em;
		margin-bottom: 1.3rem;
	}
	.pk-body {
		font-family: TmoneyRoundWind, 'Noto Serif KR', serif;
		font-size: 14.5px; color: #555;
		line-height: 1.7;
		margin-bottom: 1.8rem;
		word-break: keep-all;
	}
	.pk-body p + p { margin-top: .8rem; }
	.pk-body strong { color: #1a1a1a; font-weight: 600; }

	.pk-actions { display: flex; gap: 8px; }
	.pk-btn {
		flex: 1; padding: .85rem .5rem;
		font-family: TmoneyRoundWind, 'Noto Serif KR', serif;
		font-size: 14.5px; border: none;
		border-radius: 10px; cursor: pointer;
		transition: background .15s;
	}
	.pk-hide { background: #f1f1f1; color: #666; }
	.pk-hide:hover { background: #e6e6e6; }
	.pk-close { background: #1a1a1a; color: #fff; }
	.pk-close:hover { background: #333; }

	@keyframes fade-in  { from { background: rgba(0,0,0,0); }    to { background: rgba(0,0,0,0.45); } }
	@keyframes fade-out { from { background: rgba(0,0,0,0.45); } to { background: rgba(0,0,0,0); }    }
	@keyframes pop-in   { from { opacity: 0; transform: scale(.85); } to { opacity: 1; transform: scale(1); } }
	@keyframes pop-out  { from { opacity: 1; transform: scale(1); }   to { opacity: 0; transform: scale(.85); } }
</style>
