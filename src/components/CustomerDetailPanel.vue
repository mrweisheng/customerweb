<template>
  <!-- 客户编辑面板：销售只管"本次做了什么"（动作式录入），
       需求快照 / 跟进时间线 / 到店与成交记录由系统与 AI 自动归位 -->
  <div class="cdp-mask" v-if="show" @click="close" @touchmove.self.prevent @wheel.self.prevent>
    <div class="cdp-sheet" ref="sheetRef" @click.stop @touchmove="onSheetTouchMove">
      <div class="cdp-handle"></div>

      <!-- 头部：头像 + 客户名 + 阶段徽标（已成交/已到店/重点）+ 关闭 -->
      <div class="cdp-header">
        <div class="cdp-avatar" aria-hidden="true">
          <img v-if="props.customer?.customer_avatar_url && !avatarErr" :src="props.customer.customer_avatar_url" class="cdp-avatar-img" @error="avatarErr = true" />
          <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        </div>
        <div class="cdp-titlewrap">
          <div class="cdp-title">{{ customerName }}</div>
        </div>
        <!-- 阶段徽标：已成交 > 已到店 > ★重点 > ☆标重点（快捷入口），单一位置表达客户当前阶段 -->
        <span
          v-if="stagePill"
          class="cdp-star-pill"
          :class="[stagePill.key, { clickable: stagePill.clickable && !readonly }]"
          :title="stagePill.title"
          @click="onPillTap"
        >{{ stagePill.text }}</span>
        <button class="cdp-close" @click="close">×</button>
      </div>

      <div class="cdp-loading" v-if="panelLoading"><span class="cdp-loading-dot"></span>加载客户数据中…</div>

      <div class="cdp-body" v-if="!panelLoading">
        <!-- 当前需求（快照）：只读展示，来源信息自动维护，可手动变更 -->
        <div class="need-summary">
          <div class="ns-head">
            <svg class="sec-icon ic-danger" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 15s1-1 4-1 5 2 8 2 4-1 4-1V3s-1 1-4 1-5-2-8-2-4 1-4 1z"/><line x1="4" y1="22" x2="4" y2="15"/></svg>
            <span>当前需求</span>
            <button v-if="!readonly && customer.is_priority" class="ns-edit" @click="toggleAction('needs')">变更</button>
          </div>
          <div class="ns-text" :class="{ empty: !currentNeeds }">{{ currentNeeds || '暂无需求记录' }}</div>
          <div class="ns-hint" v-if="!readonly">登记到店 / 提交跟进时自动更新，AI 会在需求变化时提示</div>
        </div>

        <!-- AI 后台分析进行中：完成后自动回填当前需求 -->
        <div class="ai-pending" v-if="aiAnalyzing">
          <span class="ai-pending-dot"></span>AI 正在分析本次登记，需求如有变化会自动更新…
        </div>

        <!-- 主操作：未重点=到店/成交/标重点；已重点=到店/跟进/成交。点击就地展开表单，不再弹层 -->
        <template v-if="!readonly">
          <div class="zone-label">本次做了什么</div>
          <div class="act-row">
            <button class="act-chip" :class="{ active: actionType === 'visit' }" @click="toggleAction('visit')">
              <span class="act-main"><span class="act-ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 21s-7-6.2-7-11a7 7 0 0 1 14 0c0 4.8-7 11-7 11z"/><circle cx="12" cy="10" r="2.6"/></svg></span><span class="act-t">登记到店</span></span>
              <span class="act-sub">记录本次到店 · 自动标重点</span>
            </button>
            <button v-if="customer.is_priority" class="act-chip" :class="{ active: actionType === 'followup' }" @click="toggleAction('followup')">
              <span class="act-main"><span class="act-ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M20 14a2 2 0 0 1-2 2H8l-4 4V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2z"/></svg></span><span class="act-t">更新跟进</span></span>
              <span class="act-sub">电话 / 微信沟通内容</span>
            </button>
            <button class="act-chip deal" :class="{ active: showDealForm }" @click="toggleDeal()">
              <span class="act-main"><span class="act-ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M8.5 8l3.5 4 3.5-4M12 12v5M9 12.5h6M9 14.8h6"/></svg></span><span class="act-t">成交登记</span></span>
              <span class="act-sub">车辆 / 两地牌 · 双填双记</span>
            </button>
            <button v-if="customer.is_priority" class="act-chip plain" @click="confirmRemovePriority">
              <span class="act-main"><span class="act-ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3.5l2.6 5.3 5.9.8-4.3 4.1 1 5.8-5.2-2.7-5.2 2.7 1-5.8L3.5 9.6l5.9-.8z"/></svg></span><span class="act-t">取消重点</span></span>
              <span class="act-sub">移出重点客户列表</span>
            </button>
            <button v-if="!customer.is_priority" class="act-chip star" :class="{ active: actionType === 'priority' }" @click="toggleAction('priority')">
              <span class="act-main"><span class="act-ic"><svg viewBox="0 0 24 24" fill="currentColor" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3.5l2.6 5.3 5.9.8-4.3 4.1 1 5.8-5.2-2.7-5.2 2.7 1-5.8L3.5 9.6l5.9-.8z"/></svg></span><span class="act-t">标记重点</span></span>
              <span class="act-sub">可附一句当前需求</span>
            </button>
          </div>

          <!-- 内联操作区：在面板内就地展开，不弹二级弹层 -->
          <div class="inline-form" v-if="actionType && actionType !== 'deal'" ref="inlineFormRef">
            <div class="if-title">{{ actionType === 'visit' && editingVisit ? '编辑到店' : (formTitles[actionType] || '') }}
              <button class="if-close" @click="closeAction" aria-label="收起">✕</button>
            </div>

            <!-- 到店（登记/编辑） -->
            <template v-if="actionType === 'visit'">
              <div class="df-field">
                <label>到店时间</label>
                <input class="df-input" type="date" v-model="formVisit.visit_time" />
              </div>
              <div class="df-field">
                <label>本次到店情况{{ editingVisit && editingVisit.is_deal ? '（选填）' : '（必填）' }}</label>
                <textarea
                  class="df-input"
                  v-model.trim="formVisit.needs"
                  rows="3"
                  placeholder="客户说了什么、看了哪些车、本次沟通过程等，AI 会从中提取需求"
                ></textarea>
              </div>
              <div class="df-tab-hint" v-if="!editingVisit">保存后自动标为重点；AI 会从到店情况中提取需求快照</div>
              <div class="df-tab-hint" v-else-if="editingVisit.is_deal">该到店由成交记录自动生成，成交详情请在「成交记录」中编辑</div>
            </template>

            <!-- 跟进 -->
            <template v-else-if="actionType === 'followup'">
              <div class="df-field">
                <label>本次沟通内容</label>
                <textarea class="df-input" v-model.trim="followupDraft" rows="3" placeholder="做了什么 / 客户说了什么，如：电话聊了，预算从40万降到30万，想看X3"></textarea>
              </div>
              <div class="df-tab-hint">保存后 AI 在后台分析本次跟进，需求有变化会自动更新并提示</div>
            </template>

            <!-- 需求变更 -->
            <template v-else-if="actionType === 'needs'">
              <div class="df-field">
                <label>当前需求</label>
                <textarea class="df-input" v-model.trim="needsDraft" rows="3" placeholder="客户当前关注点，如：黑色SUV，预算40万，GLC/X3 对比中" maxlength="2000"></textarea>
              </div>
            </template>

            <!-- 标记重点 -->
            <template v-else-if="actionType === 'priority'">
              <div class="df-field">
                <label>情况说明{{ currentNeeds ? '（选填，已有需求）' : '（必填）' }}</label>
                <textarea class="df-input" v-model.trim="priorityDraft" rows="3" :placeholder="currentNeeds ? '可补充本次沟通情况，AI 会判断需求是否需要更新' : '如：客户主要咨询两地牌，对深圳湾有意向；AI 会从中提取需求'" maxlength="2000"></textarea>
              </div>
              <div class="df-tab-hint">填写的内容会作为一条动态记录，AI 会从中提取或更新需求</div>
            </template>

            <div class="df-btns">
              <button class="btn-plain" @click="closeAction">取消</button>
              <button
                class="btn-primary"
                :disabled="loading"
                @click="actionType === 'visit' ? submitVisit() : actionType === 'followup' ? submitFollowupAction() : actionType === 'needs' ? submitNeedsAction() : submitPriorityAction()"
              >{{ loading ? '保存中…' : '保存' }}</button>
            </div>
          </div>

          <!-- 成交表单：与到店/跟进共用同一表单区，结构化字段，不交给 AI -->
          <div class="inline-form" v-if="showDealForm" ref="dealFormRef">
            <div class="if-title">{{ editingDeal ? '编辑成交' : '添加成交' }}
              <button class="if-close" @click="showDealForm = false" aria-label="收起">✕</button>
            </div>
            <div class="df-tabs" v-if="!editingDeal">
              <button type="button" class="df-tab" :class="{ active: activeTab === 'vehicle' }" @click="activeTab = 'vehicle'">
                <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9-1.8-.5-4.5-1.1-4.5-1.1s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.5 2.8C1.4 12.4 1 13.2 1 14v2c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><circle cx="17" cy="17" r="2"/><path d="M9 17h6"/></svg>车辆
              </button>
              <button type="button" class="df-tab" :class="{ active: activeTab === 'plate' }" @click="activeTab = 'plate'">
                <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="6" width="20" height="12" rx="2"/><line x1="6" y1="10" x2="10" y2="10"/><line x1="6" y1="14" x2="9" y2="14"/><line x1="14" y1="14" x2="18" y2="14"/></svg>两地牌
              </button>
              <button type="button" class="df-tab" :class="{ active: activeTab === 'comprehensive' }" @click="activeTab = 'comprehensive'">
                <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><line x1="12" y1="22" x2="12" y2="7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg>综合
              </button>
              <button type="button" class="df-tab" :class="{ active: activeTab === 'hk_migration' }" @click="activeTab = 'hk_migration'">
                <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>香港移民
              </button>
            </div>
            <div class="df-tab-hint" v-if="!editingDeal">每个 Tab 独立录入，填几项就记几条成交</div>

            <div class="df-field" v-if="activeTab === 'vehicle'" :key="'vehicle'">
              <label>车架号</label>
              <input class="df-input" v-model.trim="formVehicle.vin" placeholder="VIN（选填，与车辆描述至少填一项）" maxlength="32" />
            </div>
            <div class="df-field" v-if="activeTab === 'vehicle'">
              <label>车辆描述</label>
              <input class="df-input" v-model.trim="formVehicle.vehicle_desc" placeholder="如 21款霸道4000 白色" />
            </div>
            <div class="df-field" v-if="activeTab === 'vehicle'">
              <label>金额</label>
              <input class="df-input" type="number" inputmode="decimal" v-model="formVehicle.amount" placeholder="车辆金额（选填）" />
            </div>
            <div class="df-field" v-if="activeTab === 'vehicle'">
              <label>成交时间</label>
              <input class="df-input" type="date" v-model="formVehicle.deal_time" />
            </div>

            <template v-if="activeTab === 'plate'">
              <div class="df-field">
                <label>口岸</label>
                <select class="df-input" v-model="formPlate.port">
                  <option value="">选择口岸</option>
                  <option v-for="p in PORTS" :key="p" :value="p">{{ p }}</option>
                </select>
              </div>
              <div class="df-field">
                <label>牌照</label>
                <div class="df-seg">
                  <button type="button" :class="{ active: formPlate.plate_kind === '期牌' }" @click="formPlate.plate_kind = '期牌'">期牌</button>
                  <button type="button" :class="{ active: formPlate.plate_kind === '现牌' }" @click="formPlate.plate_kind = '现牌'">现牌</button>
                </div>
              </div>
              <div class="df-field" v-if="formPlate.plate_kind === '现牌'">
                <label>车牌号</label>
                <input class="df-input" v-model.trim="formPlate.plate_number" placeholder="车牌号码" />
              </div>
              <div class="df-field">
                <label>金额</label>
                <input class="df-input" type="number" inputmode="decimal" v-model="formPlate.amount" placeholder="办牌金额（选填）" />
              </div>
              <div class="df-field">
                <label>成交时间</label>
                <input class="df-input" type="date" v-model="formPlate.deal_time" />
              </div>
            </template>

            <template v-if="activeTab === 'comprehensive'">
              <div class="df-field">
                <label>业务描述</label>
                <textarea
                  class="df-input"
                  v-model.trim="formComprehensive.vehicle_desc"
                  rows="3"
                  placeholder="一句话说明业务内容，如：到店办理的香港驾照、上牌服务、年检代办等"
                  maxlength="200"
                ></textarea>
              </div>
              <div class="df-field">
                <label>成交时间</label>
                <input class="df-input" type="date" v-model="formComprehensive.deal_time" />
              </div>
            </template>

            <template v-if="activeTab === 'hk_migration'">
              <div class="df-field">
                <label>服务描述</label>
                <textarea
                  class="df-input"
                  v-model.trim="formHkMigration.vehicle_desc"
                  rows="3"
                  placeholder="一句话说明服务内容，如：高才通A类申请、优才续签、受养人签证等"
                  maxlength="200"
                ></textarea>
              </div>
              <div class="df-field">
                <label>金额</label>
                <input class="df-input" type="number" inputmode="decimal" v-model="formHkMigration.amount" placeholder="服务金额（选填）" />
              </div>
              <div class="df-field">
                <label>成交时间</label>
                <input class="df-input" type="date" v-model="formHkMigration.deal_time" />
              </div>
            </template>

            <div class="df-field">
              <label>服务群名称</label>
              <input class="df-input" v-model.trim="dealServiceGroup" placeholder="该笔成交对应的服务群，选填" maxlength="50" />
            </div>

            <div class="df-btns">
              <button class="btn-plain" @click="showDealForm = false">取消</button>
              <button class="btn-primary" :disabled="loading" @click="submitDeal">{{ loading ? '保存中…' : '保存' }}</button>
            </div>
          </div>
        </template>

        <!-- 记录 Tab：动态 / 成交记录共用同一区域，互不挤占 -->
        <div class="record-tabs">
          <div class="rt-bar">
            <button class="rt-tab" :class="{ on: contentTab === 'timeline' }" @click="contentTab = 'timeline'">
              动态 <span class="rt-cnt">{{ timeline.length }}</span>
            </button>
            <button class="rt-tab" :class="{ on: contentTab === 'deals' }" @click="contentTab = 'deals'">
              成交记录 <span class="rt-cnt">{{ deals.length }}</span>
            </button>
            <span class="rt-total" v-if="contentTab === 'deals' && totalAmount">累计 ¥{{ totalAmount }}</span>
          </div>

          <!-- 动态时间线：跟进 / 邀约 / 到店 / 成交到店 / 需求变更 统一倒序 -->
          <div class="rt-body" v-show="contentTab === 'timeline'">
            <div class="tl" v-if="timeline.length">
              <div class="tl-item" v-for="e in timeline" :key="e.key">
                <span class="tl-tag" :class="e.tagClass">{{ e.tagLabel }}</span>
                <div class="tl-body">
                  <div class="tl-time">{{ e.time }}</div>
                  <template v-if="e.kind === 'visit'">
                    <div class="tl-content" v-if="e.visit.needs">{{ e.visit.needs }}</div>
                    <div class="tl-content empty" v-else-if="!e.visit.is_deal">（未填写需求）</div>
                    <div class="tl-meta">
                      <span v-if="e.visit.is_deal && dealSummary(e.visit.deal_id)">成交：{{ dealSummary(e.visit.deal_id) }}</span>
                      <span v-if="e.visit.remark">备注：{{ e.visit.remark }}</span>
                    </div>
                    <div class="tl-ops" v-if="!e.visit.is_deal && !readonly">
                      <span @click="openVisitForm(e.visit)">编辑</span>
                      <span class="danger" @click="confirmDeleteVisit(e.visit)">删除</span>
                    </div>
                  </template>
                  <template v-else>
                    <div class="tl-content">{{ e.content }}</div>
                  </template>
                </div>
              </div>
            </div>
            <div v-else class="sec-empty">{{ customer.is_priority ? '还没有记录，点上方「登记到店」或「更新跟进」开始' : '还没有记录，点上方「登记到店」开始，或先标记为重点' }}</div>
          </div>

          <div class="rt-body" v-show="contentTab === 'deals'">
            <div class="deal-list" v-if="deals.length">
              <div class="deal-item" v-for="d in deals" :key="d.id">
                <div class="deal-tag" :class="d.deal_type">
                  <svg class="ic" v-if="d.deal_type === 'vehicle'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9-1.8-.5-4.5-1.1-4.5-1.1s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.5 2.8C1.4 12.4 1 13.2 1 14v2c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><circle cx="17" cy="17" r="2"/><path d="M9 17h6"/></svg>
                  <svg class="ic" v-else-if="d.deal_type === 'plate'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="6" width="20" height="12" rx="2"/><line x1="6" y1="10" x2="10" y2="10"/><line x1="6" y1="14" x2="9" y2="14"/><line x1="14" y1="14" x2="18" y2="14"/></svg>
                  <svg class="ic" v-else-if="d.deal_type === 'comprehensive'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><line x1="12" y1="22" x2="12" y2="7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg>
                  <svg class="ic" v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
                  {{ d.deal_type === 'vehicle' ? '车辆' : d.deal_type === 'plate' ? '两地牌' : d.deal_type === 'comprehensive' ? '综合' : '香港移民' }}
                </div>
                <div class="deal-body">
                  <template v-if="d.deal_type === 'vehicle'">
                    <div class="deal-main">{{ d.vehicle_desc || '车辆' }}</div>
                    <div class="deal-sub" v-if="d.vin">车架号 {{ d.vin }}</div>
                  </template>
                  <template v-else-if="d.deal_type === 'plate'">
                    <div class="deal-main">{{ d.port || '-' }} · {{ d.plate_kind || '-' }}</div>
                    <div class="deal-sub" v-if="d.plate_number">车牌 {{ d.plate_number }}</div>
                  </template>
                  <template v-else-if="d.deal_type === 'comprehensive'">
                    <div class="deal-main">{{ d.vehicle_desc || '综合业务' }}</div>
                  </template>
                  <template v-else>
                    <div class="deal-main">{{ d.vehicle_desc || '香港移民服务' }}</div>
                  </template>
                  <div class="deal-sub" v-if="d.service_group">服务群 {{ d.service_group }}</div>
                  <div class="deal-meta">
                    <span v-if="d.deal_time"><svg class="ic meta-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg> {{ d.deal_time }}</span>
                    <span class="deal-amount" v-if="d.amount !== null && d.amount !== undefined">¥{{ formatAmount(d.amount) }}</span>
                  </div>
                  <div class="deal-remark" v-if="d.remark">{{ d.remark }}</div>
                </div>
                <div class="deal-ops" v-if="!readonly">
                  <span @click="openDealForm(d)">编辑</span>
                  <span class="danger" @click="confirmDeleteDeal(d)">删除</span>
                </div>
              </div>
            </div>
            <div v-else class="sec-empty">{{ readonly ? '暂无成交记录' : '暂无成交记录，点上方「成交登记」录入' }}</div>
          </div>
        </div>
      </div>

      <!-- 确认弹窗（取消重点 / 删除） -->
      <ConfirmDialog
        :show="confirm.show"
        :title="confirm.title"
        :desc="confirm.desc"
        :danger="confirm.danger"
        cancel-text="再想想"
        :confirm-text="confirm.confirmText"
        @cancel="confirm.show = false"
        @confirm="confirm.action"
      />

      <div class="toast" v-if="toast.show">{{ toast.message }}</div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, nextTick, onUnmounted } from 'vue'
import api from '../utils/api'
import { leadDateShort } from '../utils/constants'
import { useToast } from '../composables/useToast'
import ConfirmDialog from './ConfirmDialog.vue'

// 两地牌口岸（业务固定 4 个）
const PORTS = ['深圳湾', '莲塘', '沙头角', '港珠澳']

const props = defineProps({
  show: { type: Boolean, default: false },
  customer: { type: Object, default: () => ({}) },
  readonly: { type: Boolean, default: false }, // 管理员只读：隐藏一切写入口
})
const emit = defineEmits(['update:show', 'updated'])

// 头像加载失败兜底：URL 404/403 等场景降级回默认 SVG，避免 broken 图标
const avatarErr = ref(false)
// 切换客户时重置加载失败状态（避免上一个客户的失败状态带到下一个）
watch(() => props.customer?.id, () => { avatarErr.value = false })

const { toast, showToast } = useToast()

const followups = ref([])
const deals = ref([])
const visits = ref([])
const loading = ref(false)
const panelLoading = ref(false)
// 加载竞态保护：连续切换客户时丢弃过期响应
let loadSeq = 0

// 当前需求快照（面板内展示 + 保存后本地同步）
const currentNeeds = ref('')

// AI 后台分析状态：提交跟进后为 true，分析结束（或面板关闭/切换客户）后复位
const aiAnalyzing = ref(false)
let aiCheckTimers = []
function clearAiCheck() {
  aiCheckTimers.forEach(clearTimeout)
  aiCheckTimers = []
}

// ── 动作表单状态：visit/followup/needs/priority 四类（deal 直接开成交表单）──
const actionType = ref(null)
const followupDraft = ref('')
const needsDraft = ref('')
const priorityDraft = ref('')

// ── 到店表单（登记/编辑共用）─────────────────────────────
const editingVisit = ref(null)
const formVisit = reactive({ visit_time: today(), needs: '', remark: '' })

// ── 成交表单：车辆区 / 两地牌区 / 综合区 / 香港移民区 各自独立，互不干扰 ──────────
const showDealForm = ref(false)
const editingDeal = ref(null)
const activeTab = ref('vehicle')   // 'vehicle' | 'plate' | 'comprehensive' | 'hk_migration'
const contentTab = ref('timeline') // 记录区 Tab：'timeline' 动态 | 'deals' 成交记录
const formVehicle = reactive({ vin: '', vehicle_desc: '', amount: '', deal_time: today(), remark: '' })
const formPlate = reactive({ port: '', plate_kind: '期牌', plate_number: '', amount: '', deal_time: today(), remark: '' })
const formComprehensive = reactive({ vehicle_desc: '', deal_time: today() })
const formHkMigration = reactive({ vehicle_desc: '', amount: '', deal_time: today() })
const dealServiceGroup = ref('')   // 服务群名称：各类型成交通用，选填

const confirm = reactive({
  show: false, title: '', desc: '', danger: false, confirmText: '确认', action: () => {},
})

function today() {
  const d = new Date()
  const pad = (n) => String(n).padStart(2, '0')
  return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`
}

const customerName = computed(() => {
  const c = props.customer || {}
  const lead = c.lead_date_short || leadDateShort(c.lead_date)
  return lead ? `${lead}/${c.customer_name}` : (c.customer_name || '')
})
const totalAmount = computed(() => {
  const sum = deals.value.reduce((s, d) => s + (Number(d.amount) || 0), 0)
  return sum > 0 ? sum.toLocaleString() : null
})
// AI 需求自动更新的留痕前缀（跟进 / 到店两个来源）
const aiTraceRe = /^(需求已随跟进自动更新：|需求已自动更新：)/

// ── 动态时间线：跟进（邀约/重点/手动需求变更）+ 到店（含成交到店）合并倒序 ──
// 只展示用户自己录入的记录：到店自动生成的跟进由到店条目代表，
// AI 需求留痕（需求已自动更新等）不属于用户录入的动态，不展示（需求体现在快照卡）
const timeline = computed(() => {
  const entries = []
  for (const f of followups.value) {
    if (/^到店(:|：|未成交：)/.test(f.content)) continue
    if (aiTraceRe.test(f.content)) continue
    let tagLabel = '跟进', tagClass = 't-followup'
    if (/^更新需求：/.test(f.content)) { tagLabel = '需求'; tagClass = 't-needs' }
    else if (/^邀约到店：/.test(f.content)) { tagLabel = '邀约'; tagClass = 't-invite' }
    else if (/^(标注重点|取消重点)：/.test(f.content)) { tagLabel = '重点'; tagClass = 't-priority' }
    entries.push({
      key: `f${f.id}`, kind: 'followup', tagLabel, tagClass,
      time: formatTime(f.created_at), ts: f.created_at || '', content: f.content,
    })
  }
  for (const v of visits.value) {
    entries.push({
      key: `v${v.id}`, kind: 'visit',
      tagLabel: v.is_deal ? '成交到店' : '到店', tagClass: v.is_deal ? 't-deal' : 't-visit',
      time: v.visit_time || '', ts: v.visit_time ? `${v.visit_time}T23:59` : (v.created_at || ''),
      visit: v,
    })
  }
  return entries.sort((a, b) => String(b.ts).localeCompare(String(a.ts))).slice(0, 3) // 默认只展示最新 3 条
})

function close() {
  emit('update:show', false)
}
function formatTime(s) {
  if (!s) return ''
  return s.replace('T', ' ').slice(5, 16)
}
function formatAmount(n) {
  return Number(n).toLocaleString()
}

// ── 动作入口：表单在面板内就地展开，不弹二级弹层 ──────────
const formTitles = { visit: '登记到店', followup: '更新跟进', needs: '变更需求', priority: '标记重点' }
const inlineFormRef = ref(null)
const dealFormRef = ref(null)
const sheetRef = ref(null)

// ── 背景滚动锁定：弹窗打开期间锁住页面滚动，防手机端触摸/PC 滚轮穿透遮罩 ──
function onSheetTouchMove(e) {
  // 内容不足一屏时弹窗本身不可滚，不拦截的话触摸会穿透滚动背后的页面
  const el = sheetRef.value
  if (el && el.scrollHeight <= el.clientHeight) e.preventDefault()
}

watch(() => props.show, (open) => {
  const html = document.documentElement
  if (open) {
    // 补偿 PC 端滚动条消失造成的布局跳动
    const gap = window.innerWidth - html.clientWidth
    html.classList.add('cdp-lock')
    if (gap > 0) html.style.paddingRight = `${gap}px`
  } else {
    html.classList.remove('cdp-lock')
    html.style.paddingRight = ''
  }
})

onUnmounted(() => {
  document.documentElement.classList.remove('cdp-lock')
  document.documentElement.style.paddingRight = ''
  clearAiCheck()
})

function scrollFormIntoView(deal = false) {
  nextTick(() => {
    (deal ? dealFormRef.value : inlineFormRef.value)?.scrollIntoView?.({ behavior: 'smooth', block: 'start' })
  })
}

function toggleAction(type) {
  // 正在编辑某条到店时再点「登记到店」→ 切换为新的空白登记，而不是收起
  if (actionType.value === type && !(type === 'visit' && editingVisit.value)) { closeAction(); return }
  openAction(type)
}
function openAction(type) {
  if (type === 'deal') { openDealForm(null); return }
  showDealForm.value = false // 唯一表单区：一次只展开一个表单
  if (type === 'visit') { resetVisitForm(); editingVisit.value = null }
  if (type === 'followup') followupDraft.value = ''
  if (type === 'needs') needsDraft.value = currentNeeds.value
  if (type === 'priority') priorityDraft.value = ''
  actionType.value = type
  scrollFormIntoView(false)
}
function closeAction() {
  actionType.value = null
}

// 成交登记动作：再点一次收起表单
function toggleDeal() {
  if (showDealForm.value) { showDealForm.value = false; return }
  openDealForm(null)
}

// 头部阶段徽标：已成交 > 已到店 > ★重点 > ☆标重点（快捷入口）
// 只展示客户当前所处的最高阶段；★重点可点击取消（二次确认）、☆标重点打开标记表单
const stagePill = computed(() => {
  if (deals.value.length) return { key: 'deal', text: '已成交' }
  if (props.customer?.last_visit_at) return { key: 'visited', text: '已到店' }
  if (props.customer?.is_priority) return { key: 'priority', text: '★ 重点', clickable: true, title: '点击取消重点' }
  if (!props.readonly) return { key: 'none', text: '☆ 标重点', clickable: true, title: '标记为重点客户' }
  return null
})
function onPillTap() {
  if (props.readonly) return
  const key = stagePill.value?.key
  if (key === 'priority') confirmRemovePriority()
  else if (key === 'none') openAction('priority')
}

async function loadData(silent = false) {
  const id = props.customer?.id
  if (!id) return
  const seq = ++loadSeq
  if (!silent) panelLoading.value = true
  try {
    const [f, d, v, c] = await Promise.all([
      api.get(`/customers/${id}/followups`),
      api.get(`/customers/${id}/deals`),
      api.get(`/customers/${id}/visits`),
      api.get(`/customers/${id}`),
    ])
    if (seq !== loadSeq) return // 已切换到其他客户，丢弃过期响应
    followups.value = f || []
    deals.value = d || []
    visits.value = v || []
    // 同步客户最新状态：当前需求/重点标记可能已被 AI 后台分析或其他端更新
    if (c) {
      currentNeeds.value = c.current_needs || ''
      if (props.customer && props.customer.id === id) {
        props.customer.current_needs = c.current_needs || ''
        props.customer.is_priority = !!c.is_priority
        if (c.last_visit_at) props.customer.last_visit_at = c.last_visit_at
      }
    }
  } catch (e) {
    if (seq === loadSeq) showToast(e.message || '加载失败')
  } finally {
    if (!silent && seq === loadSeq) panelLoading.value = false
  }
}

watch(
  () => [props.show, props.customer?.id],
  ([isShow]) => {
    if (isShow) {
      actionType.value = null
      showDealForm.value = false
      editingVisit.value = null
      contentTab.value = 'timeline'
      clearAiCheck()
      aiAnalyzing.value = false
      currentNeeds.value = props.customer?.current_needs || ''
      // 先清空旧客户数据，避免加载期间显示上一位客户的记录
      followups.value = []
      deals.value = []
      visits.value = []
      loadData()
    }
  }
)

// ── 到店：登记 / 编辑 ───────────────────────────────────
function resetVisitForm() {
  Object.assign(formVisit, {
    visit_time: today(),
    // 到店情况为自由描述（客户说了什么/沟通过程），需求由 AI 从中提取，不预填旧需求
    needs: '',
    remark: '',
  })
}

function openVisitForm(visitRow) {
  showDealForm.value = false // 唯一表单区：一次只展开一个表单
  resetVisitForm()
  if (visitRow) {
    editingVisit.value = visitRow
    Object.assign(formVisit, {
      visit_time: visitRow.visit_time || today(),
      needs: visitRow.needs || '',
      remark: visitRow.remark || '',
    })
  } else {
    editingVisit.value = null
  }
  actionType.value = 'visit'
  scrollFormIntoView(false)
}

async function submitVisit() {
  if (loading.value) return
  const cid = props.customer.id
  const needs = formVisit.needs.trim()
  // 新增（未成交）需求必填；编辑已成交到店时需求可留空
  const isDealVisit = editingVisit.value && editingVisit.value.is_deal
  if (!isDealVisit && !needs) return showToast('请填写需求')
  loading.value = true
  try {
    const maxIdBefore = followups.value.reduce((m, f) => Math.max(m, f.id), 0)
    const needsAtSave = currentNeeds.value
    if (editingVisit.value) {
      await api.put(`/customers/${cid}/visits/${editingVisit.value.id}`, {
        visit_time: formVisit.visit_time,
        needs,
        remark: formVisit.remark,
      })
      showToast('到店记录已更新')
    } else {
      await api.post(`/customers/${cid}/visits`, {
        visit_time: formVisit.visit_time,
        needs,
        remark: formVisit.remark,
      })
      showToast('到店已记录，已自动标为重点')
    }
    closeAction()
    // 新增到店后端会自动标重点；当前需求不由到店内容直接覆盖，
    // 由 AI 后台分析本次到店内容后决定是否更新（与跟进同款流程）
    if (!editingVisit.value && props.customer) {
      props.customer.is_priority = true
    }
    await loadData()
    emit('updated')
    if (!editingVisit.value) {
      scheduleAiNeedCheck(cid, maxIdBefore, needsAtSave)
    }
  } catch (e) {
    showToast(e.message || '保存失败')
  } finally {
    loading.value = false
  }
}

// 到店记录若关联了成交，展示成交摘要
function dealSummary(dealId) {
  if (!dealId) return ''
  const d = deals.value.find((x) => x.id === dealId)
  if (!d) return ''
  if (d.deal_type === 'vehicle') return d.vehicle_desc || '车辆'
  if (d.deal_type === 'comprehensive') return d.vehicle_desc || '综合业务'
  if (d.deal_type === 'hk_migration') return d.vehicle_desc || '香港移民服务'
  return `${d.port || ''} ${d.plate_kind || ''}`.trim() || '两地牌'
}

function confirmDeleteVisit(visitRow) {
  Object.assign(confirm, {
    show: true,
    title: '删除到店记录',
    desc: '确认删除这条到店记录？（不会删除关联的成交记录）',
    danger: true,
    confirmText: '删除',
    action: async () => {
      confirm.show = false
      try {
        await api.delete(`/customers/${props.customer.id}/visits/${visitRow.id}`)
        await loadData()
        emit('updated')
        showToast('已删除')
      } catch (e) {
        showToast(e.message || '删除失败')
      }
    },
  })
}

// ── AI 后台分析公共逻辑：面板提示进行中，5s/15s/32s 静默复查回填结果 ──
// （服务端 AI 超时上限 30s；面板关闭/切换客户即停止复查，数据后台照常落库）
function scheduleAiNeedCheck(cid, maxIdBefore, needsAtSave) {
  aiAnalyzing.value = true
  clearAiCheck()
  let notified = false
  aiCheckTimers = [5000, 15000, 32000].map((ms) => setTimeout(async () => {
    if (!props.show || props.customer?.id !== cid) {
      clearAiCheck()
      aiAnalyzing.value = false
      return
    }
    await loadData(true)
    const trace = followups.value.find((f) => f.id > maxIdBefore && aiTraceRe.test(f.content))
    if (trace) {
      const newNeeds = trace.content.replace(aiTraceRe, '').trim()
      if (newNeeds) {
        currentNeeds.value = newNeeds
        if (props.customer) props.customer.current_needs = newNeeds
      }
      aiAnalyzing.value = false
      clearAiCheck()
      if (!notified) {
        notified = true
        showToast('AI 检测到需求变化，已自动更新')
      }
    } else if (ms === 32000) {
      // 最后一查仍无结论（AI 超时或判定无变更）：静默结束，需求保持原样
      aiAnalyzing.value = false
    }
  }, ms))
}

// ── 跟进：保存立即完成；AI 在后台静默分析，完成后自动回填当前需求 ──
async function submitFollowupAction() {
  const content = followupDraft.value.trim()
  if (!content) return showToast('请填写跟进内容')
  loading.value = true
  try {
    const cid = props.customer.id
    const maxIdBefore = followups.value.reduce((m, f) => Math.max(m, f.id), 0)
    const needsAtSave = currentNeeds.value
    await api.post(`/customers/${cid}/followups`, { content })
    showToast('跟进已记录')
    followupDraft.value = ''
    closeAction()
    await loadData()
    emit('updated')
    scheduleAiNeedCheck(cid, maxIdBefore, needsAtSave)
  } catch (e) {
    showToast(e.message || '保存失败')
  } finally {
    loading.value = false
  }
}

// ── 需求变更：直接改快照，留痕时间线 ─────────────────────
async function submitNeedsAction() {
  const needs = needsDraft.value.trim()
  if (!needs) return showToast('请填写需求内容')
  if (needs === currentNeeds.value) { closeAction(); return }
  loading.value = true
  try {
    await api.put(`/customers/${props.customer.id}/needs`, { needs, followup: true })
    currentNeeds.value = needs
    if (props.customer) props.customer.current_needs = needs
    showToast('需求已更新')
    closeAction()
    await loadData()
    emit('updated')
  } catch (e) {
    showToast(e.message || '保存失败')
  } finally {
    loading.value = false
  }
}

// ── 标记重点：情况说明落一条动态（标注重点：xxx），AI 从中提取/更新需求 ────
async function submitPriorityAction() {
  const note = priorityDraft.value.trim()
  if (!note && !currentNeeds.value) return showToast('请写一句情况说明，AI 才能提取需求')
  loading.value = true
  try {
    const cid = props.customer.id
    if (note) {
      // 内容作为动态落库，随后 AI 后台提取需求（复用跟进同款轮询回填机制）
      const maxIdBefore = followups.value.reduce((m, f) => Math.max(m, f.id), 0)
      const needsAtSave = currentNeeds.value
      await api.post(`/customers/${cid}/followups`, { content: `标注重点：${note}` })
      await api.put(`/customers/${cid}/priority`, { is_priority: true })
      if (props.customer) props.customer.is_priority = true
      showToast('已标为重点')
      priorityDraft.value = ''
      closeAction()
      await loadData()
      emit('updated')
      scheduleAiNeedCheck(cid, maxIdBefore, needsAtSave)
    } else {
      // 已有需求且未补充说明：仅打重点标记
      await api.put(`/customers/${cid}/priority`, { is_priority: true })
      if (props.customer) props.customer.is_priority = true
      showToast('已标为重点')
      priorityDraft.value = ''
      closeAction()
      await loadData()
      emit('updated')
    }
  } catch (e) {
    showToast(e.message || '操作失败')
  } finally {
    loading.value = false
  }
}

// ── 取消重点（头部⭐）────────────────────────────────────
function confirmRemovePriority() {
  Object.assign(confirm, {
    show: true,
    title: '取消重点',
    desc: `确认将「${props.customer?.customer_name || ''}」移出重点客户？`,
    danger: true,
    confirmText: '确认移除',
    action: async () => {
      confirm.show = false
      try {
        await api.put(`/customers/${props.customer.id}/priority`, { is_priority: false })
        if (props.customer) props.customer.is_priority = false
        showToast('已移出重点')
        emit('updated')
        // 取消重点后该客户已不属于当前列表语境，关闭面板：
        // 避免用户在过期上下文里继续操作（如登记到店会再次自动标重点，等于撤销刚才的移除）
        close()
      } catch (e) {
        showToast(e.message || '操作失败')
      }
    },
  })
}

// ── 成交（结构化表单，原逻辑保留）────────────────────────
function resetForm() {
  Object.assign(formVehicle, { vin: '', vehicle_desc: '', amount: '', deal_time: today(), remark: '' })
  Object.assign(formPlate, { port: '', plate_kind: '期牌', plate_number: '', amount: '', deal_time: today(), remark: '' })
  Object.assign(formComprehensive, { vehicle_desc: '', deal_time: today() })
  Object.assign(formHkMigration, { vehicle_desc: '', amount: '', deal_time: today() })
  dealServiceGroup.value = ''
}

function openDealForm(deal) {
  resetForm()
  if (deal) {
    editingDeal.value = deal
    activeTab.value = deal.deal_type      // 编辑：切到该条对应 Tab
    dealServiceGroup.value = deal.service_group || ''
    if (deal.deal_type === 'vehicle') {
      Object.assign(formVehicle, {
        vin: deal.vin || '', vehicle_desc: deal.vehicle_desc || '', amount: deal.amount ?? '',
        deal_time: deal.deal_time || today(), remark: deal.remark || '',
      })
    } else if (deal.deal_type === 'plate') {
      Object.assign(formPlate, {
        port: deal.port || '',
        plate_kind: deal.plate_kind || '期牌',
        plate_number: deal.plate_number || '',
        amount: deal.amount ?? '',
        deal_time: deal.deal_time || today(), remark: deal.remark || '',
      })
    } else if (deal.deal_type === 'comprehensive') {
      // 综合业务：vehicle_desc 复用为业务描述
      Object.assign(formComprehensive, {
        vehicle_desc: deal.vehicle_desc || '',
        deal_time: deal.deal_time || today(),
      })
    } else {
      // 香港移民：vehicle_desc 复用为服务描述
      Object.assign(formHkMigration, {
        vehicle_desc: deal.vehicle_desc || '',
        amount: deal.amount ?? '',
        deal_time: deal.deal_time || today(),
      })
    }
  } else {
    editingDeal.value = null
    activeTab.value = 'vehicle'           // 新增：默认车辆 Tab
  }
  actionType.value = null                 // 唯一表单区：一次只展开一个表单
  contentTab.value = 'deals'              // 打开成交表单时切到成交记录，录入与既有成交同屏
  showDealForm.value = true
  scrollFormIntoView(true)
}

async function submitDeal() {
  if (loading.value) return
  const cid = props.customer.id
  loading.value = true
  try {
    if (editingDeal.value) {
      // 编辑：单条，按原类型提交
      const d = editingDeal.value
      const payload = { deal_type: d.deal_type, service_group: dealServiceGroup.value.trim() || null }
      if (d.deal_type === 'vehicle') {
        if (!formVehicle.vin.trim() && !formVehicle.vehicle_desc.trim()) return showToast('请填写车架号或车辆描述')
        Object.assign(payload, {
          vin: formVehicle.vin, vehicle_desc: formVehicle.vehicle_desc, amount: formVehicle.amount || null,
          deal_time: formVehicle.deal_time, remark: formVehicle.remark,
        })
      } else if (d.deal_type === 'plate') {
        if (!formPlate.port) return showToast('请选择口岸')
        Object.assign(payload, {
          port: formPlate.port, plate_kind: formPlate.plate_kind,
          plate_number: formPlate.plate_number, amount: formPlate.amount || null,
          deal_time: formPlate.deal_time, remark: formPlate.remark,
        })
      } else if (d.deal_type === 'comprehensive') {
        // 综合业务编辑：vehicle_desc 即业务描述
        if (!formComprehensive.vehicle_desc.trim()) return showToast('请填写业务描述')
        Object.assign(payload, {
          vehicle_desc: formComprehensive.vehicle_desc.trim(),
          deal_time: formComprehensive.deal_time,
        })
      } else {
        // 香港移民编辑：vehicle_desc 即服务描述
        if (!formHkMigration.vehicle_desc.trim()) return showToast('请填写服务描述')
        Object.assign(payload, {
          vehicle_desc: formHkMigration.vehicle_desc.trim(),
          amount: formHkMigration.amount || null,
          deal_time: formHkMigration.deal_time,
        })
      }
      await api.put(`/customers/${cid}/deals/${d.id}`, payload)
      showToast('成交已更新')
    } else {
      // 新增：车辆区/两地牌区/综合区按填写内容分别生成，可同时出 1~3 条
      const items = []
      if (formVehicle.vin.trim() || formVehicle.vehicle_desc.trim()) {
        items.push({
          deal_type: 'vehicle', vin: formVehicle.vin.trim(), vehicle_desc: formVehicle.vehicle_desc.trim(),
          amount: formVehicle.amount || null, deal_time: formVehicle.deal_time, remark: formVehicle.remark,
        })
      }
      if (formPlate.port) {
        items.push({
          deal_type: 'plate', port: formPlate.port, plate_kind: formPlate.plate_kind,
          plate_number: formPlate.plate_number.trim(), amount: formPlate.amount || null,
          deal_time: formPlate.deal_time, remark: formPlate.remark,
        })
      }
      if (formComprehensive.vehicle_desc.trim()) {
        items.push({
          deal_type: 'comprehensive', vehicle_desc: formComprehensive.vehicle_desc.trim(),
          deal_time: formComprehensive.deal_time,
        })
      }
      if (formHkMigration.vehicle_desc.trim()) {
        items.push({
          deal_type: 'hk_migration', vehicle_desc: formHkMigration.vehicle_desc.trim(),
          amount: formHkMigration.amount || null, deal_time: formHkMigration.deal_time,
        })
      }
      if (!items.length) return showToast('请至少填写一项成交内容')
      // 服务群名称为本次表单公共字段：同时录入多条成交时每条都写入
      const serviceGroup = dealServiceGroup.value.trim() || null
      items.forEach((it) => { it.service_group = serviceGroup })
      for (const it of items) await api.post(`/customers/${cid}/deals`, it)
      showToast(`已记录 ${items.length} 条成交，已自动移出重点列表`)
    }
    showDealForm.value = false
    // 新增成交后端会自动移出重点，同步面板开关状态
    if (!editingDeal.value && props.customer) props.customer.is_priority = false
    await loadData()
    emit('updated')
  } catch (e) {
    showToast(e.message || '保存失败')
  } finally {
    loading.value = false
  }
}

function confirmDeleteDeal(deal) {
  Object.assign(confirm, {
    show: true,
    title: '删除成交',
    desc: '确认删除这条成交记录？此操作不可撤销。',
    danger: true,
    confirmText: '删除',
    action: async () => {
      confirm.show = false
      try {
        await api.delete(`/customers/${props.customer.id}/deals/${deal.id}`)
        await loadData()
        emit('updated')
        showToast('已删除')
      } catch (e) {
        showToast(e.message || '删除失败')
      }
    },
  })
}
</script>

<style scoped>
.cdp-mask {
  position: fixed; inset: 0; background: rgba(26, 22, 20, .32);
  display: flex; align-items: flex-end; justify-content: center; z-index: var(--z-modal);
}
.cdp-sheet {
  width: 100%; background: var(--surface);
  border-radius: var(--bloom-r-4) var(--bloom-r-4) 0 0; padding: 20px;
  padding-bottom: calc(20px + env(safe-area-inset-bottom));
  max-height: 92vh; max-height: 92dvh; overflow-y: auto; position: relative;
  /* 滚动到底不连带拖动底层页面，避免"越滚越乱"的失控感 */
  overscroll-behavior: contain;
}
/* 抽屉把手 + 头部吸顶：内容再长、滚到多深，客户名和关闭按钮始终可见可点。
   把手 top:12 / 头部 top:30 与自然位置（padding 20 + 把手 4 + 间距 14）对齐，
   滚动 8px 后两者同时吸附，吸住后间距与静止时一致 */
.cdp-handle { position: sticky; top: 12px; z-index: 2; width: 36px; height: 4px; border-radius: var(--bloom-r-full); background: var(--bloom-rule-strong); margin: 0 auto 14px; }

.cdp-header {
  position: sticky; top: 30px; z-index: 3;
  display: flex; align-items: center; gap: 10px; margin-bottom: 12px;
  background: var(--surface);
  border-bottom: 1px solid var(--border-glass);
  box-shadow: var(--bloom-shadow-sm);
  padding: 2px 0 10px;
}
/* 覆盖 sheet 顶部到吸顶级之间的空隙，滚动内容不再从把手两侧穿过 */
.cdp-header::before {
  content: '';
  position: absolute;
  left: -20px; right: -20px; top: -30px; height: 30px;
  background: var(--surface);
}
.cdp-header > * { position: relative; }
.cdp-loading { display: flex; align-items: center; justify-content: center; gap: 8px; padding: 22px 0 8px; font-size: var(--bloom-fs-sm); color: var(--text-tertiary); }
.cdp-loading-dot { width: 16px; height: 16px; border: 2px solid var(--bloom-sky-line); border-top-color: var(--bloom-sky-ink); border-radius: 50%; animation: cdp-spin 0.8s linear infinite; }
@keyframes cdp-spin { to { transform: rotate(360deg); } }
.cdp-avatar {
  width: 40px; height: 40px; border-radius: var(--bloom-r-3); flex-shrink: 0;
  background: var(--bloom-canvas-tint); color: var(--bloom-ink-2);
  display: flex; align-items: center; justify-content: center;
}
.cdp-avatar svg { width: 21px; height: 21px; }
.cdp-avatar-img { width: 100%; height: 100%; object-fit: cover; border-radius: inherit; display: block; }
.cdp-titlewrap { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 1px; }
.cdp-title { font-size: var(--bloom-fs-lead); font-weight: 700; color: var(--text-primary); min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
/* 头部阶段徽标：已成交/已到店/重点，单一位置表达客户当前阶段 */
.cdp-star-pill.clickable { cursor: pointer; }
.cdp-star-pill.clickable:active { transform: scale(0.95); }
/* 阶段色：重点=日光黄 / 已到店=天蓝 / 已成交=薄荷；默认中性=非重点快捷标重点入口。
   一律「浅底 + 深字 + 描边」，实心彩色上不再放白字 */
.cdp-star-pill.priority { background: var(--bloom-sun-soft); border-color: var(--bloom-sun-line); color: var(--bloom-sun-ink); }
.cdp-star-pill.visited { background: var(--bloom-sky-soft); border-color: var(--bloom-sky-line); color: var(--bloom-sky-ink); }
.cdp-star-pill.deal { background: var(--bloom-mint-soft); border-color: var(--bloom-mint-line); color: var(--bloom-mint-ink); }
.cdp-close {
  width: 34px; height: 34px; border: none; background: var(--bloom-canvas-tint); border-radius: var(--bloom-r-full);
  font-size: 20px; color: var(--text-secondary); cursor: pointer; line-height: 1; flex-shrink: 0;
  transition: transform 0.15s, opacity 0.15s;
}
.cdp-close:active { transform: scale(0.9); opacity: 0.7; }
.cdp-star-pill {
  flex-shrink: 0; display: inline-flex; align-items: center; gap: 4px;
  padding: 7px 13px; border-radius: var(--bloom-r-full); font-size: var(--bloom-fs-sm); font-weight: 700; font-family: inherit;
  background: var(--bloom-canvas-tint); color: var(--bloom-ink-2);
  border: 1px solid var(--border-glass);
  transition: all 0.15s;
}

.sec-icon { width: 15px; height: 15px; flex-shrink: 0; }
.ic-danger { color: var(--danger); }
.sec-empty { font-size: var(--bloom-fs-sm); color: var(--text-tertiary); padding: 6px 0; line-height: 1.6; }

/* ── 当前需求摘要卡 ── */
.need-summary {
  background: linear-gradient(135deg, var(--bloom-sky-soft), var(--bloom-surface) 72%);
  border: 1px solid var(--bloom-sky-line);
  border-radius: var(--bloom-r-3); padding: 13px 14px; margin-bottom: 12px;
}
.ns-head { display: flex; align-items: center; gap: 6px; font-size: var(--bloom-fs-sm); font-weight: 700; color: var(--bloom-sky-ink); }
.ns-edit {
  margin-left: auto; font-size: var(--bloom-fs-xs); font-weight: 700; color: var(--bloom-sky-ink);
  background: var(--surface); border-radius: var(--bloom-r-full); padding: 4px 13px;
  box-shadow: var(--bloom-shadow-sm); cursor: pointer; border: none;
  font-family: inherit;
}
.ns-text { font-size: var(--bloom-fs-body); line-height: 1.65; color: var(--text-primary); word-break: break-all; margin-top: 8px; }
.ns-text.empty { color: var(--text-tertiary); }
.ns-hint { font-size: var(--bloom-fs-xs); color: var(--text-tertiary); margin-top: 8px; }

/* ── AI 后台分析进行中 ── */
.ai-pending {
  display: flex; align-items: center; gap: 7px;
  font-size: var(--bloom-fs-xs); color: var(--bloom-sky-ink);
  background: var(--bloom-sky-soft); border-radius: var(--bloom-r-2);
  padding: 8px 12px; margin-bottom: 12px;
}
.ai-pending-dot {
  width: 12px; height: 12px; flex-shrink: 0;
  border: 2px solid var(--bloom-sky-line); border-top-color: var(--bloom-sky-ink);
  border-radius: 50%; animation: cdp-spin 0.8s linear infinite;
}

/* ── 动作区：主操作按钮（移动端紧凑 chips，PC 展示副标题卡片）── */
.zone-label { font-size: var(--bloom-fs-xs); font-weight: 700; color: var(--text-secondary); letter-spacing: 2px; margin: 2px 0 9px; }
/* 可换行：重点客户有 4 个动作（含取消重点），窄屏放不下时第 4 个独占一行 */
.act-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; }
.act-chip {
  flex: 1 1 calc(33.33% - 6px); min-width: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
  padding: 10px 4px; border-radius: var(--bloom-r-3); border: 1.5px solid var(--bloom-sky-line);
  background: var(--bloom-sky-soft); color: var(--bloom-sky-ink);
  font-family: inherit; cursor: pointer;
  transition: all 0.15s;
}
.act-main { display: flex; align-items: center; gap: 5px; }
.act-chip .act-ic { display: inline-flex; }
.act-chip .act-ic svg { width: 16px; height: 16px; display: block; }
.act-chip .act-t { font-size: var(--bloom-fs-body); font-weight: 700; white-space: nowrap; }
.act-chip .act-sub { display: none; font-size: var(--bloom-fs-xs); font-weight: 600; color: var(--bloom-ink-3); line-height: 1.3; text-align: center; }
.act-chip:active { transform: scale(0.96); opacity: 0.8; }
.act-chip.star { border-color: var(--bloom-sun-line); background: var(--bloom-sun-soft); color: var(--bloom-sun-ink); }
/* 取消重点：中性底、悬停示警，与主操作区分 */
.act-chip.plain { border-color: var(--border-glass); background: var(--bloom-canvas-tint); color: var(--text-secondary); }
/* 展开状态：当前正打开的表单对应按钮高亮 —— 深墨实心 + 画布色文字（深浅模式自动翻转，
   不再出现「实心彩色 + 白字」的低对比组合） */
.act-chip.active { background: var(--bloom-ink); color: var(--bloom-canvas); border-color: var(--bloom-ink); }
.act-chip.star.active { background: var(--bloom-sun); color: var(--bloom-ink-on-accent); border-color: var(--bloom-sun); }
.act-chip.active .act-sub { color: var(--bloom-canvas); opacity: .78; }

/* ── 记录 Tab：动态 / 成交记录 ── */
.record-tabs { border-top: 1px solid var(--border-glass); padding-top: 12px; }
.rt-bar { display: flex; align-items: center; gap: 20px; border-bottom: 1.5px solid var(--border-glass); padding: 0 2px; }
.rt-tab {
  position: relative; display: flex; align-items: center; gap: 6px;
  padding: 6px 2px 10px; border: none; background: none;
  font-size: var(--bloom-fs-body); font-weight: 700; color: var(--text-secondary); font-family: inherit; cursor: pointer;
}
.rt-cnt { font-size: var(--bloom-fs-xs); font-weight: 700; background: var(--bloom-canvas-tint); color: var(--bloom-ink-2); border-radius: var(--bloom-r-full); padding: 1px 8px; }
.rt-tab.on { color: var(--bloom-ink); }
.rt-tab.on .rt-cnt { background: var(--bloom-coral-soft); color: var(--bloom-coral-ink); }
.rt-tab.on::after { content: ''; position: absolute; left: 0; right: 0; bottom: -1.5px; height: 3px; border-radius: 3px; background: var(--bloom-coral); }
.rt-total { margin-left: auto; font-size: var(--bloom-fs-sm); font-weight: 700; color: var(--bloom-coral-ink); }
.rt-body { padding-top: 12px; }

/* ── 动态时间线 ── */
.tl { display: flex; flex-direction: column; gap: 10px; }
.tl-item { display: flex; gap: 9px; align-items: flex-start; background: var(--bloom-canvas); border-radius: var(--bloom-r-3); padding: 10px 12px; }
.tl-tag {
  flex-shrink: 0; margin-top: 1px; font-size: var(--bloom-fs-xs); font-weight: 700;
  padding: 3px 8px; border-radius: var(--bloom-r-1); white-space: nowrap;
}
/* 标签一律「浅底 + 深字」，不用实心彩色 + 白字 */
.t-followup { background: var(--bloom-sky-soft); color: var(--bloom-sky-ink); }
.t-invite { background: var(--bloom-lavender-soft); color: var(--bloom-lavender-ink); }
.t-needs { background: var(--bloom-sun-soft); color: var(--bloom-sun-ink); }
.t-priority { background: var(--bloom-sun-soft); color: var(--bloom-sun-ink); }
.t-visit { background: var(--bloom-mint-soft); color: var(--bloom-mint-ink); }
.t-deal { background: var(--bloom-mint-soft); color: var(--bloom-mint-ink); }
.tl-body { flex: 1; min-width: 0; }
.tl-time { font-size: var(--bloom-fs-xs); font-weight: 600; color: var(--text-tertiary); margin-bottom: 3px; }
.tl-content { font-size: var(--bloom-fs-body); color: var(--text-primary); line-height: 1.5; word-break: break-all; }
.tl-content.empty { color: var(--text-tertiary); font-size: var(--bloom-fs-sm); }
.tl-meta { display: flex; flex-direction: column; gap: 2px; margin-top: 3px; font-size: var(--bloom-fs-xs); color: var(--text-secondary); }
.tl-ops { display: flex; gap: 12px; margin-top: 6px; font-size: var(--bloom-fs-sm); font-weight: 600; color: var(--text-secondary); }
.tl-ops span { cursor: pointer; }
.tl-ops span:active { opacity: 0.5; }
.tl-ops .danger { color: var(--danger); }

/* ── 成交记录 ── */
.deal-list { display: flex; flex-direction: column; gap: 10px; }
.deal-item { display: flex; gap: 10px; background: var(--bloom-canvas); border-radius: var(--bloom-r-3); padding: 11px; }
.deal-tag { flex-shrink: 0; align-self: flex-start; display: inline-flex; align-items: center; gap: 4px; font-size: var(--bloom-fs-xs); font-weight: 700; padding: 4px 9px; border-radius: var(--bloom-r-1); white-space: nowrap; }
.deal-tag .ic { width: 12px; height: 12px; }
.deal-tag.vehicle { background: var(--bloom-sky-soft); color: var(--bloom-sky-ink); }
.deal-tag.plate { background: var(--bloom-lavender-soft); color: var(--bloom-lavender-ink); }
.deal-tag.comprehensive { background: var(--bloom-mint-soft); color: var(--bloom-mint-ink); }
.deal-tag.hk_migration { background: var(--bloom-sun-soft); color: var(--bloom-sun-ink); }
.deal-body { flex: 1; min-width: 0; }
.deal-main { font-size: var(--bloom-fs-md); font-weight: 600; color: var(--text-primary); }
.deal-sub { font-size: var(--bloom-fs-sm); color: var(--text-secondary); margin-top: 2px; word-break: break-all; }
.deal-meta { display: flex; gap: 10px; margin-top: 4px; font-size: var(--bloom-fs-xs); color: var(--text-tertiary); align-items: center; }
.deal-meta .meta-ic { width: 12px; height: 12px; }
.deal-meta span { display: inline-flex; align-items: center; gap: 3px; }
.deal-amount { color: var(--bloom-coral-ink); font-weight: 700; }
.deal-remark { font-size: var(--bloom-fs-sm); color: var(--text-secondary); margin-top: 3px; }
.deal-ops { display: flex; flex-direction: column; gap: 10px; flex-shrink: 0; font-size: var(--bloom-fs-sm); font-weight: 600; color: var(--text-secondary); }
.deal-ops span { cursor: pointer; }
.deal-ops span:active { opacity: 0.5; }
.deal-ops .danger { color: var(--danger); }

/* ── 内联操作表单（面板内就地展开，不弹二级弹层）── */
.inline-form {
  background: var(--bloom-canvas);
  border: 1.5px solid var(--bloom-sky-line);
  border-radius: var(--bloom-r-3);
  padding: 13px 14px;
  margin-bottom: 12px;
  /* 滚动定位时给吸顶头部留出空间，避免表单顶部被遮住 */
  scroll-margin-top: 84px;
}
.if-title {
  display: flex; align-items: center; justify-content: space-between;
  font-size: var(--bloom-fs-md); font-weight: 700; color: var(--text-primary); margin-bottom: 11px;
}
.if-close {
  width: 32px; height: 32px; border: none; background: var(--surface);
  border-radius: var(--bloom-r-2); color: var(--text-secondary); font-size: var(--bloom-fs-sm);
  cursor: pointer; line-height: 1;
}
.if-close:active { opacity: 0.6; }

.df-tabs { display: flex; gap: 4px; background: var(--bloom-canvas-tint); border-radius: var(--bloom-r-3); padding: 4px; margin-bottom: 8px; }
.df-tab { flex: 1; padding: 12px; border: none; background: transparent; border-radius: var(--bloom-r-2); font-size: var(--bloom-fs-md); font-weight: 600; color: var(--text-secondary); cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 5px; font-family: inherit; }
.df-tab .ic { width: 16px; height: 16px; }
.df-tab.active { background: var(--bloom-surface); color: var(--bloom-sky-ink); box-shadow: var(--bloom-shadow-xs); }
.df-tab-hint { font-size: var(--bloom-fs-xs); color: var(--text-tertiary); margin-bottom: 14px; }

.df-field { display: flex; flex-direction: column; gap: 5px; margin-bottom: 10px; }
.df-field:last-child { margin-bottom: 0; }
.df-field > label { font-size: var(--bloom-fs-xs); font-weight: 600; color: var(--text-secondary); }
.df-input {
  width: 100%; padding: 13px 14px; border: 1px solid var(--border-glass); border-radius: var(--bloom-r-3);
  font-size: var(--bloom-fs-md); color: var(--text-primary); font-family: inherit; background: var(--surface); box-sizing: border-box;
}
/* 不再 outline:none —— 键盘聚焦时保留全站统一的焦点环 */
.df-input:focus { border-color: var(--bloom-coral); }

.df-seg { display: flex; gap: 8px; }
.df-seg button {
  flex: 1; padding: 11px; border-radius: var(--bloom-r-2); background: var(--surface); color: var(--text-secondary);
  font-size: var(--bloom-fs-body); font-weight: 600; border: 1px solid var(--border-glass); cursor: pointer; font-family: inherit;
}
.df-seg button.active { background: var(--bloom-sun-soft); color: var(--bloom-sun-ink); border-color: var(--bloom-sun-line); }

.df-btns { display: flex; gap: 10px; margin-top: 6px; }
.df-btns button { flex: 1; padding: 14px; border-radius: var(--bloom-r-3); font-size: var(--bloom-fs-body); font-weight: 600; cursor: pointer; font-family: inherit; }
.btn-primary { background: var(--bloom-ink); color: var(--bloom-canvas); border: none; }
.btn-plain { background: var(--surface); color: var(--text-secondary); border: 1px solid var(--border-glass); }
.btn-submit:disabled, .df-btns button:disabled { opacity: 0.5; }

/* PC：右侧抽屉 —— 保留左侧客户列表的上下文（改列表、对比客户不用反复开关弹窗）。
   宽度 min(620px, 92vw)、贴右通高；头部固定，内容区滚动 */
@media (min-width: 1024px) {
  .cdp-mask { align-items: stretch; justify-content: flex-end; background: rgba(26, 22, 20, .28); }
  .cdp-sheet {
    width: min(620px, 92vw);
    max-height: none;
    height: 100%;
    border-radius: 0;
    border-left: 1px solid var(--bloom-rule);
    padding: 0;
    display: flex;
    flex-direction: column;
    box-shadow: var(--bloom-shadow-lg);
  }
  .cdp-handle { display: none; }

  /* 抽屉自身不滚、内容区滚动，头部静态即可 */
  .cdp-header {
    position: static; top: auto;
    background: transparent; border-bottom: 1px solid var(--border-glass); box-shadow: none;
    padding: 20px 24px 12px; margin-bottom: 0;
    flex-shrink: 0;
  }
  .cdp-header::before { display: none; }
  .cdp-title { font-family: var(--bloom-font-display); font-size: var(--bloom-fs-h3); font-weight: 600; }
  .cdp-loading { padding: 16px 24px 6px; }

  .cdp-body {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    padding: 16px 24px 26px;
  }

  /* 需求卡：中性底 + 珊瑚标题，颜色只出现在标题上 */
  .need-summary { background: var(--bloom-canvas-tint); border-color: var(--bloom-rule); }
  .ns-head { color: var(--bloom-coral-ink); }
  .zone-label { font-family: var(--bloom-font-mono); color: var(--bloom-ink-3); }

  /* 动作卡：网格等分、左对齐、图标方块；颜色只出现在图标块与激活态（对齐原型） */
  .act-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: var(--bloom-sp-3); }
  .act-chip,
  .act-chip.star,
  .act-chip.plain {
    flex: none; align-items: flex-start; justify-content: flex-start; text-align: left;
    padding: var(--bloom-sp-3) var(--bloom-sp-4); gap: 2px;
    border: 1px solid var(--bloom-rule); background: var(--bloom-surface); color: var(--bloom-ink);
  }
  .act-main { flex-direction: column; align-items: flex-start; gap: 0; }
  .act-chip .act-ic {
    width: 28px; height: 28px; margin-bottom: 6px;
    display: grid; place-items: center;
    border-radius: var(--bloom-r-1);
    background: var(--bloom-canvas-tint); color: var(--bloom-ink-2);
  }
  .act-chip.star .act-ic { background: var(--bloom-sun-soft); color: var(--bloom-sun-ink); }
  .act-chip.plain .act-ic { background: var(--bloom-coral-soft); color: var(--bloom-coral-ink); }
  .act-chip .act-t { font-size: var(--bloom-fs-body); color: var(--bloom-ink); }
  .act-chip .act-sub { display: block; text-align: left; color: var(--bloom-ink-3); }
  .act-chip:hover { background: var(--bloom-surface-tinted); border-color: var(--bloom-rule-strong); }
  .act-chip.plain:hover { border-color: var(--danger); color: var(--danger); }
  .act-chip.active,
  .act-chip.star.active { background: var(--bloom-coral-soft); border-color: var(--bloom-coral); color: var(--bloom-ink); }
  .act-chip.active .act-ic { background: var(--bloom-coral); color: var(--bloom-ink-on-accent); }
  .act-chip.active .act-t { color: var(--bloom-ink); }
  .act-chip.active .act-sub { color: var(--bloom-ink-2); opacity: 1; }

  /* 记录 Tab */
  .rt-tab { font-size: var(--bloom-fs-body); }

  /* 内联表单：卡片底保持画布色，与抽屉底拉开层次 */
  .inline-form { border-color: var(--bloom-rule); box-shadow: var(--bloom-shadow-sm); scroll-margin-top: 8px; }
  .df-field { margin-bottom: 10px; }
  .df-btns { margin-top: 2px; }

  .ns-edit:hover { filter: brightness(0.97); }
  .deal-ops span:hover { color: var(--bloom-sky-ink); }
  .deal-ops span.danger:hover { color: var(--danger); }
  .tl-ops span:hover { color: var(--bloom-sky-ink); }
  .tl-ops span.danger:hover { color: var(--danger); }
  .rt-tab:hover { color: var(--bloom-ink); }
  .cdp-star-pill:hover { filter: brightness(0.97); }
  .cdp-star-pill.clickable:hover { filter: brightness(0.97); }
}
</style>
