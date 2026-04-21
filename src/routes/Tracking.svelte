<script lang="ts">
  import { Button } from 'bits-ui';
  import {
    ChevronLeft,
    CheckCircle2,
    Circle,
    Loader,
    Clock,
    MessageCircle,
    Headphones,
    Copy,
    ArrowUpRight,
    PackageCheck,
  } from 'lucide-svelte';

  type Props = { onBack: () => void };
  let { onBack }: Props = $props();

  let copied = $state(false);
  const txId = 'TXN-2026-84F3A1';

  function copyId() {
    navigator.clipboard.writeText(txId);
    copied = true;
    setTimeout(() => (copied = false), 2000);
  }

  type StepStatus = 'done' | 'active' | 'upcoming';

  let delivered = $state(false);

  setTimeout(() => {
    delivered = true;
  }, 1500);

  const steps = $derived([
    { label: 'Transfer created',  sub: 'Today, 09:14 AM',                   status: 'done'     as StepStatus, badge: undefined },
    { label: 'Payment received',  sub: 'Today, 09:15 AM',                   status: 'done'     as StepStatus, badge: undefined },
    { label: 'Processing',        sub: delivered ? 'Today, 09:16 AM' : 'Verifying details · est. 2 min', status: (delivered ? 'done' : 'active') as StepStatus, badge: delivered ? undefined : 'Live' },
    { label: 'Delivered',         sub: delivered ? 'Today, 09:17 AM · Recipient notified' : 'Money arrives in recipient account', status: (delivered ? 'done' : 'upcoming') as StepStatus, badge: undefined },
  ]);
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
    <h1 class="text-[17px] font-semibold text-[#E6EDF3] tracking-[-0.01em]">Transfer Tracking</h1>
  </header>

  <div class="px-5 flex flex-col gap-3">

    <div class="rounded-2xl bg-[#161B22] border border-white/6 p-4">
      <div class="flex items-start justify-between gap-3">
        <div>
          <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-2">Sending to</p>
          <p class="text-[20px] font-bold text-[#E6EDF3] tracking-[-0.02em] leading-none">John Smith</p>
          <p class="text-[13px] text-[#7D8590] mt-1.5">john.smith@email.com</p>
        </div>
        <div class="text-right shrink-0">
          <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-2">Amount</p>
          <p class="text-[20px] font-bold text-[#22C55E] tracking-[-0.02em] leading-none tabular-nums">$108.51</p>
          <p class="text-[12px] text-[#7D8590] mt-1.5">from €100.00</p>
        </div>
      </div>

      <div class="mt-4 pt-4 border-t border-white/4 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-[12px] text-[#7D8590]">Ref:</span>
          <span class="text-[12px] font-mono font-medium text-[#E6EDF3]">{txId}</span>
        </div>
        <button
          onclick={copyId}
          class="flex items-center gap-1.5 text-[12px] font-medium transition-colors cursor-pointer {copied ? 'text-[#22C55E]' : 'text-[#7D8590] hover:text-[#E6EDF3]'}"
        >
          <Copy size={12} />
          {copied ? 'Copied!' : 'Copy'}
        </button>
      </div>
    </div>

    <div class="rounded-2xl border px-4 py-3 flex items-center gap-3 transition-all duration-700 {delivered ? 'bg-[#22C55E]/8 border-[#22C55E]/25' : 'bg-[#161B22] border-white/6'}">
      <div class="w-7 h-7 rounded-full flex items-center justify-center shrink-0 transition-all duration-500 {delivered ? 'bg-[#22C55E]/20' : 'bg-[#22C55E]/10'}">
        {#if delivered}
          <CheckCircle2 size={14} class="text-[#22C55E]" />
        {:else}
          <Clock size={14} class="text-[#22C55E]" />
        {/if}
      </div>
      <div class="flex-1 min-w-0">
        <p class="text-[13px] font-medium text-[#E6EDF3]">{delivered ? 'Money delivered!' : 'Estimated delivery'}</p>
        <p class="text-[12px] text-[#7D8590] mt-0.5">{delivered ? 'John Smith has been notified' : 'Today by 09:30 AM · in minutes'}</p>
      </div>
      <span class="text-[11px] font-semibold rounded-full px-2.5 py-1 shrink-0 transition-all duration-500 {delivered ? 'text-[#22C55E] bg-[#22C55E]/15' : 'text-[#22C55E] bg-[#22C55E]/10'}">
        {delivered ? '✓ Done' : 'In progress'}
      </span>
    </div>

    <div class="rounded-2xl bg-[#161B22] border border-white/6 overflow-hidden">
      <div class="px-4 py-3 border-b border-white/4">
        <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590]">Transfer status</p>
      </div>

      <div class="px-4 py-4">
        {#each steps as step, i}
          <div class="flex gap-4">
            <div class="flex flex-col items-center">
              <!-- Step icon bubble -->
              <div class="
                w-8 h-8 rounded-full flex items-center justify-center shrink-0 transition-all
                {step.status === 'done' ? 'bg-[#22C55E]/15' : ''}
                {step.status === 'active' ? 'bg-[#22C55E]/10 ring-2 ring-[#22C55E]/30 ring-offset-2 ring-offset-[#161B22]' : ''}
                {step.status === 'upcoming' ? 'bg-white/4' : ''}
              ">
                {#if step.status === 'done'}
                  <CheckCircle2 size={17} class="text-[#22C55E]" />
                {:else if step.status === 'active'}
                  <Loader size={16} class="text-[#22C55E] animate-spin" />
                {:else}
                  <PackageCheck size={15} class="text-[#3D444D]" />
                {/if}
              </div>
              {#if i < steps.length - 1}
                <div class="w-px flex-1 my-1.5 min-h-5 {step.status === 'done' ? 'bg-[#22C55E]/30' : step.status === 'active' ? 'bg-linear-to-b from-[#22C55E]/30 to-white/6' : 'bg-white/6'}"></div>
              {/if}
            </div>

            <div class="{i < steps.length - 1 ? 'pb-5' : 'pb-0'} flex-1 min-w-0">
              <div class="flex items-center gap-2 flex-wrap">
                <p class="
                  text-[14px] font-semibold leading-snug
                  {step.status === 'done' ? 'text-[#E6EDF3]' : ''}
                  {step.status === 'active' ? 'text-[#22C55E]' : ''}
                  {step.status === 'upcoming' ? 'text-[#3D444D]' : ''}
                ">{step.label}</p>
                {#if step.badge}
                  <span class="text-[10px] font-bold tracking-wider uppercase text-[#22C55E] bg-[#22C55E]/10 rounded-full px-2 py-0.5 leading-none">
                    {step.badge}
                  </span>
                {/if}

              </div>
              <p class="text-[12px] mt-0.5 {step.status === 'upcoming' ? 'text-[#3D444D]' : 'text-[#7D8590]'}">
                {step.sub}
              </p>
              {#if step.label === 'Delivered' && step.status === 'upcoming'}
                <p class="mt-1 text-[11px] text-[#3D444D]">Recipient will be notified on delivery</p>
              {/if}
            </div>
          </div>
        {/each}
      </div>
    </div>

    <div class="grid grid-cols-2 gap-3">
      <Button.Root
        class="flex items-center justify-center gap-2 border border-white/8 bg-[#161B22] hover:bg-[#1C2128] active:bg-[#222930] text-[#E6EDF3] font-medium text-[13px] h-12 rounded-xl transition-colors cursor-pointer"
      >
        <MessageCircle size={15} class="text-[#7D8590]" />
        Message
      </Button.Root>

      <Button.Root
        class="flex items-center justify-center gap-2 border border-white/8 bg-[#161B22] hover:bg-[#1C2128] active:bg-[#222930] text-[#E6EDF3] font-medium text-[13px] h-12 rounded-xl transition-colors cursor-pointer"
      >
        <Headphones size={15} class="text-[#7D8590]" />
        Support
      </Button.Root>
    </div>

    <Button.Root
      onclick={onBack}
      class="w-full flex items-center justify-center gap-2 border border-white/8 bg-[#161B22] hover:bg-[#1C2128] text-[#7D8590] font-medium text-[14px] h-12 rounded-xl transition-colors cursor-pointer"
    >
      <ArrowUpRight size={16} />
      Back to home
    </Button.Root>

  </div>
</div>
