<script lang="ts">
  import { Button } from 'bits-ui';
  import {
    ChevronLeft,
    Info,
    ShieldCheck,
    ArrowRight,
    TrendingDown,
    BadgeCheck,
  } from 'lucide-svelte';

  type Props = {
    onBack: () => void;
    onContinue: () => void;
    amount: number;
    sendCurrency: string;
    receiveCurrency: string;
    promoApplied: boolean;
  };
  let { onBack, onContinue, amount, sendCurrency, receiveCurrency, promoApplied }: Props = $props();

  const rates: Record<string, number> = {
    EUR: 1, USD: 1.0851, GBP: 0.8574, PLN: 4.2680, RON: 4.9730,
  };
  const midMarketRates: Record<string, number> = {
    EUR: 1, USD: 1.0920, GBP: 0.8610, PLN: 4.2890, RON: 4.9980,
  };
  const symbols: Record<string, string> = {
    EUR: '€', USD: '$', GBP: '£', PLN: 'zł', RON: 'lei',
  };

  const sendSymbol = $derived(symbols[sendCurrency]);
  const receiveSymbol = $derived(symbols[receiveCurrency]);
  const actualRate = $derived(rates[receiveCurrency] / rates[sendCurrency]);
  const midMarketRate = $derived(midMarketRates[receiveCurrency] / midMarketRates[sendCurrency]);
  const marginPct = $derived((((midMarketRate - actualRate) / midMarketRate) * 100).toFixed(2));

  const TRANSFER_FEE = 0.99;
  const SERVICE_FEE_RATE = 0.005;

  const transferFee = $derived(promoApplied ? 0 : TRANSFER_FEE);
  const serviceFee = $derived(promoApplied ? 0 : parseFloat((amount * SERVICE_FEE_RATE).toFixed(2)));
  const totalFees = $derived(parseFloat((transferFee + serviceFee).toFixed(2)));
  const netSend = $derived(parseFloat((amount - totalFees).toFixed(2)));
  const recipientGets = $derived(parseFloat((netSend * actualRate).toFixed(2)));

  type Tooltip = string | null;
  let activeTooltip = $state<Tooltip>(null);

  function toggleTooltip(id: string) {
    activeTooltip = activeTooltip === id ? null : id;
  }

  const tooltips: Record<string, string> = {
    actual: 'The rate we use to convert your money, which includes our small margin.',
    midmarket: "The mid-market rate is the midpoint between global buy and sell prices. No one trades at this rate — it's a reference benchmark.",
    margin: 'The difference between our rate and the mid-market rate. This is how we stay competitive while keeping transfer fees low.',
    transfer: 'A flat fee charged per transfer to cover processing costs.',
    service: '0.5% of the send amount, covering compliance and security checks.',
  };
</script>

<div class="flex flex-col min-h-dvh pb-10 overflow-y-auto">
  <header class="flex items-center gap-3 px-5 pt-14 pb-5">
    <button
      onclick={onBack}
      class="w-9 h-9 rounded-full bg-[#161B22] border border-white/6 flex items-center justify-center cursor-pointer hover:bg-[#1C2128] transition-colors shrink-0"
      aria-label="Go back"
    >
      <ChevronLeft size={18} class="text-[#E6EDF3]" />
    </button>
    <div>
      <h1 class="text-[17px] font-semibold text-[#E6EDF3] tracking-[-0.01em]">Fee Breakdown</h1>
      <p class="text-[11px] text-[#7D8590] mt-0.5">Full cost transparency</p>
    </div>
  </header>

  <div class="px-5 flex flex-col gap-3">

    <div class="rounded-2xl bg-[#161B22] border border-white/6 overflow-hidden">
      <div class="grid grid-cols-2 divide-x divide-white/4">
        <div class="px-4 py-4">
          <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-2">You send</p>
          <p class="text-[26px] font-bold text-[#E6EDF3] tracking-[-0.03em] tabular-nums leading-none">
            {sendSymbol}{amount.toFixed(2)}
          </p>
          <p class="text-[12px] text-[#7D8590] mt-1.5">{sendCurrency} · Base amount</p>
        </div>
        <div class="px-4 py-4">
          <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-2">Recipient gets</p>
          <p class="text-[26px] font-bold text-[#22C55E] tracking-[-0.03em] tabular-nums leading-none">
            {receiveSymbol}{recipientGets.toFixed(2)}
          </p>
          <p class="text-[12px] text-[#7D8590] mt-1.5">{receiveCurrency} · After fees</p>
        </div>
      </div>

      <div class="px-4 py-3 bg-white/2 border-t border-white/4 flex items-center gap-2">
        <BadgeCheck size={14} class="text-[#22C55E] shrink-0" />
        <p class="text-[12px] text-[#7D8590]">
          No hidden fees — every charge is listed below
        </p>
      </div>
    </div>

    <div class="rounded-2xl bg-[#161B22] border border-white/6 overflow-hidden">
      <div class="px-4 py-3 border-b border-white/4">
        <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590]">Exchange rate</p>
      </div>

      <div class="px-4 py-3 flex items-start justify-between gap-3 border-b border-white/4">
        <div class="flex items-center gap-2 min-w-0">
          <span class="text-[13px] text-[#E6EDF3] font-medium">Our rate</span>
          <button onclick={() => toggleTooltip('actual')} class="cursor-pointer shrink-0" aria-label="Info">
            <Info size={13} class="text-[#7D8590]/60 hover:text-[#7D8590] transition-colors" />
          </button>
        </div>
        <span class="text-[13px] font-semibold text-[#E6EDF3] tabular-nums shrink-0">
          1 {sendCurrency} = {actualRate.toFixed(4)} {receiveCurrency}
        </span>
      </div>
      {#if activeTooltip === 'actual'}
        <div class="px-4 py-2.5 bg-[#0D1117] border-b border-white/4">
          <p class="text-[12px] text-[#7D8590] leading-relaxed">{tooltips.actual}</p>
        </div>
      {/if}

      <div class="px-4 py-3 flex items-start justify-between gap-3 border-b border-white/4">
        <div class="flex items-center gap-2 min-w-0">
          <span class="text-[13px] text-[#7D8590]">Mid-market rate</span>
          <button onclick={() => toggleTooltip('midmarket')} class="cursor-pointer shrink-0" aria-label="Info">
            <Info size={13} class="text-[#7D8590]/60 hover:text-[#7D8590] transition-colors" />
          </button>
        </div>
        <span class="text-[13px] text-[#7D8590] tabular-nums shrink-0">
          1 {sendCurrency} = {midMarketRate.toFixed(4)} {receiveCurrency}
        </span>
      </div>
      {#if activeTooltip === 'midmarket'}
        <div class="px-4 py-2.5 bg-[#0D1117] border-b border-white/4">
          <p class="text-[12px] text-[#7D8590] leading-relaxed">{tooltips.midmarket}</p>
        </div>
      {/if}

      <div class="px-4 py-3 flex items-start justify-between gap-3">
        <div class="flex items-center gap-2 min-w-0">
          <span class="text-[13px] text-[#7D8590]">Rate margin</span>
          <button onclick={() => toggleTooltip('margin')} class="cursor-pointer shrink-0" aria-label="Info">
            <Info size={13} class="text-[#7D8590]/60 hover:text-[#7D8590] transition-colors" />
          </button>
        </div>
        <div class="flex items-center gap-1.5 shrink-0">
          <TrendingDown size={12} class="text-[#7D8590]" />
          <span class="text-[13px] text-[#7D8590] tabular-nums">{marginPct}%</span>
        </div>
      </div>
      {#if activeTooltip === 'margin'}
        <div class="px-4 py-2.5 bg-[#0D1117] border-t border-white/4">
          <p class="text-[12px] text-[#7D8590] leading-relaxed">{tooltips.margin}</p>
        </div>
      {/if}
    </div>

    <div class="rounded-2xl bg-[#161B22] border border-white/6 overflow-hidden">
      <div class="px-4 py-3 border-b border-white/4">
        <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590]">Fees</p>
      </div>

      <div class="px-4 py-3 flex items-start justify-between gap-3 border-b border-white/4">
        <div class="flex items-center gap-2 min-w-0">
          <span class="text-[13px] text-[#7D8590]">Transfer fee</span>
          <button onclick={() => toggleTooltip('transfer')} class="cursor-pointer shrink-0" aria-label="Info">
            <Info size={13} class="text-[#7D8590]/60 hover:text-[#7D8590] transition-colors" />
          </button>
        </div>
        <span class="text-[13px] font-medium text-[#E6EDF3] tabular-nums shrink-0">
          {sendSymbol}{transferFee.toFixed(2)}
        </span>
      </div>
      {#if activeTooltip === 'transfer'}
        <div class="px-4 py-2.5 bg-[#0D1117] border-b border-white/4">
          <p class="text-[12px] text-[#7D8590] leading-relaxed">{tooltips.transfer}</p>
        </div>
      {/if}

      <div class="px-4 py-3 flex items-start justify-between gap-3 border-b border-white/4">
        <div class="flex items-center gap-2 min-w-0">
          <span class="text-[13px] text-[#7D8590]">Service fee</span>
          <div class="flex items-center gap-1.5">
            <span class="text-[11px] text-[#7D8590]/60 bg-white/4 rounded px-1.5 py-0.5">0.5%</span>
            <button onclick={() => toggleTooltip('service')} class="cursor-pointer shrink-0" aria-label="Info">
              <Info size={13} class="text-[#7D8590]/60 hover:text-[#7D8590] transition-colors" />
            </button>
          </div>
        </div>
        <span class="text-[13px] font-medium text-[#E6EDF3] tabular-nums shrink-0">
          {sendSymbol}{serviceFee.toFixed(2)}
        </span>
      </div>
      {#if activeTooltip === 'service'}
        <div class="px-4 py-2.5 bg-[#0D1117] border-b border-white/4">
          <p class="text-[12px] text-[#7D8590] leading-relaxed">{tooltips.service}</p>
        </div>
      {/if}

      <div class="px-4 py-3.5 flex items-center justify-between bg-white/2">
        <span class="text-[14px] font-semibold text-[#E6EDF3]">Total fees</span>
        <span class="text-[14px] font-bold text-[#E6EDF3] tabular-nums">
          {sendSymbol}{totalFees.toFixed(2)}
        </span>
      </div>
    </div>

    <div class="rounded-2xl bg-[#161B22] border border-[#22C55E]/20 overflow-hidden">
      <div class="px-4 py-4 flex items-center justify-between border-b border-white/4">
        <div>
          <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-1">Total you pay</p>
          <p class="text-[28px] font-bold text-[#E6EDF3] tracking-[-0.03em] tabular-nums leading-none">
            {sendSymbol}{amount.toFixed(2)}
          </p>
        </div>
        <div class="text-right">
          <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-1">They receive</p>
          <p class="text-[28px] font-bold text-[#22C55E] tracking-[-0.03em] tabular-nums leading-none">
            {receiveSymbol}{recipientGets.toFixed(2)}
          </p>
        </div>
      </div>

      <div class="px-4 py-3 flex items-center gap-2">
        <ShieldCheck size={14} class="text-[#22C55E] shrink-0" />
        <p class="text-[12px] text-[#7D8590]">
          FCA regulated · 256-bit encryption · No hidden charges
        </p>
      </div>
    </div>

    <Button.Root
      onclick={onContinue}
      class="w-full flex items-center justify-center gap-2.5 bg-[#22C55E] hover:bg-[#16A34A] active:bg-[#15803D] text-[#0B0F0C] font-semibold text-[15px] h-14 rounded-2xl transition-colors duration-150 cursor-pointer mt-1"
    >
      Confirm & Continue
      <ArrowRight size={18} />
    </Button.Root>

  </div>
</div>
