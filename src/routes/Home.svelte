<script lang="ts">
  import { Bell } from 'lucide-svelte';
  import BalanceCard from '../components/BalanceCard.svelte';
  import QuickActions from '../components/QuickActions.svelte';
  import CurrencyList from '../components/CurrencyList.svelte';
  import TransactionList from '../components/TransactionList.svelte';

  type Props = { onSend?: () => void };
  let { onSend }: Props = $props();
</script>

<main class="flex flex-col min-h-dvh pb-10 overflow-y-auto">
  <header class="flex items-center justify-between px-5 pt-14 pb-5">
    <div class="flex items-center gap-3">
      <div class="w-9 h-9 rounded-full bg-[#22C55E]/10 border border-[#22C55E]/20 flex items-center justify-center">
        <span class="text-[13px] font-semibold text-[#22C55E]">S</span>
      </div>
      <div>
        <p class="text-[11px] text-[#7D8590] font-medium leading-none mb-1">Good morning</p>
        <p class="text-[14px] font-semibold text-[#E6EDF3] leading-none">Stefan</p>
      </div>
    </div>
    <button
      class="w-9 h-9 rounded-full bg-[#161B22] border border-white/6 flex items-center justify-center relative cursor-pointer"
      aria-label="Notifications"
    >
      <Bell size={17} class="text-[#7D8590]" />
      <span class="absolute top-2 right-2 w-1.5 h-1.5 rounded-full bg-[#22C55E]"></span>
    </button>
  </header>

  <BalanceCard />
  <QuickActions onSend={onSend} />
  <CurrencyList />
  <TransactionList />
</main>
