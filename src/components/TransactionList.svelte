<script lang="ts">
  import { ArrowDownLeft, ArrowUpRight } from 'lucide-svelte';

  const transactions = [
    {
      id: 1,
      name: 'John Smith',
      type: 'Transfer received',
      amount: '+€250.00',
      positive: true,
      time: '2h ago',
      initials: 'JS',
      color: '#3B82F6',
    },
    {
      id: 2,
      name: 'Starbucks',
      type: 'Coffee & Drinks',
      amount: '-€5.40',
      positive: false,
      time: 'Today, 08:22',
      initials: 'SB',
      color: '#92400E',
    },
    {
      id: 3,
      name: 'Netflix',
      type: 'Subscription',
      amount: '-€15.99',
      positive: false,
      time: 'Yesterday',
      initials: 'NF',
      color: '#DC2626',
    },
    {
      id: 4,
      name: 'Maria García',
      type: 'Transfer received',
      amount: '+€120.00',
      positive: true,
      time: '3 days ago',
      initials: 'MG',
      color: '#7C3AED',
    },
    {
      id: 5,
      name: 'Amazon',
      type: 'Online Shopping',
      amount: '-€47.30',
      positive: false,
      time: '4 days ago',
      initials: 'AM',
      color: '#D97706',
    },
  ];
</script>

<section class="px-5">
  <div class="flex items-center justify-between mb-3">
    <h2 class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590]">
      Recent Activity
    </h2>
    <button class="text-[12px] font-medium text-[#22C55E] hover:text-[#16A34A] transition-colors cursor-pointer">
      See all
    </button>
  </div>

  <div class="rounded-2xl bg-[#161B22] border border-white/6 overflow-hidden">
    {#each transactions as tx, i}
      <button
        class="w-full flex items-center px-4 py-3.5 gap-3.5 text-left hover:bg-white/2 active:bg-white/4 transition-colors cursor-pointer {i < transactions.length - 1 ? 'border-b border-white/4' : ''}"
      >
        <div
          class="w-10 h-10 rounded-full flex items-center justify-center text-[12px] font-semibold shrink-0 relative"
          style="background-color: {tx.color}1a;"
        >
          <span style="color: {tx.color};">{tx.initials}</span>
          <div
            class="absolute -bottom-0.5 -right-0.5 w-4 h-4 rounded-full border-[1.5px] border-[#161B22] flex items-center justify-center {tx.positive ? 'bg-[#22C55E]/15' : 'bg-[#E5534B]/15'}"
          >
            {#if tx.positive}
              <ArrowDownLeft size={9} class="text-[#22C55E]" />
            {:else}
              <ArrowUpRight size={9} class="text-[#E5534B]" />
            {/if}
          </div>
        </div>

        <div class="flex-1 min-w-0">
          <p class="text-[14px] font-medium text-[#E6EDF3] leading-snug truncate">{tx.name}</p>
          <p class="text-[12px] text-[#7D8590] mt-0.5 leading-none">{tx.type} · {tx.time}</p>
        </div>

        <p class="text-[14px] font-semibold tabular-nums shrink-0 {tx.positive ? 'text-[#22C55E]' : 'text-[#E5534B]'}">
          {tx.amount}
        </p>
      </button>
    {/each}
  </div>
</section>
