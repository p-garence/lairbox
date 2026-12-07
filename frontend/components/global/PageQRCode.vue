<script setup lang="ts">
  import { DialogID } from "@/components/ui/dialog-provider/utils";
  import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";
  import { route } from "~/lib/api/base";
  import MdiQrcode from "~icons/mdi/qrcode";
  import { Button } from "@/components/ui/button";
  import { Tooltip, TooltipContent, TooltipTrigger } from "@/components/ui/tooltip";
  import { useDialog } from "@/components/ui/dialog-provider";

  const props = defineProps<{
    data?: string;
  }>();

  const { openDialog } = useDialog();

  function getQRCodeUrl(): string {
    const value = props.data || window.location.href;
    // Adjust route import as needed
    return route(`/qrcode`, { data: encodeURIComponent(value) });
  }
</script>

<template>
  <Dialog :dialog-id="DialogID.PageQRCode">
    <DialogContent>
      <DialogHeader>
        <DialogTitle>
          {{ props.data ? $t("items.external_id") : $t("components.global.page_qr_code.page_url") }}
        </DialogTitle>
      </DialogHeader>
      <img :src="getQRCodeUrl()" class="mx-auto" />
      <p v-if="props.data" class="text-center font-mono text-sm text-muted-foreground">
        {{ props.data }}
      </p>
    </DialogContent>
  </Dialog>

  <Tooltip>
    <TooltipTrigger as-child>
      <Button size="icon" @click="openDialog(DialogID.PageQRCode)">
        <MdiQrcode name="mdi-qrcode" />
      </Button>
    </TooltipTrigger>
    <TooltipContent>
      {{ $t("components.global.page_qr_code.qr_tooltip") }}
    </TooltipContent>
  </Tooltip>
</template>
