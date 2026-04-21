<script lang="ts">
  import { TrendingUp } from 'lucide-svelte';
</script>

<section class="px-5 mb-6">
  <div class="rounded-2xl bg-[#161B22] border border-white/6 px-5 pt-5 pb-6">
    <p class="text-[11px] font-semibold tracking-widest uppercase text-[#7D8590] mb-4">
      Total Balance
    </p>

    <div class="flex items-baseline gap-1 mb-3">
      <span class="text-[22px] font-medium text-[#7D8590] leading-none">€</span>
      <span class="text-[48px] font-bold tracking-[-0.03em] text-[#E6EDF3] leading-none tabular-nums">
        4,562
      </span>
      <span class="text-[22px] font-medium text-[#7D8590] leading-none">.50</span>
    </div>

    <div class="flex items-center gap-2">
      <div class="flex items-center gap-1 bg-[#22C55E]/10 rounded-full px-2 py-1">
        <TrendingUp size={11} class="text-[#22C55E]" />
        <span class="text-[11px] font-semibold text-[#22C55E]">+2.4%</span>
      </div>
      <span class="text-[12px] text-[#7D8590]">this month · +€108.90</span>
    </div>
  </div>
</section>
