<script lang="ts">
  import Home from './routes/Home.svelte';
  import SendMoney from './routes/SendMoney.svelte';
  import FeeBreakdown from './routes/FeeBreakdown.svelte';
  import Tracking from './routes/Tracking.svelte';

  type Route = 'home' | 'send' | 'fees' | 'tracking';
  let route = $state<Route>('home');

  type TransferData = { amount: number; sendCurrency: string; receiveCurrency: string; promoApplied: boolean };
  let transfer = $state<TransferData>({ amount: 100, sendCurrency: 'EUR', receiveCurrency: 'USD', promoApplied: false });

  function goToFees(data: TransferData) {
    transfer.amount = data.amount;
    transfer.sendCurrency = data.sendCurrency;
    transfer.receiveCurrency = data.receiveCurrency;
    transfer.promoApplied = data.promoApplied;
    route = 'fees';
  }
</script>

<!-- Full-screen on real mobile, phone mockup on desktop -->
<div class="min-h-dvh flex items-center justify-center md:p-8">

  <!-- Phone shell — only visible on md+ screens -->
  <div class="
    relative w-full
    md:w-97.5 md:h-211
    md:rounded-[52px]
    md:border-[7px] md:border-[#2A2F38]
    md:shadow-[0_0_0_1px_#1a1f26,0_40px_120px_rgba(0,0,0,0.8),inset_0_0_0_1px_rgba(255,255,255,0.06)]
    md:overflow-hidden
    md:bg-[#0D1117]
    flex flex-col
  ">

    <!-- Dynamic island — desktop only -->
    <div class="hidden md:flex justify-center pt-3 pb-0 shrink-0">
      <div class="w-30 h-8.5 bg-black rounded-full flex items-center justify-center gap-2.5">
        <div class="w-2 h-2 rounded-full bg-[#1a1a1a] border border-[#2a2a2a] flex items-center justify-center">
          <div class="w-1 h-1 rounded-full bg-[#111]"></div>
        </div>
        <div class="w-3 h-3 rounded-full bg-[#1a1a1a] border border-[#2a2a2a]"></div>
      </div>
    </div>

    <!-- App content -->
    <div class="flex-1 overflow-y-auto md:overscroll-contain bg-[#0D1117]">
      {#if route === 'home'}
        <Home onSend={() => route = 'send'} />
      {:else if route === 'send'}
        <SendMoney onBack={() => route = 'home'} onContinue={goToFees} />
      {:else if route === 'fees'}
        <FeeBreakdown
          onBack={() => route = 'send'}
          onContinue={() => route = 'tracking'}
          amount={transfer.amount}
          sendCurrency={transfer.sendCurrency}
          receiveCurrency={transfer.receiveCurrency}
          promoApplied={transfer.promoApplied}
        />
      {:else if route === 'tracking'}
        <Tracking onBack={() => route = 'home'} />
      {/if}
    </div>

    <!-- Home indicator — desktop only -->
    <div class="hidden md:flex justify-center py-2 shrink-0 bg-[#0D1117]">
      <div class="w-33.5 h-1.25 bg-white/20 rounded-full"></div>
    </div>

  </div>
</div>
