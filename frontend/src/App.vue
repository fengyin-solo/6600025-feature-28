<script setup lang="ts">
import { ref, computed } from 'vue';
import { useCanBusStore } from './store/canbus';
import FrameTable from './components/FrameTable.vue';
import SignalChart from './components/SignalChart.vue';

const store = useCanBusStore();
const showClearDialog = ref(false);

function handleLoadDbc() {
  store.loadMockDbc();
  alert(`已加载 DBC 定义: ${store.dbcMessages.size} 条消息`);
}

function handleExport() {
  const csv = store.exportFrames();
  const blob = new Blob([csv], { type: 'text/csv' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `can_frames_${Date.now()}.csv`;
  a.click();
  URL.revokeObjectURL(url);
}

function requestClear() {
  if (store.sessionSummary.frameCount === 0) {
    return;
  }
  showClearDialog.value = true;
}

function confirmClear() {
  store.clearFrames();
  showClearDialog.value = false;
}

function cancelClear() {
  showClearDialog.value = false;
}

function formatDuration(sec: number): string {
  if (sec < 60) return `${sec}秒`;
  const m = Math.floor(sec / 60);
  const s = sec % 60;
  return `${m}分${s}秒`;
}

function formatTime(ts: number | null): string {
  if (!ts) return '-';
  const d = new Date(ts);
  return d.toLocaleTimeString('zh-CN', { hour12: false });
}

function formatHexId(id: number): string {
  return '0x' + id.toString(16).toUpperCase().padStart(3, '0');
}

const summary = computed(() => store.sessionSummary);
</script>

<template>
  <div class="h-screen flex flex-col bg-gray-900 text-gray-100 overflow-hidden">
    <!-- Header -->
    <header class="flex items-center justify-between px-6 py-3 bg-gray-800 border-b border-gray-700 shrink-0">
      <div class="flex items-center gap-3">
        <div class="w-8 h-8 bg-cyan-600 rounded-lg flex items-center justify-center">
          <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z" />
          </svg>
        </div>
        <h1 class="text-lg font-bold text-gray-100">CAN 总线数据帧解析与诊断仪</h1>
      </div>

      <div class="flex items-center gap-2">
        <button
          @click="handleLoadDbc"
          class="px-3 py-1.5 bg-gray-700 hover:bg-gray-600 text-gray-200 text-sm rounded transition-colors border border-gray-600"
        >
          加载DBC
        </button>
        <button
          @click="store.isCapturing ? store.stopCapture() : store.startCapture()"
          class="px-3 py-1.5 text-sm rounded transition-colors font-medium"
          :class="store.isCapturing
            ? 'bg-red-600 hover:bg-red-700 text-white'
            : 'bg-green-600 hover:bg-green-700 text-white'"
        >
          {{ store.isCapturing ? '停止捕获' : '开始捕获' }}
        </button>
        <button
          @click="requestClear()"
          :disabled="summary.frameCount === 0"
          class="px-3 py-1.5 text-sm rounded transition-colors border"
          :class="summary.frameCount === 0
            ? 'bg-gray-800 text-gray-600 border-gray-700 cursor-not-allowed'
            : 'bg-gray-700 hover:bg-gray-600 text-gray-200 border-gray-600'"
        >
          清除
        </button>
        <button
          @click="handleExport"
          class="px-3 py-1.5 bg-gray-700 hover:bg-gray-600 text-gray-200 text-sm rounded transition-colors border border-gray-600"
        >
          导出CSV
        </button>
      </div>
    </header>

    <!-- Main Area -->
    <main class="flex-1 flex overflow-hidden">
      <!-- Left Panel: Frame Table (60%) -->
      <div class="w-3/5 border-r border-gray-700 flex flex-col overflow-hidden">
        <FrameTable />
      </div>

      <!-- Right Panel: Signal Chart (40%) -->
      <div class="w-2/5 flex flex-col overflow-hidden">
        <SignalChart />
      </div>
    </main>

    <!-- Status Bar -->
    <footer class="flex items-center justify-between px-6 py-1.5 bg-gray-800 border-t border-gray-700 text-xs shrink-0">
      <div class="flex items-center gap-4 text-gray-500">
        <span>
          <span :class="store.isCapturing ? 'text-green-400' : 'text-gray-500'">
            ● {{ store.isCapturing ? '捕获中' : '已停止' }}
          </span>
        </span>
        <span>DBC消息: {{ store.dbcMessages.size }}</span>
      </div>
      <div class="flex items-center gap-4 text-gray-500">
        <span>帧数: {{ store.busStats.totalFrames }}</span>
        <span>RX: {{ store.busStats.rxCount }}</span>
        <span>TX: {{ store.busStats.txCount }}</span>
        <span>负载: {{ store.busLoadPercent }}%</span>
      </div>
    </footer>

    <!-- Clear Confirmation Dialog -->
    <Teleport to="body">
      <div
        v-if="showClearDialog"
        class="fixed inset-0 z-50 flex items-center justify-center bg-black/70"
        @click.self="cancelClear"
      >
        <div class="w-full max-w-lg mx-4 bg-gray-800 border border-gray-700 rounded-lg shadow-2xl overflow-hidden">
          <!-- Dialog Header -->
          <div class="flex items-center gap-3 px-5 py-4 bg-gray-850 border-b border-gray-700" style="background-color: #1a2234;">
            <div class="w-10 h-10 rounded-full bg-red-900/40 flex items-center justify-center shrink-0">
              <svg class="w-5 h-5 text-red-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
              </svg>
            </div>
            <div>
              <h2 class="text-lg font-bold text-gray-100">确认清除采集数据</h2>
              <p class="text-sm text-red-400">此操作不可撤销，请仔细核对以下会话信息</p>
            </div>
          </div>

          <!-- Dialog Body: Session Summary -->
          <div class="px-5 py-4 space-y-4 max-h-[60vh] overflow-y-auto">
            <!-- Basic Stats -->
            <div class="grid grid-cols-2 gap-3">
              <div class="bg-gray-900 rounded-lg p-3 border border-gray-700">
                <div class="text-xs text-gray-500 mb-1">总帧数</div>
                <div class="text-xl font-bold text-cyan-400 font-mono">{{ summary.frameCount }}</div>
              </div>
              <div class="bg-gray-900 rounded-lg p-3 border border-gray-700">
                <div class="text-xs text-gray-500 mb-1">采集时长</div>
                <div class="text-xl font-bold text-gray-200 font-mono">{{ formatDuration(summary.durationSec) }}</div>
              </div>
              <div class="bg-gray-900 rounded-lg p-3 border border-gray-700">
                <div class="text-xs text-gray-500 mb-1">RX / TX</div>
                <div class="text-xl font-bold font-mono">
                  <span class="text-green-400">{{ summary.rxCount }}</span>
                  <span class="text-gray-500 mx-1">/</span>
                  <span class="text-blue-400">{{ summary.txCount }}</span>
                </div>
              </div>
              <div class="bg-gray-900 rounded-lg p-3 border border-gray-700">
                <div class="text-xs text-gray-500 mb-1">唯一CAN ID</div>
                <div class="text-xl font-bold text-yellow-400 font-mono">{{ summary.uniqueIdCount }}</div>
              </div>
            </div>

            <!-- Time Range -->
            <div class="bg-gray-900 rounded-lg p-3 border border-gray-700">
              <div class="text-xs text-gray-500 mb-2">时间范围</div>
              <div class="flex items-center gap-2 text-sm font-mono">
                <span class="text-gray-300">{{ formatTime(summary.startTime) }}</span>
                <span class="text-gray-600">→</span>
                <span class="text-gray-300">{{ formatTime(summary.endTime) }}</span>
              </div>
            </div>

            <!-- Top CAN IDs -->
            <div v-if="summary.topIds.length > 0" class="bg-gray-900 rounded-lg p-3 border border-gray-700">
              <div class="text-xs text-gray-500 mb-2">高频 CAN ID (Top {{ summary.topIds.length }})</div>
              <div class="space-y-1.5">
                <div
                  v-for="item in summary.topIds"
                  :key="item.id"
                  class="flex items-center gap-2"
                >
                  <span class="text-cyan-400 font-mono font-bold w-16">{{ formatHexId(item.id) }}</span>
                  <div class="flex-1 h-2 bg-gray-700 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-cyan-600 rounded-full"
                      :style="{ width: (item.count / summary.frameCount * 100) + '%' }"
                    ></div>
                  </div>
                  <span class="text-gray-400 text-xs font-mono w-12 text-right">{{ item.count }} 帧</span>
                </div>
              </div>
            </div>

            <!-- Signal Stats -->
            <div v-if="summary.signalStats.length > 0" class="bg-gray-900 rounded-lg p-3 border border-gray-700">
              <div class="text-xs text-gray-500 mb-2">信号统计 ({{ summary.signalStats.length }} 个信号)</div>
              <div class="space-y-2">
                <div
                  v-for="sig in summary.signalStats"
                  :key="sig.name"
                  class="grid grid-cols-4 gap-2 text-xs"
                >
                  <span class="text-gray-300 font-medium truncate">{{ sig.name }}</span>
                  <span class="text-gray-500 font-mono">min: <span class="text-blue-400">{{ sig.min.toFixed(1) }}</span></span>
                  <span class="text-gray-500 font-mono">avg: <span class="text-yellow-400">{{ sig.avg.toFixed(1) }}</span></span>
                  <span class="text-gray-500 font-mono">max: <span class="text-red-400">{{ sig.max.toFixed(1) }}</span></span>
                </div>
              </div>
            </div>

            <!-- Warning -->
            <div class="bg-red-900/20 border border-red-900/50 rounded-lg p-3">
              <div class="flex items-start gap-2">
                <svg class="w-4 h-4 text-red-400 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                </svg>
                <p class="text-sm text-red-300">
                  清除后将丢失所有帧数据、信号历史及统计信息，无法恢复。如需保留，请先点击"导出CSV"。
                </p>
              </div>
            </div>
          </div>

          <!-- Dialog Footer -->
          <div class="flex items-center justify-end gap-3 px-5 py-4 bg-gray-850 border-t border-gray-700" style="background-color: #1a2234;">
            <button
              @click="cancelClear"
              class="px-4 py-2 bg-gray-700 hover:bg-gray-600 text-gray-200 text-sm rounded transition-colors border border-gray-600"
            >
              取消
            </button>
            <button
              @click="confirmClear"
              class="px-4 py-2 bg-red-600 hover:bg-red-700 text-white text-sm rounded transition-colors font-medium border border-red-500"
            >
              确认清除
            </button>
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>
