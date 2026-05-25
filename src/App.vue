<script setup>
import { computed, nextTick, reactive, ref } from 'vue';
import html2canvas from 'html2canvas';
import jsPDF from 'jspdf';
import {
  FileDown,
  FileUp,
  ImageDown,
  Plus,
  RotateCcw,
  Save,
  Trash2,
  XCircle,
} from 'lucide-vue-next';

/**
 * @typedef {Object} Part
 * @property {string} id
 * @property {string} category
 * @property {string} name
 * @property {string} spec
 * @property {number} qty
 * @property {number} price
 */

/** @type {import('vue').Ref<HTMLElement | null>} */
const quoteRef = ref(null);
/** @type {import('vue').Ref<HTMLInputElement | null>} */
const fileInput = ref(null);
/** @type {import('vue').Ref<boolean>} */
const exporting = ref(false);

const categories = [
  'CPU',
  '主板',
  '显卡',
  '内存',
  '固态硬盘',
  '机械硬盘',
  '电源',
  '机箱',
  '散热器',
  '风扇',
  '显示器',
  '键鼠',
  '系统/软件',
  '装机服务',
  '其他',
];

const requiredPresets = [
  { category: 'CPU', name: 'CPU 处理器', spec: '', qty: 1, price: 0 },
  { category: '主板', name: '主板', spec: '', qty: 1, price: 0 },
  { category: '显卡', name: '显卡', spec: '核显方案可删除或填“CPU 核显”', qty: 1, price: 0 },
  { category: '内存', name: '内存', spec: '', qty: 1, price: 0 },
  { category: '固态硬盘', name: '固态硬盘', spec: '', qty: 1, price: 0 },
  { category: '电源', name: '电源', spec: '', qty: 1, price: 0 },
  { category: '机箱', name: '机箱', spec: '', qty: 1, price: 0 },
  { category: '散热器', name: 'CPU 散热器', spec: '盒装自带散热可填“原装散热”', qty: 1, price: 0 },
];

const optionalPresets = [
  { category: '机械硬盘', name: '机械硬盘', spec: '', qty: 1, price: 0 },
  { category: '风扇', name: '机箱风扇', spec: '', qty: 1, price: 0 },
  { category: '显示器', name: '显示器', spec: '', qty: 1, price: 0 },
  { category: '键鼠', name: '键盘鼠标', spec: '', qty: 1, price: 0 },
  { category: '系统/软件', name: '系统安装', spec: '', qty: 1, price: 0 },
  { category: '装机服务', name: '装机/理线/测试', spec: '', qty: 1, price: 0 },
];

const today = new Date().toISOString().slice(0, 10);

const state = reactive({
  meta: createEmptyMeta(),
  settings: {
    serviceFee: 0,
    currency: '¥',
  },
});

/** @type {import('vue').Ref<Part[]>} */
const parts = ref(createPresetParts());

const subtotal = computed(() => {
  let sum = 0;
  for (const part of parts.value) {
    sum += normalizedNumber(part.qty) * normalizedNumber(part.price);
  }
  return sum;
});
const total = computed(() => subtotal.value + normalizedNumber(state.settings.serviceFee));

function createEmptyMeta() {
  return {
    quoteNo: `PC-${new Date().toISOString().slice(0, 10).replaceAll('-', '')}`,
    date: today,
    customer: '',
    contact: '',
    usage: '',
    notes: '价格按当前查询记录填写，仅供装机沟通和确认配置使用。',
  };
}

function createPart(part) {
  return {
    id: createId(),
    category: part.category || '其他',
    name: part.name || '',
    spec: part.spec || '',
    qty: normalizedNumber(part.qty) || 1,
    price: normalizedNumber(part.price),
  };
}

function createId() {
  if (globalThis.crypto?.randomUUID) {
    return globalThis.crypto.randomUUID();
  }

  const randomPart = Math.random().toString(36).slice(2, 10);
  return `part-${Date.now().toString(36)}-${randomPart}`;
}

function createPresetParts() {
  return requiredPresets.map(createPart);
}

function normalizedNumber(value) {
  const number = Number(value);
  return Number.isFinite(number) ? number : 0;
}

function money(value) {
  return `${state.settings.currency}${normalizedNumber(value).toLocaleString('zh-CN', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  })}`;
}

function addPart(part = {}) {
  parts.value = parts.value.concat(createPart({
    category: '其他',
    name: '',
    spec: '',
    qty: 1,
    price: 0,
    ...part,
  }));
}

function addAllRequiredParts() {
  parts.value = parts.value.concat(requiredPresets.map(createPart));
}

function removePart(id) {
  parts.value = parts.value.filter((part) => part.id !== id);
}

function resetToRequiredParts() {
  parts.value = createPresetParts();
  state.settings.serviceFee = 0;
}

function clearAll() {
  Object.assign(state.meta, createEmptyMeta(), {
    quoteNo: '',
    date: '',
    notes: '',
  });
  state.settings.serviceFee = 0;
  parts.value = [];
}

async function captureQuote() {
  await nextTick();
  const quoteElement = quoteRef.value;
  if (!quoteElement) {
    return null;
  }

  return html2canvas(quoteElement, {
    backgroundColor: '#ffffff',
    scale: 2,
    useCORS: true,
  });
}

async function exportPng() {
  exporting.value = true;
  try {
    const canvas = await captureQuote();
    if (!canvas) return;
    const link = document.createElement('a');
    link.download = `${state.meta.quoteNo || '电脑报价单'}.png`;
    link.href = canvas.toDataURL('image/png');
    link.click();
  } finally {
    exporting.value = false;
  }
}

async function exportPdf() {
  exporting.value = true;
  try {
    const canvas = await captureQuote();
    if (!canvas) return;
    const image = canvas.toDataURL('image/png');
    const pdf = new jsPDF('p', 'mm', 'a4');
    const pageWidth = pdf.internal.pageSize.getWidth();
    const pageHeight = pdf.internal.pageSize.getHeight();
    const imageWidth = pageWidth;
    const imageHeight = (canvas.height * imageWidth) / canvas.width;
    let heightLeft = imageHeight;
    let position = 0;

    pdf.addImage(image, 'PNG', 0, position, imageWidth, imageHeight);
    heightLeft -= pageHeight;

    while (heightLeft > 0) {
      position = heightLeft - imageHeight;
      pdf.addPage();
      pdf.addImage(image, 'PNG', 0, position, imageWidth, imageHeight);
      heightLeft -= pageHeight;
    }

    pdf.save(`${state.meta.quoteNo || '电脑报价单'}.pdf`);
  } finally {
    exporting.value = false;
  }
}

function exportConfig() {
  const payload = JSON.stringify({
    version: 2,
    exportedAt: new Date().toISOString(),
    meta: state.meta,
    settings: state.settings,
    parts: parts.value,
  }, null, 2);
  const blob = new Blob([payload], { type: 'application/json;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = `${state.meta.quoteNo || '电脑报价单'}-配置.json`;
  link.click();
  URL.revokeObjectURL(link.href);
}

function importConfig(event) {
  const file = event.target.files?.[0];
  if (!file) return;

  const reader = new FileReader();
  reader.onload = () => {
    try {
      const data = JSON.parse(reader.result);
      if (!Array.isArray(data.parts)) {
        alert('导入失败：配置文件缺少配件列表');
        return;
      }
      Object.assign(state.meta, createEmptyMeta(), data.meta || {});
      Object.assign(state.settings, { serviceFee: 0, currency: '¥' }, data.settings || {});
      parts.value = data.parts.map((part) => ({
        ...createPart(part),
        id: part.id || createId(),
      }));
    } catch (error) {
      alert(`导入失败：${error.message}`);
    } finally {
      event.target.value = '';
    }
  };
  reader.readAsText(file, 'utf-8');
}
</script>

<template>
  <main class="app-shell">
    <section class="workspace">
      <aside class="editor-panel" aria-label="报价单编辑区">
        <div class="panel-header">
          <div>
            <p class="eyebrow">Personal PC Quote</p>
            <h1>电脑装机报价单</h1>
          </div>
          <button class="icon-button" title="清空所有内容" @click="clearAll">
            <XCircle :size="18" />
          </button>
        </div>

        <div class="section-block">
          <h2>基础信息</h2>
          <div class="form-grid two">
            <label>
              报价编号
              <input v-model="state.meta.quoteNo" placeholder="例如 PC-20260525" />
            </label>
            <label>
              日期
              <input v-model="state.meta.date" type="date" />
            </label>
            <label>
              客户称呼
              <input v-model="state.meta.customer" placeholder="例如 小王 / 张先生" />
            </label>
            <label>
              联系方式
              <input v-model="state.meta.contact" placeholder="可不填" />
            </label>
          </div>
          <label class="textarea-label">
            主要用途
            <textarea v-model="state.meta.usage" rows="2" placeholder="例如 游戏、剪辑、办公、直播、AI、本地建模等" />
          </label>
        </div>

        <div class="section-block">
          <div class="section-title-row">
            <h2>快速添加</h2>
            <button class="secondary-button" @click="resetToRequiredParts">
              <RotateCcw :size="17" />
              重置必备项
            </button>
          </div>
          <div class="preset-list">
            <button v-for="preset in requiredPresets" :key="`required-${preset.category}`" class="preset-button" @click="addPart(preset)">
              <Plus :size="15" />
              {{ preset.name }}
            </button>
            <button v-for="preset in optionalPresets" :key="`optional-${preset.category}`" class="preset-button soft" @click="addPart(preset)">
              <Plus :size="15" />
              {{ preset.name }}
            </button>
            <button class="preset-button wide" @click="addAllRequiredParts">
              <Plus :size="15" />
              一键添加整套必备项
            </button>
          </div>
        </div>

        <div class="section-block">
          <div class="section-title-row">
            <h2>配件明细</h2>
            <button class="secondary-button" @click="addPart()">
              <Plus :size="17" />
              自定义配件
            </button>
          </div>

          <div v-if="parts.length" class="part-editor-list">
            <article v-for="part in parts" :key="part.id" class="part-editor">
              <select v-model="part.category" class="part-category" aria-label="配件类型">
                <option v-for="category in categories" :key="category" :value="category">{{ category }}</option>
              </select>
              <input v-model="part.name" class="part-name" placeholder="型号名称" />
              <input v-model="part.spec" class="part-spec" placeholder="规格/备注" />
              <input v-model.number="part.qty" class="part-qty" type="number" min="0" step="1" aria-label="数量" />
              <input v-model.number="part.price" class="part-price" type="number" min="0" step="1" aria-label="单价" />
              <button class="icon-button danger part-remove" title="删除配件" @click="removePart(part.id)">
                <Trash2 :size="17" />
              </button>
            </article>
          </div>
          <div v-else class="empty-state">当前没有配件，使用上面的快速添加或自定义添加即可。</div>
        </div>

        <div class="section-block">
          <h2>其他费用与备注</h2>
          <div class="form-grid one">
            <label>
              装机/跑分/送货等服务费
              <input v-model.number="state.settings.serviceFee" type="number" min="0" step="1" />
            </label>
          </div>
          <label class="textarea-label">
            备注
            <textarea v-model="state.meta.notes" rows="3" />
          </label>
        </div>

        <div class="toolbar">
          <button class="primary-button" :disabled="exporting" @click="exportPng">
            <ImageDown :size="18" />
            导出 PNG
          </button>
          <button class="primary-button" :disabled="exporting" @click="exportPdf">
            <FileDown :size="18" />
            导出 PDF
          </button>
          <button class="secondary-button" @click="exportConfig">
            <Save :size="18" />
            导出配置
          </button>
          <button class="secondary-button" @click="fileInput?.click()">
            <FileUp :size="18" />
            导入配置
          </button>
          <button class="secondary-button danger-text" @click="clearAll">
            <XCircle :size="18" />
            清空全部
          </button>
          <input ref="fileInput" class="hidden-input" type="file" accept="application/json,.json" @change="importConfig" />
        </div>
      </aside>

      <section class="preview-panel" aria-label="报价单预览">
        <div class="preview-bar">
          <div>
            <p class="eyebrow">Live Preview</p>
            <h2>报价单预览</h2>
          </div>
          <div class="total-chip">
            <span>合计</span>
            <strong>{{ money(total) }}</strong>
          </div>
        </div>

        <article ref="quoteRef" class="quote-sheet">
          <header class="quote-header">
            <div>
              <p class="quote-brand">PC 装机报价</p>
              <h2>台式机配置报价单</h2>
              <p>{{ state.meta.customer ? `给 ${state.meta.customer} 的配置参考` : '个人装机配置参考' }}</p>
            </div>
            <div class="quote-meta">
              <span>编号：{{ state.meta.quoteNo || '-' }}</span>
              <span>日期：{{ state.meta.date || '-' }}</span>
              <span>联系方式：{{ state.meta.contact || '-' }}</span>
            </div>
          </header>

          <div class="info-strip compact">
            <div>
              <span>客户</span>
              <strong>{{ state.meta.customer || '-' }}</strong>
            </div>
            <div>
              <span>主要用途</span>
              <strong>{{ state.meta.usage || '-' }}</strong>
            </div>
          </div>

          <table class="quote-table">
            <thead>
              <tr>
                <th>配件</th>
                <th>型号</th>
                <th>规格/备注</th>
                <th>数量</th>
                <th>单价</th>
                <th>小计</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="!parts.length">
                <td colspan="6" class="table-empty">暂无配件</td>
              </tr>
              <tr v-for="part in parts" :key="part.id">
                <td><span class="type-pill">{{ part.category }}</span></td>
                <td class="model-cell">{{ part.name || '-' }}</td>
                <td>{{ part.spec || '-' }}</td>
                <td>{{ normalizedNumber(part.qty) }}</td>
                <td>{{ money(part.price) }}</td>
                <td>{{ money(normalizedNumber(part.qty) * normalizedNumber(part.price)) }}</td>
              </tr>
            </tbody>
          </table>

          <div class="quote-bottom">
            <div class="terms-box">
              <h3>备注</h3>
              <p>{{ state.meta.notes || '无' }}</p>
            </div>
            <div class="summary-box">
              <div>
                <span>配件小计</span>
                <strong>{{ money(subtotal) }}</strong>
              </div>
              <div>
                <span>服务费</span>
                <strong>{{ money(state.settings.serviceFee) }}</strong>
              </div>
              <div class="grand-total">
                <span>合计</span>
                <strong>{{ money(total) }}</strong>
              </div>
            </div>
          </div>
        </article>
      </section>
    </section>
  </main>
</template>
