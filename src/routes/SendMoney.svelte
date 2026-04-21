<script lang="ts">
  import { Button } from 'bits-ui';
  import {
    ChevronDown,
    ArrowRight,
    Info,
    Tag,
    Clock,
    ChevronLeft,
  } from 'lucide-svelte';

  type Props = { onBack: () => void; onContinue: (data: { amount: number; sendCurrency: string; receiveCurrency: string; promoApplied: boolean }) => void };
  let { onBack, onContinue }: Props = $props();

  const currencies = ['EUR', 'USD', 'GBP', 'PLN', 'RON'];
  const flags: Record<string, string> = {
    EUR: '🇪🇺', USD: '🇺🇸', GBP: '🇬🇧', PLN: '🇵🇱', RON: '🇷🇴',
  };
  const rates: Record<string, number> = {
    EUR: 1, USD: 1.0851, GBP: 0.8574, PLN: 4.2680, RON: 4.9730,
  };

  let sendAmount = $state('100');
  let sendCurrency = $state('EUR');
  let receiveCurrency = $state('USD');
  let promoOpen = $state(false);
  let promoCode = $state('');
  let promoApplied = $state(false);

  const TRANSFER_FEE = 0.99;
  const SERVICE_FEE_RATE = 0.005;

  const numericAmount = $derived(parseFloat(sendAmount.replace(/,/g, '')) || 0);
  const serviceFee = $derived(parseFloat((numericAmount * SERVICE_FEE_RATE).toFixed(2)));
  const totalFee = $derived(promoApplied ? 0 : parseFloat((TRANSFER_FEE + serviceFee).toFixed(2)));
  const fxRate = $derived(rates[receiveCurrency] / rates[sendCurrency]);
  const netAmount = $derived(Math.max(0, numericAmount - totalFee));
  const recipientGets = $derived(parseFloat((netAmount * fxRate).toFixed(2)));

  const symbol: Record<string, string> = {
    EUR: '€', USD: '$', GBP: '£', PLN: 'zł', RON: 'lei',
  };

  function handleSendInput(e: Event) {
    const v = (e.target as HTMLInputElement).value.replace(/[^0-9.]/g, '');
    sendAmount = v;
  }

  function applyPromo() {
    if (promoCode.trim().toLowerCase() === 'remit0') {
      promoApplied = true;
    }
  }
</script>

<div class="flex flex-col min-h-dvh pb-10 overflow-y-auto">
  <header class="flex items-center gap-3 px-5 pt-14 pb-5">
    <button
      onclick={onBack}
      class="w-9 h-9 rounded-full bg-[#161B22] border border-white/6 flex items-center justify-center cursor-pointer hover:bg-[#1C2128] transition-colors"
      aria-label="Go back"
    >
      <ChevronLeft size={18} class="text-[#E6EDF3]" />
    </button>
    <h1 class="text-[17px] font-semibold text-[#E6EDF3] tracking-[-0.01em]">Send Money</h1>
  </header>

  <div class="px-5 flex flex-col gap-3">

    <div class="rounded-2xl bg-[#161B22] border border-white/6 p-4">
      <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-3">You send</p>
      <div class="flex items-center gap-3">
        <div class="relative flex-1">
          <span class="absolute left-0 top-1/2 -translate-y-1/2 text-[28px] font-bold text-[#7D8590] pointer-events-none select-none">
            {symbol[sendCurrency]}
          </span>
          <input
            type="text"
            inputmode="decimal"
            value={sendAmount}
            oninput={handleSendInput}
            class="w-full bg-transparent text-[32px] font-bold text-[#E6EDF3] tracking-[-0.03em] outline-none pl-9 placeholder:text-[#3D444D] caret-[#22C55E]"
            placeholder="0"
          />
        </div>
        <div class="relative">
          <select
            bind:value={sendCurrency}
            class="appearance-none bg-[#0D1117] border border-white/8 rounded-xl pl-3 pr-8 py-2.5 text-[14px] font-semibold text-[#E6EDF3] cursor-pointer outline-none focus:border-[#22C55E]/40 transition-colors"
          >
            {#each currencies as c}
              <option value={c}>{flags[c]} {c}</option>
            {/each}
          </select>
          <ChevronDown size={13} class="absolute right-2.5 top-1/2 -translate-y-1/2 text-[#7D8590] pointer-events-none" />
        </div>
      </div>
    </div>

    <div class="flex items-center gap-3 px-1">
      <div class="flex-1 h-px bg-white/6"></div>
      <div class="flex items-center gap-1.5 bg-[#161B22] border border-white/6 rounded-full px-3 py-1.5">
        <ArrowRight size={12} class="text-[#22C55E]" />
        <span class="text-[11px] font-semibold text-[#7D8590]">
          1 {sendCurrency} = {fxRate.toFixed(4)} {receiveCurrency}
        </span>
      </div>
      <div class="flex-1 h-px bg-white/6"></div>
    </div>

    <div class="rounded-2xl bg-[#161B22] border border-white/6 p-4">
      <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-3">Recipient gets</p>
      <div class="flex items-center gap-3">
        <div class="flex-1">
          <p class="text-[32px] font-bold text-[#22C55E] tracking-[-0.03em] tabular-nums leading-none">
            {symbol[receiveCurrency]}{recipientGets.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}
          </p>
        </div>
        <div class="relative">
          <select
            bind:value={receiveCurrency}
            class="appearance-none bg-[#0D1117] border border-white/8 rounded-xl pl-3 pr-8 py-2.5 text-[14px] font-semibold text-[#E6EDF3] cursor-pointer outline-none focus:border-[#22C55E]/40 transition-colors"
          >
            {#each currencies as c}
              <option value={c}>{flags[c]} {c}</option>
            {/each}
          </select>
          <ChevronDown size={13} class="absolute right-2.5 top-1/2 -translate-y-1/2 text-[#7D8590] pointer-events-none" />
        </div>
      </div>
    </div>

    <div class="rounded-2xl bg-[#161B22] border border-white/6 overflow-hidden">
      <div class="px-4 py-3 border-b border-white/4">
        <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590]">Fee breakdown</p>
      </div>

      <div class="px-4 py-3 flex items-center justify-between border-b border-white/4">
        <div class="flex items-center gap-2">
          <span class="text-[13px] text-[#7D8590]">Transfer fee</span>
          <Info size={12} class="text-[#7D8590]/50" />
        </div>
        <span class="text-[13px] font-medium tabular-nums {promoApplied ? 'line-through text-[#7D8590]' : 'text-[#E6EDF3]'}">
          {symbol[sendCurrency]}{TRANSFER_FEE.toFixed(2)}
        </span>
      </div>

      <div class="px-4 py-3 flex items-center justify-between border-b border-white/4">
        <div class="flex items-center gap-2">
          <span class="text-[13px] text-[#7D8590]">Service fee</span>
          <span class="text-[11px] text-[#7D8590]/60 bg-white/4 rounded px-1.5 py-0.5">0.5%</span>
        </div>
        <span class="text-[13px] font-medium tabular-nums {promoApplied ? 'line-through text-[#7D8590]' : 'text-[#E6EDF3]'}">
          {symbol[sendCurrency]}{serviceFee.toFixed(2)}
        </span>
      </div>

      <div class="px-4 py-3 flex items-center justify-between">
        <span class="text-[13px] font-semibold text-[#E6EDF3]">Total fee</span>
        <div class="flex items-center gap-2">
          {#if promoApplied}
            <span class="text-[11px] font-semibold text-[#22C55E] bg-[#22C55E]/10 rounded-full px-2 py-0.5">FREE</span>
          {/if}
          <span class="text-[13px] font-semibold tabular-nums {promoApplied ? 'line-through text-[#7D8590]' : 'text-[#E6EDF3]'}">
            {symbol[sendCurrency]}{(TRANSFER_FEE + serviceFee).toFixed(2)}
          </span>
        </div>
      </div>
    </div>

    <div class="rounded-2xl bg-[#161B22] border border-white/6 px-4 py-3 flex items-center gap-3">
      <div class="w-7 h-7 rounded-full bg-[#22C55E]/10 flex items-center justify-center shrink-0">
        <Clock size={14} class="text-[#22C55E]" />
      </div>
      <div>
        <p class="text-[13px] font-medium text-[#E6EDF3]">Estimated delivery</p>
        <p class="text-[12px] text-[#7D8590] mt-0.5">In minutes · Bank transfer or card</p>
      </div>
    </div>

    {#if !promoOpen}
      <button
        onclick={() => promoOpen = true}
        class="flex items-center gap-2 text-[13px] text-[#7D8590] hover:text-[#E6EDF3] transition-colors cursor-pointer self-start"
      >
        <Tag size={14} />
        Have a promo code?
      </button>
    {:else}
      <div class="rounded-2xl bg-[#161B22] border border-white/6 p-4">
        <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-3">Promo code</p>
        <div class="flex gap-2">
          <input
            type="text"
            bind:value={promoCode}
            placeholder="e.g. REMIT0"
            class="flex-1 bg-[#0D1117] border border-white/8 rounded-xl px-3 py-2.5 text-[14px] text-[#E6EDF3] placeholder:text-[#3D444D] outline-none focus:border-[#22C55E]/40 transition-colors"
          />
          <Button.Root
            onclick={applyPromo}
            class="px-4 rounded-xl bg-[#22C55E]/10 border border-[#22C55E]/20 text-[#22C55E] font-semibold text-[13px] hover:bg-[#22C55E]/20 transition-colors cursor-pointer"
          >
            Apply
          </Button.Root>
        </div>
        {#if promoApplied}
          <p class="text-[12px] text-[#22C55E] mt-2">✓ Code applied — all fees waived!</p>
        {:else if promoCode.length > 0}
          <p class="text-[12px] text-[#E5534B] mt-2">Invalid code. Try REMIT0 for demo.</p>
        {/if}
      </div>
    {/if}

  </div>

  <div class="px-5 mt-5">
    <Button.Root
      disabled={numericAmount <= 0}
      onclick={() => onContinue({ amount: numericAmount, sendCurrency, receiveCurrency, promoApplied })}
      class="w-full flex items-center justify-center gap-2.5 bg-[#22C55E] hover:bg-[#16A34A] active:bg-[#15803D] disabled:bg-[#22C55E]/30 disabled:cursor-not-allowed text-[#0B0F0C] font-semibold text-[15px] h-14 rounded-2xl transition-colors duration-150 cursor-pointer"
    >
      Continue
      <ArrowRight size={18} />
    </Button.Root>
    <p class="text-center text-[11px] text-[#7D8590] mt-3">
      No hidden fees · FCA regulated · 256-bit encryption
    </p>
  </div>
</div>
