<template>
  <aside class="sidebar">
    <div class="sidebar-brand">
      <div class="sidebar-brand-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" width="22" height="22">
          <rect x="3" y="5" width="18" height="14" rx="2.5"></rect>
          <circle cx="9" cy="10.8" r="2.2"></circle>
          <path d="M5.8 16.2c.5-1.9 1.8-2.8 3.2-2.8s2.7.9 3.2 2.8"></path>
          <line x1="15" y1="10" x2="19" y2="10"></line>
          <line x1="15" y1="13.4" x2="19" y2="13.4"></line>
        </svg>
      </div>
      <div class="sidebar-brand-text">
        <div class="sidebar-brand-title">客户管理</div>
        <div class="sidebar-brand-sub">Customer CRM</div>
      </div>
    </div>

    <nav class="sidebar-nav">
      <!-- 单一高亮块：跟随选中项平移；内部反色文字随块反向位移，保证滑动全程文字可读 -->
      <div
        class="sidebar-active-pill"
        :class="{ ready: pillReady }"
        :style="{ transform: `translateY(${pillY}px)`, height: pillHeight + 'px' }"
        aria-hidden="true"
      >
        <div
          class="sidebar-active-ghost"
          :class="{ ready: pillReady }"
          :style="{ transform: `translateY(${-pillY}px)` }"
        >
          <div v-for="tab in tabs" :key="'ghost-' + tab.path" class="sidebar-item ghost-item" :class="{ active: currentRoute === tab.path }">
            <div class="sidebar-icon" v-html="tab.icon"></div>
            <div class="sidebar-text">{{ tab.text }}</div>
          </div>
        </div>
      </div>
      <div
        v-for="(tab, i) in tabs"
        :key="tab.path"
        :ref="(el) => setItemRef(el, i)"
        class="sidebar-item"
        :class="{ active: currentRoute === tab.path }"
        @click="switchTab(tab.path)"
      >
        <div class="sidebar-icon" v-html="tab.icon"></div>
        <div class="sidebar-text">{{ tab.text }}</div>
      </div>
    </nav>

    <div class="sidebar-footer">
      <div class="sidebar-user" v-if="userInfo">
        <div class="sidebar-avatar" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="10" r="3.2"/><path d="M5.5 18.5c.7-3 3.3-4.8 6.5-4.8s5.8 1.8 6.5 4.8"/></svg>
        </div>
        <div class="sidebar-user-info">
          <div class="sidebar-user-name">{{ userInfo.nickname || userInfo.username || '用户' }}</div>
          <div class="sidebar-user-role">ID {{ userInfo.user_id }} · {{ isAdmin ? '管理员' : '已登录' }}</div>
        </div>
      </div>
      <div class="sidebar-scope" v-if="isAdmin">
        <label class="scope-label">数据范围</label>
        <select class="scope-select" :value="scopeValue" @change="onScopeChange">
          <option value="all">全部用户</option>
          <option v-for="u in usersList" :key="u.id" :value="u.id">{{ u.nickname }}</option>
        </select>
      </div>
      <button class="theme-toggle" @click="toggle" :title="isDark ? '切换到浅色模式' : '切换到深色模式'">
        <svg v-if="isDark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"/></svg>
        <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
        <span>{{ isDark ? '浅色模式' : '深色模式' }}</span>
      </button>
      <div class="sidebar-version">v2.0.0</div>
    </div>
  </aside>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { getUserInfo } from '../utils/auth'
import { useScope } from '../composables/useScope'
import { useTheme } from '../composables/useTheme'

const router = useRouter()
const route = useRoute()
const { scopeUserId, users, isAdmin, setScope, loadUsers } = useScope()
const { isDark, toggle } = useTheme()

const userInfo = computed(() => getUserInfo())
const scopeValue = computed(() => (scopeUserId.value === null ? 'all' : scopeUserId.value))
// 防御性：users 在 mock/异常场景可能被赋成 {code,data} 包装对象或 null，过滤后只保留含 id 的项
const usersList = computed(() => (Array.isArray(users.value) ? users.value : []).filter((u) => u && u.id != null))

const tabs = [
  {
    name: 'Workbench',
    path: '/index',
    text: '工作台',
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7" rx="1.5"></rect><rect x="14" y="3" width="7" height="7" rx="1.5"></rect><rect x="3" y="14" width="7" height="7" rx="1.5"></rect><rect x="14" y="14" width="7" height="7" rx="1.5"></rect></svg>',
  },
  {
    name: 'AiImport',
    path: '/ai-import',
    text: '智能导入',
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path></svg>',
  },
  {
    name: 'Statistics',
    path: '/statistics',
    text: '统计',
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="20" x2="18" y2="10"></line><line x1="12" y1="20" x2="12" y2="4"></line><line x1="6" y1="20" x2="6" y2="14"></line></svg>',
  },
  {
    name: 'Mine',
    path: '/mine',
    text: '我的',
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>',
  },
]

const currentRoute = computed(() => route.path)

// ── 滑动高亮块：用真实 DOM 位置定位，避免写死菜单高度/间距 ──
const itemEls = ref([])
const pillY = ref(0)
const pillHeight = ref(44)
const pillReady = ref(false)

const activeIndex = computed(() => tabs.findIndex((t) => t.path === currentRoute.value))

function setItemRef(el, i) {
  if (el) itemEls.value[i] = el
}

function syncPill() {
  const el = itemEls.value[activeIndex.value]
  if (!el) return
  pillY.value = el.offsetTop
  pillHeight.value = el.offsetHeight
}

function switchTab(path) {
  if (route.path === path) return
  router.push(path)
}

// 路由变化后等 DOM 更新，再让高亮块滑到新位置
watch(currentRoute, () => nextTick(syncPill))

function onScopeChange(e) {
  const v = e.target.value
  setScope(v === 'all' ? null : Number(v))
}

onMounted(() => {
  if (isAdmin.value) loadUsers()
  nextTick(() => {
    syncPill()
    // 首帧先定位再显形，避免从顶部滑入
    requestAnimationFrame(() => { pillReady.value = true })
  })
  window.addEventListener('resize', syncPill)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', syncPill)
})
</script>

<style scoped>
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  width: var(--sidebar-width);
  background: var(--bloom-surface-tinted);
  border-right: 1px solid var(--bloom-rule);
  display: flex;
  flex-direction: column;
  z-index: var(--z-sidebar);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 22px 20px 18px;
  border-bottom: 1px solid var(--border-glass);
}

.sidebar-brand-icon {
  width: 40px;
  height: 40px;
  border-radius: var(--bloom-r-3);
  background: var(--bloom-coral);
  color: var(--bloom-ink-on-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 16px -8px rgba(255, 107, 71, 0.5);
}

.sidebar-brand-text {
  display: flex;
  flex-direction: column;
}

.sidebar-brand-title {
  font-family: var(--bloom-font-display);
  font-size: var(--bloom-fs-h3);
  font-weight: 400;
  letter-spacing: -0.02em;
  color: var(--bloom-ink);
  line-height: 1;
}

.sidebar-brand-sub {
  font-family: var(--bloom-font-mono);
  font-size: var(--bloom-fs-xs);
  color: var(--bloom-ink-3);
  letter-spacing: 0.06em;
  text-transform: uppercase;
  margin-top: 4px;
}

.sidebar-nav {
  --nav-pad-y: 16px;
  --nav-pad-x: 12px;
  --nav-gap: 4px;
  --pill-dur: 0.46s;
  --pill-ease: cubic-bezier(0.32, 0.72, 0, 1);
  position: relative;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: var(--nav-gap);
  padding: var(--nav-pad-y) var(--nav-pad-x);
}

/* 移动高亮块：位于菜单项上方，用 transform 平移，不触发重排 */
.sidebar-active-pill {
  position: absolute;
  left: var(--nav-pad-x);
  right: var(--nav-pad-x);
  top: 0;
  height: 44px;
  border-radius: var(--bloom-r-2);
  background: var(--bloom-ink);
  box-shadow: var(--bloom-shadow-md);
  overflow: hidden;
  opacity: 0;
  pointer-events: none;
  z-index: 2;
  will-change: transform;
}

.sidebar-active-pill.ready {
  opacity: 1;
  transition:
    transform var(--pill-dur) var(--pill-ease),
    height 0.3s var(--pill-ease),
    opacity 0.2s ease;
}

/* 反色文字层：整体与高亮块反向平移，保证和真实菜单项始终对齐；
   只有落在高亮块内的部分可见，滑过谁谁就自动变浅色 */
.sidebar-active-ghost {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  padding: var(--nav-pad-y) 0;
  display: flex;
  flex-direction: column;
  gap: var(--nav-gap);
  will-change: transform;
}

.sidebar-active-ghost.ready {
  transition: transform var(--pill-dur) var(--pill-ease);
}

.sidebar-active-ghost .ghost-item {
  color: var(--bloom-canvas);
  background: transparent;
  pointer-events: none;
  transition: none;
}

.sidebar-active-ghost .ghost-item.active {
  color: var(--bloom-canvas);
  font-weight: 600;
  background: transparent;
}

.sidebar-item {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 14px;
  height: 44px;
  border-radius: var(--bloom-r-2);
  font-size: var(--bloom-fs-body);
  font-weight: 500;
  color: var(--bloom-ink-2);
  background: transparent;
  cursor: pointer;
  transition: background var(--bloom-t-fast) var(--bloom-ease-out), color var(--bloom-t-fast) var(--bloom-ease-out);
}

.sidebar-item:hover:not(.active) {
  background: var(--bloom-surface-hover);
  color: var(--bloom-ink);
}

.sidebar-item.active {
  color: var(--bloom-ink);
  background: transparent;
  font-weight: 600;
}

.sidebar-item.active:hover {
  background: transparent;
}

.sidebar-icon {
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.sidebar-icon :deep(svg) {
  width: 100%;
  height: 100%;
}

.sidebar-text {
  font-size: var(--bloom-fs-body);
  letter-spacing: 0.3px;
}

@media (prefers-reduced-motion: reduce) {
  .sidebar-active-pill.ready { transition: opacity 0.15s ease; }
  .sidebar-active-ghost.ready { transition: none; }
  .sidebar-item.active { transition: background var(--bloom-t-fast) var(--bloom-ease-out); }
}

.sidebar-footer {
  padding: 16px 18px;
  border-top: 1px solid var(--bloom-rule);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.sidebar-user {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  border-radius: var(--bloom-r-3);
  background: var(--bloom-surface);
}

.sidebar-avatar {
  width: 32px;
  height: 32px;
  border-radius: var(--bloom-r-3);
  background: var(--bloom-canvas-tint);
  color: var(--bloom-ink-2);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.sidebar-avatar svg { width: 18px; height: 18px; display: block; }

.sidebar-user-info {
  min-width: 0;
}

.sidebar-user-name {
  font-size: var(--bloom-fs-body);
  font-weight: 600;
  color: var(--bloom-ink);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-user-role {
  margin-top: 2px;
  font-family: var(--bloom-font-mono);
  font-size: var(--bloom-fs-xs);
  color: var(--bloom-ink-3);
}

.sidebar-scope {
  border: 1px dashed var(--bloom-coral-line);
  border-radius: var(--bloom-r-2);
  padding: 8px 10px;
  background: var(--bloom-coral-soft);
}

.scope-label {
  display: block;
  margin-bottom: 4px;
  font-family: var(--bloom-font-mono);
  font-size: var(--bloom-fs-xs);
  font-weight: 700;
  color: var(--bloom-coral-ink);
  letter-spacing: 0.06em;
}

.scope-select {
  width: 100%;
  padding: 0;
  border: none;
  outline: none;
  background: transparent;
  font-family: inherit;
  font-size: var(--bloom-fs-xs);
  font-weight: 600;
  color: var(--bloom-ink);
  cursor: pointer;
}

.theme-toggle {
  width: 100%;
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 10px 12px;
  border-radius: var(--bloom-r-2);
  border: 1px solid var(--bloom-rule);
  background: var(--bloom-surface);
  color: var(--bloom-ink-2);
  font-size: var(--bloom-fs-sm);
  font-weight: 600;
  font-family: inherit;
  cursor: pointer;
  transition: background var(--bloom-t-fast) var(--bloom-ease-out);
}
.theme-toggle svg { width: 16px; height: 16px; }
.theme-toggle:hover { background: var(--bloom-surface-hover); }

.sidebar-version {
  padding: 0 4px;
  font-size: var(--bloom-fs-xs);
  color: var(--bloom-ink-3);
  letter-spacing: 0.5px;
}
</style>


