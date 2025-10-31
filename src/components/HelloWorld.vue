<template>
  <div class="stage" :style="stageStyle" @click="handleClick">
    <!-- 顶部 HUD（可按需删除） -->
    <header class="hud">
      <div class="hud-left">
        <button class="hud-btn">隐藏</button>
        <button class="hud-btn">历史</button>
      </div>
      <div class="hud-right">
        <button class="hud-btn">自动</button>
        <button class="hud-btn">跳过</button>
      </div>
    </header>

    <!-- 底部对话区 -->
    <div class="dialog-wrap">
      <!-- 角色名（置中） -->
      <div class="name-row">
        <span class="name-tag">{{ current.name }}</span>
      </div>

      <!-- 半透明白线 -->
      <div class="divider"></div>

      <!-- 台词（打字机） -->
      <div class="dialog-text">
        <span v-for="(ch, i) in visibleChars" :key="i">{{ ch }}</span>
        <span v-if="isTyping" class="caret">▋</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// 传入的场景数据
export interface Scene {
  name: string;
  text: string;
  bg: string; // 背景图 URL
}

const props = defineProps<{
  scenes: Scene[];
  // 打字机速度（毫秒/字符）
  typeSpeed?: number;
}>();

// 默认打字速度
const speed = computed(() => props.typeSpeed ?? 28);

import { computed, onMounted, onUnmounted, ref, watch } from "vue";

const idx = ref(0); // 当前场景索引
const isTyping = ref(false); // 是否正在打字
const visibleChars = ref<string[]>([]); // 已显示的字符
let timer: number | null = null; // 打字定时器

const current = computed<Scene>(() => {
  return (
    props.scenes?.[idx.value] ?? {
      name: "角色名",
      text: "这里是示例对白内容。",
      bg: ""
    }
  );
});

const stageStyle = computed(() => ({
  backgroundImage: `url('${current.value.bg || ""}')`
}));

function startTyping() {
  stopTyping();
  visibleChars.value = [];
  const text = current.value.text ?? "";
  let i = 0;
  isTyping.value = true;

  const tick = () => {
    // 一次加入 1~2 个字符，中文/英文都顺滑
    const step = 1;
    visibleChars.value.push(...text.slice(i, i + step).split(""));
    i += step;
    if (i < text.length) {
      timer = window.setTimeout(tick, speed.value) as unknown as number;
    } else {
      isTyping.value = false;
      timer = null;
    }
  };
  tick();
}

function stopTyping() {
  if (timer !== null) {
    clearTimeout(timer);
    timer = null;
  }
}

function handleClick() {
  const full = current.value.text ?? "";
  const now = visibleChars.value.join("");
  if (isTyping.value && now.length < full.length) {
    // 补完当前句
    stopTyping();
    visibleChars.value = full.split("");
    isTyping.value = false;
    return;
  }
  // 下一条
  idx.value = (idx.value + 1) % Math.max(props.scenes?.length || 1, 1);
  startTyping();
}

watch(
  () => idx.value,
  () => {
    startTyping();
  }
);

watch(
  () => current.value.text,
  () => {
    startTyping();
  }
);

onMounted(() => {
  startTyping();
});

onUnmounted(() => stopTyping());
</script>

<style scoped>
/* 舞台与背景 */
.stage {
  position: relative;
  width: 100%;
  height: 100vh;
  background: #1b1530 center/cover no-repeat;
  overflow: hidden;
  user-select: none;
  box-sizing: border-box;
}

/* HUD（可按需删改） */
.hud {
  position: absolute;
  top: 14px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 18px;
  color: #e8ecf4;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45);
  pointer-events: none;
}
.hud-left,
.hud-right {
  display: flex;
  gap: 14px;
}
.hud-btn {
  pointer-events: auto;
  background: transparent;
  border: none;
  color: #e8ecf4;
  font-size: 14px;
  opacity: 0.9;
  cursor: pointer;
  padding: 4px 6px;
}
.hud-btn:hover {
  opacity: 1;
}

/* 对话容器 */
.dialog-wrap {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 40px;
  margin: 0 auto;
  width: min(1080px, 92vw);
  padding: 16px 22px 18px;
  background: rgba(25, 20, 45, 0.72);
  border-radius: 14px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(2px);
}

/* 角色名在中间 */
.name-row {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 10px;
}
.name-tag {
  display: inline-block;
  min-width: 120px;
  padding: 6px 18px;
  text-align: center;
  font-weight: 700;
  font-size: 16px;
  color: #5b4700; /* 与黄底对比 */
  background: linear-gradient(90deg, #ffe890, #ffd84d);
  border-radius: 999px;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.35);
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.12);
}

/* 半透明白线 */
.divider {
  height: 1px;
  background: rgba(255, 255, 255, 0.55);
  margin: 6px 0 10px;
}

/* 台词（打字机） */
.dialog-text {
  color: #e8ecf4;
  font-size: 18px;
  line-height: 1.55;
  text-shadow: 0 2px 6px rgba(0, 0, 0, 0.5);
  min-height: 3em; /* 避免跳动 */
  word-wrap: break-word;
}

/* 光标 */
.caret {
  display: inline-block;
  margin-left: 2px;
  animation: blink 1s step-start infinite;
}
@keyframes blink {
  50% {
    opacity: 0;
  }
}

/* 响应式微调 */
@media (max-width: 640px) {
  .dialog-wrap {
    width: 94vw;
    padding: 14px 16px;
  }
  .dialog-text {
    font-size: 16px;
  }
}
</style>
