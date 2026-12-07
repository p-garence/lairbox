<script setup lang="ts">
  import PageQRCode from "./PageQRCode.vue";
  import { TooltipProvider } from "@/components/ui/tooltip";

  const props = defineProps<{
    type: string;
    id: string;
    qrData?: string;
  }>();
</script>

<template>
  <div>
    <TooltipProvider :delay-duration="0">
      <PageQRCode :data="props.qrData" />
    </TooltipProvider>
  </div>
</template>
