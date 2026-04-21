<script lang="ts">
  import { Button } from 'bits-ui';
  import { Send, Plus, ArrowLeftRight } from 'lucide-svelte';

  type Props = { onSend?: () => void };
  let { onSend }: Props = $props();
</script>

<section class="px-5 mb-7">
  <Button.Root
    onclick={onSend}
    class="w-full flex items-center justify-center gap-2.5 bg-[#22C55E] hover:bg-[#16A34A] active:bg-[#15803D] text-[#0B0F0C] font-semibold text-[15px] h-14 rounded-2xl transition-colors duration-150 cursor-pointer"
  >
    <Send size={18} />
    Send Money
  </Button.Root>

  <div class="grid grid-cols-2 gap-3 mt-3">
    <Button.Root
      class="flex items-center justify-center gap-2 border border-white/8 bg-[#161B22] hover:bg-[#1C2128] active:bg-[#222930] text-[#E6EDF3] font-medium text-[14px] h-13 rounded-xl transition-colors duration-150 cursor-pointer"
    >
      <Plus size={17} class="text-[#7D8590]" />
      Add Money
    </Button.Root>

    <Button.Root
      class="flex items-center justify-center gap-2 border border-white/8 bg-[#161B22] hover:bg-[#1C2128] active:bg-[#222930] text-[#E6EDF3] font-medium text-[14px] h-13 rounded-xl transition-colors duration-150 cursor-pointer"
    >
      <ArrowLeftRight size={17} class="text-[#7D8590]" />
      Exchange
    </Button.Root>
  </div>
</section>
