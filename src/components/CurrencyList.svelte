<script lang="ts">
  import { ChevronRight } from 'lucide-svelte';

  const accounts = [
    {
      flag: '🇪🇺',
      code: 'EUR',
      name: 'Euro',
      balance: '3,200.00',
      symbol: '€',
      subtitle: 'Base account',
    },
    {
      flag: '🇺🇸',
      code: 'USD',
      name: 'US Dollar',
      balance: '980.50',
      symbol: '$',
      subtitle: '1 EUR = 1.085 USD',
    },
    {
      flag: '🇬🇧',
      code: 'GBP',
      name: 'British Pound',
      balance: '382.00',
      symbol: '£',
      subtitle: '1 EUR = 0.858 GBP',
    },
  ];
</script>

<section class="px-5 mb-7">
  <h2 class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-3">
    My Accounts
  </h2>

  <div class="rounded-2xl bg-[#161B22] border border-white/6 overflow-hidden">
    {#each accounts as account, i}
      <button
        class="w-full flex items-center px-4 py-3.5 gap-3.5 text-left hover:bg-white/2 active:bg-white/4 transition-colors cursor-pointer {i < accounts.length - 1 ? 'border-b border-white/4' : ''}"
      >
        <div class="w-10 h-10 rounded-full bg-[#1C2128] flex items-center justify-center text-xl shrink-0 select-none">
          {account.flag}
        </div>
        <div class="flex-1 min-w-0">
          <p class="text-[14px] font-medium text-[#E6EDF3] leading-snug">{account.name}</p>
          <p class="text-[12px] text-[#7D8590] mt-0.5 leading-none">{account.subtitle}</p>
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <div class="text-right">
            <p class="text-[14px] font-semibold text-[#E6EDF3] tabular-nums">
              {account.symbol}{account.balance}
            </p>
            <p class="text-[11px] text-[#7D8590] mt-0.5 text-right">{account.code}</p>
          </div>
          <ChevronRight size={15} class="text-[#7D8590]/50" />
        </div>
      </button>
    {/each}
  </div>
</section>
