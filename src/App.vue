<script setup>
import HelloWorld from "./components/HelloWorld.vue";
const scenes = [
  {
    name: "大月下",
    text: "Trick or cheat，不给糖，就捣蛋～",
    bg: "https://picsum.photos/seed/bg1/1920/1080"
  },
  {
    name: "布洛妮娅",
    text: "已锁定目标。请保持队形与安静。",
    bg: "https://picsum.photos/seed/bg2/1920/1080"
  },
  {
    name: "琪亚娜",
    text: "嘿嘿！走啦走啦！新任务等着我们！",
    bg: "https://picsum.photos/seed/bg3/1920/1080"
  }
];
</script>

<template>
  <HelloWorld :scenes="scenes" :typeSpeed="26" />
</template>

<style scoped></style>
