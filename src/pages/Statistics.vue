<template>
  <div class="stats-page">
    <div class="stats-grid">
    <!-- Bloom Hero：一行式（标题左 · 日期章右） -->
    <section class="bloom-hero stats-hero s12">
      <div class="blob b-blush b-sm" style="top:-60px;right:-40px;width:240px;height:240px;"></div>

      <div class="stats-hero-row">
        <div>
          <div class="stats-hero-eyebrow">{{ statsHeroEyebrow }}</div>
          <h1 class="stats-hero-h1">{{ statsHeroHeadline }}</h1>
          <div class="stats-hero-sub">数据范围：{{ scopeUserName }} · {{ statsHeroPeriod }}</div>
        </div>
        <div class="stats-hero-date">
          <div class="shd-day">{{ heroDateShort }}</div>
          <div class="shd-meta">{{ heroWeekdayText }}<template v-if="heroTodayAdds > 0"> · 今日 +{{ heroTodayAdds }}</template></div>
        </div>
      </div>
    </section>

    <!-- 数据总览：四张 KPI 卡（各占 3 栏） -->
    <div class="card kpi-card kpi-hero s3 tint-blue">
      <div class="bento-head">
        <div class="bento-label-wrap">
          <span class="bento-icon bi-blue"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><ellipse cx="12" cy="5" rx="9" ry="3"/><path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"/><path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"/></svg></span>
          <span class="bento-label">历史客户</span>
        </div>
        <span class="bento-tag">ALL</span>
      </div>
      <div class="bento-value">{{ formatNumber(bigNumbers.history) }}</div>
      <div class="bento-spark-wrap">
        <BaseChart :option="sparkOption" height="36px" />
      </div>
      <div class="bento-trend-row">
        <span class="bento-trend-dot"></span>
        <span class="bento-trend-text">{{ historyTrendText }}</span>
      </div>
    </div>

    <div class="card kpi-card s3 tint-purple">
      <div class="bento-head">
        <div class="bento-label-wrap">
          <span class="bento-icon bi-purple"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg></span>
          <span class="bento-label">上月客户</span>
        </div>
      </div>
      <div class="bento-value">{{ formatNumber(bigNumbers.lastMonth) }}</div>
      <div class="bento-compare-bar">
        <div class="bento-compare-fill last" :style="{ width: compareBars.lastMonth + '%' }"></div>
      </div>
      <div class="bento-trend-text flat">— 持平</div>
    </div>

    <div class="card kpi-card s3 tint-green">
      <div class="bento-head">
        <div class="bento-label-wrap">
          <span class="bento-icon bi-green"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg></span>
          <span class="bento-label">本月客户</span>
        </div>
      </div>
      <div class="bento-value">{{ formatNumber(bigNumbers.month) }}</div>
      <div class="bento-compare-bar">
        <div class="bento-compare-fill current" :style="{ width: compareBars.month + '%' }"></div>
      </div>
      <div class="bento-trend-text" :class="monthTrendDir">{{ monthTrendText }}</div>
    </div>

    <div class="card kpi-card s3 tint-orange">
      <div class="bento-head">
        <div class="bento-label-wrap">
          <span class="bento-icon bi-orange"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></span>
          <span class="bento-label">重点客户</span>
        </div>
      </div>
      <div class="bento-value">{{ formatNumber(bigNumbers.priority) }}</div>
      <div class="bento-dot-grid">
        <span v-for="i in Math.min(bigNumbers.priority, 8)" :key="i" class="bento-dot-cell filled"></span>
        <span v-for="i in Math.max(0, 8 - Math.min(bigNumbers.priority, 8))" :key="'e' + i" class="bento-dot-cell empty"></span>
      </div>
      <div class="bento-trend-text flat">待回访优先</div>
    </div>

    <!-- 月度业绩：当月线索 + 分业务成交逐单（有服务群显示群名，无则显示 日期短码/姓名） -->
    <div class="card perf-card s12">
      <div class="card-header">
        <div class="card-title">
          <span class="title-chip ti-green"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="20" x2="12" y2="10"/><line x1="18" y1="20" x2="18" y2="4"/><line x1="6" y1="20" x2="6" y2="16"/></svg></span>
          月度业绩
        </div>
        <div class="perf-head-right">
          <button class="perf-copy-btn" :disabled="perfLoading" @click="copyPerformanceText" title="生成可直接粘贴的文字版月报">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
            复制文字版
          </button>
          <div class="dt-month">
            <div class="dt-month-btn" @click="shiftPerfMonth(-1)">‹</div>
            <div class="dt-month-text">{{ perfMonthText }}</div>
            <div class="dt-month-btn" :class="{ disabled: perfMonthIsCurrent }" @click="shiftPerfMonth(1)">›</div>
          </div>
        </div>
      </div>

      <div class="perf-overview">
        <div class="perf-kpi">
          <div class="perf-kpi-val">{{ formatNumber(perfLeads) }}</div>
          <div class="perf-kpi-lbl">加线索</div>
        </div>
        <div class="perf-kpi">
          <div class="perf-kpi-val">{{ formatNumber(totalCustomers) }}</div>
          <div class="perf-kpi-lbl">累计客户</div>
        </div>
        <div class="perf-kpi">
          <div class="perf-kpi-val">{{ perfDealCount }}</div>
          <div class="perf-kpi-lbl">成交单数</div>
        </div>
        <div class="perf-kpi">
          <div class="perf-kpi-val">{{ perfCustomerCount }}</div>
          <div class="perf-kpi-lbl">成交客户</div>
        </div>
      </div>

      <div class="perf-loading" v-if="perfLoading">加载中…</div>
      <div v-else class="perf-groups">
        <div class="perf-group" v-for="g in perfGroups" :key="g.key" :class="'pg-' + g.key">
          <div class="perf-group-head">
            <span class="perf-group-name">{{ g.label }}</span>
            <span class="perf-group-count">{{ g.deals.length }} 单</span>
          </div>
          <div v-if="g.deals.length" class="perf-list">
            <div class="perf-row" v-for="d in g.deals" :key="d.id" @click="onDealRowTap(d)">
              <div class="perf-row-main">
                <span class="perf-name" :class="{ 'is-fallback': !hasServiceGroup(d) }">{{ perfDealLabel(d) }}</span>
                <span class="perf-date">{{ perfDealDate(d) }}</span>
              </div>
              <div class="perf-row-sub">
                <span class="perf-desc">{{ dealDesc(d) }}</span>
                <span class="perf-amount" v-if="d.amount !== null && d.amount !== undefined">¥{{ formatAmount(d.amount) }}</span>
              </div>
            </div>
          </div>
          <div v-else class="perf-empty">该月暂无{{ g.label }}成交</div>
        </div>
      </div>
    </div>

    <!-- 客户趋势（8 栏）+ 每日新增（4 栏）同行等高 -->
    <div class="card chart-trend s8 card-trend">
        <div class="card-header">
          <div class="card-title"><span class="title-chip ti-green"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></span>客户趋势</div>
          <div class="trend-pills">
            <div class="pill" :class="{ active: trendDays === 7 }" @click="switchTrendDays(7)">7天</div>
            <div class="pill" :class="{ active: trendDays === 15 }" @click="switchTrendDays(15)">15天</div>
            <div class="pill" :class="{ active: trendDays === 30 }" @click="switchTrendDays(30)">30天</div>
          </div>
        </div>
        <div class="legend">
          <div class="legend-item"><div class="legend-dot current"></div>本期</div>
          <div class="legend-item"><div class="legend-dot previous"></div>上期</div>
          <span class="legend-range">{{ trendRangeOptions[trendDays] }}</span>
        </div>
        <div class="trend-chart-wrap">
          <BaseChart :option="trendOption" height="100%" />
        </div>
        <div class="summary" v-if="trendSummary">
          <div class="summary-item">
            <div class="summary-range">{{ trendSummary.currentRange }}</div>
            <div class="summary-value">{{ trendSummary.currentTotal }}</div>
            <div class="summary-label">本期新增</div>
          </div>
          <div class="summary-item">
            <div class="summary-range">{{ trendSummary.prevRange }}</div>
            <div class="summary-value secondary">{{ trendSummary.prevTotal }}</div>
            <div class="summary-label">上期新增</div>
          </div>
          <div class="summary-item">
            <div class="summary-range">环比对比</div>
            <div class="summary-value" :class="trendSummary.compareDir">{{ trendSummary.compareText }}</div>
            <div class="summary-label">本期 vs 上期</div>
          </div>
        </div>
      </div>

    <!-- 每日新增流水（4 栏，与趋势图同行等高；名单格式同工作台：日期短码/姓名） -->
    <div class="card daily-card s4">
      <div class="card-header">
        <div class="card-title"><span class="title-chip ti-blue"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="8.5" cy="7" r="4"/><line x1="20" y1="8" x2="20" y2="14"/><line x1="23" y1="11" x2="17" y2="11"/></svg></span>每日新增</div>
        <div class="trend-pills">
          <div class="pill" :class="{ active: dailyDays === 7 }" @click="switchDailyDays(7)">7天</div>
          <div class="pill" :class="{ active: dailyDays === 15 }" @click="switchDailyDays(15)">15天</div>
          <div class="pill" :class="{ active: dailyDays === 30 }" @click="switchDailyDays(30)">30天</div>
        </div>
      </div>
      <div class="daily-total">近 {{ dailyDays }} 天共新增 <b>{{ dailyTotal }}</b> 人<template v-if="heroTodayAdds > 0"> · 含今日 {{ heroTodayAdds }} 人</template></div>
      <div v-if="dailyList.length === 0" class="daily-feed-empty">
        <EmptyState icon="clipboard" text="该时段暂无新增" />
      </div>
      <div v-else class="daily-feed">
        <div class="feed-row" v-for="d in dailyList" :key="d.date_full" :class="{ today: d.date_full === todayStr }">
          <div class="feed-date">
            <div class="feed-day">{{ Number(d.date_full.slice(8)) }}</div>
            <div class="feed-wk">{{ weekdayOf(d.date_full) }}</div>
          </div>
          <div class="feed-body">
            <div class="feed-meta">
              <span class="feed-count">{{ d.count }} 人</span>
              <span v-if="d.date_full === todayStr" class="feed-today-tag">今日</span>
            </div>
            <div class="chips">
              <template v-if="expandedDays.has(d.date_full)">
                <span class="name-chip" v-for="c in d.customers" :key="c.id"><b>{{ leadDateShort(c.lead_date) }}/</b>{{ c.customer_name }}</span>
              </template>
              <template v-else>
                <span class="name-chip" v-for="c in d.customers.slice(0, 8)" :key="c.id"><b>{{ leadDateShort(c.lead_date) }}/</b>{{ c.customer_name }}</span>
                <span v-if="d.count > 8" class="name-chip more" @click="expandedDays.add(d.date_full)">+{{ d.count - 8 }} 人</span>
              </template>
            </div>
          </div>
        </div>
      </div>
    </div>

      <!-- 更新日历（紧凑格：悬浮显示当天新增人数） -->
      <div class="card calendar-card s5">
        <div class="card-header">
          <div class="card-title"><span class="title-chip ti-purple"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg></span>更新日历</div>
          <div class="cal-nav">
            <div class="cal-nav-btn" @click="prevMonth">‹</div>
            <div class="cal-month-label">{{ calendarYear }}年{{ calendarMonth }}月</div>
            <div class="cal-nav-btn" :class="{ disabled: isCurrentMonth }" @click="nextMonth">›</div>
          </div>
        </div>
        <div class="cal-grid cal-header">
          <div class="cal-cell-header" v-for="day in calWeekdays" :key="day">{{ day }}</div>
        </div>
        <div class="cal-grid cal-body">
          <div class="cal-cell" v-for="(item, index) in calendarDays" :key="index">
            <div v-if="item !== null" class="cal-day">
              <div class="cal-day-inner" :class="item.status === 'updated' ? 'cal-updated' : item.status === 'missed' ? 'cal-missed' : ''">
                <span class="cal-day-num">{{ item.day }}</span>
                <span v-if="item.status === 'updated' && item.count" class="cal-tip">{{ calendarMonth }}/{{ String(item.day).padStart(2, '0') }} 新增 {{ item.count }} 人</span>
              </div>
            </div>
          </div>
        </div>
        <div class="cal-summary" v-if="calendarData">
          <div class="cal-summary-item">
            <div class="cal-summary-value cal-text-updated">{{ calendarData.updated_count }}</div>
            <div class="cal-summary-label"><svg class="cal-label-icon c-updated" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>已更新天数</div>
          </div>
          <div class="cal-summary-divider"></div>
          <div class="cal-summary-item">
            <div class="cal-summary-value cal-text-missed">{{ calendarData.missed_count }}</div>
            <div class="cal-summary-label"><svg class="cal-label-icon c-missed" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="15" y1="9" x2="9" y2="15"/><line x1="9" y1="9" x2="15" y2="15"/></svg>未更新天数</div>
          </div>
          <div class="cal-summary-divider"></div>
          <div class="cal-summary-item">
            <div class="cal-summary-value cal-text-rate">{{ calendarData.update_rate }}%</div>
            <div class="cal-summary-label"><svg class="cal-label-icon c-rate" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="19" y1="5" x2="5" y2="19"/><circle cx="6.5" cy="6.5" r="2.5"/><circle cx="17.5" cy="17.5" r="2.5"/></svg>更新率</div>
          </div>
        </div>
      </div>

      <!-- 本周重点分析（线索→重点转化 + AI 板块归类） -->
      <div class="card pa-card s7">
        <div class="card-header">
          <div class="card-title"><span class="title-chip ti-orange"><svg viewBox="0 0 24 24" fill="currentColor" stroke="currentColor" stroke-width="1" stroke-linejoin="round"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></span>本周重点分析</div>
          <div class="pa-range" v-if="paData">{{ paShortRange }}</div>
        </div>
        <div class="pa-loading" v-if="paLoading">AI 分析中，请稍候…</div>
        <template v-if="paData">
          <div class="pa-overview">
            <div class="pa-cell"><div class="pa-num">{{ paData.leads }}</div><div class="pa-cap">本周线索</div></div>
            <div class="pa-cell"><div class="pa-num">{{ paData.priority }}</div><div class="pa-cap">标记重点</div></div>
            <div class="pa-cell"><div class="pa-num">{{ paRate }}</div><div class="pa-cap">重点转化率</div></div>
          </div>
          <div class="pa-modules">
            <div class="pa-module" v-for="(m, i) in paData.modules" :key="m.key">
              <div class="pa-module-head">
                <span class="pa-module-name">{{ m.name }}</span>
                <span class="pa-module-count">{{ m.count }} 个</span>
              </div>
              <div class="pa-bar"><div class="pa-bar-fill" :class="'bar-' + i" :style="{ width: paBarWidth(m.count) }"></div></div>
              <div class="pa-names" v-if="m.customers.length">{{ m.customers.map(paDisplayName).join('、') }}</div>
              <div class="pa-names empty" v-else>本周暂无</div>
            </div>
           <div class="pa-module" v-if="paData.others && paData.others.count > 0">
             <div class="pa-module-head">
               <span class="pa-module-name">未归类</span>
                <span class="pa-module-count">{{ paData.others?.count || 0 }} 个</span>
             </div>
              <div class="pa-names">{{ (paData.others?.customers || []).map(paDisplayName).join('、') }}</div>
           </div>
          </div>
        </template>
      </div>

    <!-- 成交统计 -->
    <div class="card deal-stats-card s12">
      <div class="card-header">
        <div class="card-title"><span class="title-chip ti-orange"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg></span>成交统计</div>
      </div>

      <!-- 成交总览 5 格（客户数/单数/车辆/两地牌/综合） -->
      <div class="deal-grid">
        <div class="deal-cell">
          <span class="deal-cell-icon di-blue"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg></span>
          <div class="deal-val">{{ dealStats.customer_count }}</div>
          <div class="deal-lbl">成交客户数</div>
        </div>
        <div class="deal-cell">
          <span class="deal-cell-icon di-green"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4Z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg></span>
          <div class="deal-val">{{ dealStats.total_count }}</div>
          <div class="deal-lbl">成交单数</div>
        </div>
        <div class="deal-cell">
          <span class="deal-cell-icon di-purple"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9-1.8-.5-4.5-1.1-4.5-1.1s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.5 2.8C1.4 12.4 1 13.2 1 14v2c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><circle cx="17" cy="17" r="2"/><path d="M9 17h6"/></svg></span>
          <div class="deal-val">{{ dealStats.vehicle_count }}</div>
          <div class="deal-lbl">车辆</div>
        </div>
        <div class="deal-cell">
          <span class="deal-cell-icon di-orange"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="6" width="20" height="12" rx="2"/><line x1="6" y1="10" x2="10" y2="10"/><line x1="6" y1="14" x2="9" y2="14"/><line x1="14" y1="14" x2="18" y2="14"/></svg></span>
          <div class="deal-val">{{ dealStats.plate_count }}</div>
          <div class="deal-lbl">两地牌</div>
        </div>
        <div class="deal-cell">
          <span class="deal-cell-icon di-green-soft"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><line x1="12" y1="22" x2="12" y2="7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg></span>
          <div class="deal-val">{{ dealStats.comprehensive_count }}</div>
          <div class="deal-lbl">综合</div>
        </div>
        <div class="deal-cell">
          <span class="deal-cell-icon di-sun-soft"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg></span>
          <div class="deal-val">{{ dealStats.hk_migration_count }}</div>
          <div class="deal-lbl">香港移民</div>
        </div>
      </div>

      <template v-if="dealStats.total_count">
        <div class="deal-lower">
          <!-- 左：月度成交单数 + 口岸分布 -->
          <div class="deal-col">
            <div class="deal-section">
              <div class="deal-sub-title">月度成交单数</div>
              <BaseChart :option="dealMonthlyOption" :height="dealChartHeight" />
            </div>
            <div class="deal-section" v-if="dealStats.plate_count && portRows.length">
              <div class="deal-sub-title">口岸分布 <span class="ds-cap">占两地牌</span></div>
              <BaseChart :option="portsOption" height="148px" />
            </div>
          </div>

          <!-- 右：成交结构环形（占总成交）+ 牌照类型分段（占两地牌），口径分层展示 -->
          <div class="deal-col">
            <div class="deal-section">
              <div class="deal-sub-title">成交结构</div>
              <div class="deal-struct">
                <BaseChart :option="typeDonutOption" height="148px" width="148px" />
                <div class="ds-legend">
                  <div class="ds-item"><i class="ds-dot" style="background:#007AFF"></i><span>车辆</span><b>{{ dealStats.vehicle_count }} 单</b><em>{{ pct(dealStats.vehicle_count, dealStats.total_count) }}%</em></div>
                  <div class="ds-item"><i class="ds-dot" style="background:#AF52DE"></i><span>两地牌</span><b>{{ dealStats.plate_count }} 单</b><em>{{ pct(dealStats.plate_count, dealStats.total_count) }}%</em></div>
                  <div class="ds-item"><i class="ds-dot" style="background:#34C759"></i><span>综合</span><b>{{ dealStats.comprehensive_count }} 单</b><em>{{ pct(dealStats.comprehensive_count, dealStats.total_count) }}%</em></div>
                  <div class="ds-item"><i class="ds-dot" style="background:#FF9500"></i><span>香港移民</span><b>{{ dealStats.hk_migration_count }} 单</b><em>{{ pct(dealStats.hk_migration_count, dealStats.total_count) }}%</em></div>
                </div>
              </div>
            </div>
            <div class="deal-section" v-if="dealStats.plate_count && kindRows.length">
              <div class="deal-sub-title">牌照类型 <span class="ds-cap">占两地牌</span></div>
              <div class="ds-seg">
                <div v-for="(k, i) in kindRows" :key="k.name" class="ds-seg-item" :class="'seg-' + i" :style="{ width: k.pct + '%' }">{{ k.name }} {{ k.value }} 单</div>
              </div>
              <div class="ds-seg-legend">
                <span v-for="k in kindRows" :key="k.name">{{ k.name }} {{ fmtPct(k.value / (dealStats.plate_count || 1) * 100) }}%</span>
              </div>
            </div>
          </div>
        </div>
      </template>

      <div v-else>
        <EmptyState icon="banknote" text="暂无成交记录" desc="在客户编辑面板记录成交后，这里展示统计" />
      </div>
    </div>

    <!-- 成交 / 到店明细（月份切换；点行打开编辑面板） -->
    <div class="card detail-card s12">
      <div class="card-header">
        <div class="dt-tabs">
          <div class="dt-tab" :class="{ active: detailTab === 'deal' }" @click="detailTab = 'deal'">成交明细</div>
          <div class="dt-tab" :class="{ active: detailTab === 'visit' }" @click="detailTab = 'visit'">到店明细</div>
        </div>
        <div class="dt-month">
          <div class="dt-month-btn" @click="shiftMonth(-1)">‹</div>
          <div class="dt-month-text">{{ viewMonthText }}</div>
          <div class="dt-month-btn" :class="{ disabled: monthIsCurrent }" @click="shiftMonth(1)">›</div>
        </div>
      </div>

      <!-- 成交明细 -->
      <template v-if="detailTab === 'deal'">
        <div v-if="monthDeals.length === 0">
          <EmptyState icon="car" text="该月暂无成交" />
        </div>
        <div v-else class="dt-list">
          <div class="dt-row" v-for="d in monthDeals" :key="d.id" @click="onDealRowTap(d)">
            <span class="dt-date">{{ d.deal_time?.slice(5) || '—' }}</span>
            <span class="dt-name"><span class="lead" v-if="d.lead_date_short">{{ d.lead_date_short }}/</span>{{ d.customer_name || '—' }}</span>
            <span class="dt-tag" :class="d.deal_type"><svg class="dt-tag-icon" v-if="d.deal_type === 'vehicle'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9-1.8-.5-4.5-1.1-4.5-1.1s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.5 2.8C1.4 12.4 1 13.2 1 14v2c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><circle cx="17" cy="17" r="2"/><path d="M9 17h6"/></svg><svg class="dt-tag-icon" v-else-if="d.deal_type === 'plate'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="6" width="20" height="12" rx="2"/><line x1="6" y1="10" x2="10" y2="10"/><line x1="6" y1="14" x2="9" y2="14"/><line x1="14" y1="14" x2="18" y2="14"/></svg><svg class="dt-tag-icon" v-else-if="d.deal_type === 'comprehensive'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><line x1="12" y1="22" x2="12" y2="7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg><svg class="dt-tag-icon" v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>{{ d.deal_type === 'vehicle' ? '车辆' : d.deal_type === 'plate' ? '两地牌' : d.deal_type === 'comprehensive' ? '综合' : '香港移民' }}</span>
            <span class="dt-desc">{{ dealDesc(d) }}</span>
            <span class="dt-amount" v-if="d.amount !== null && d.amount !== undefined">¥{{ formatAmount(d.amount) }}</span>
          </div>
        </div>
      </template>

      <!-- 到店明细 -->
      <template v-else>
        <div v-if="monthVisits.length === 0">
          <EmptyState icon="map-pin" text="该月暂无到店" />
        </div>
        <div v-else class="dt-list">
          <div class="dt-row" v-for="v in monthVisits" :key="v.id" @click="onVisitRowTap(v)">
            <span class="dt-date">{{ v.visit_time?.slice(5) || '—' }}</span>
            <span class="dt-name"><span class="lead" v-if="v.lead_date_short">{{ v.lead_date_short }}/</span>{{ v.customer_name || '—' }}</span>
            <span class="dt-tag" :class="v.is_deal ? 'ok' : 'no'">{{ v.is_deal ? '✓ 已成交' : '未成交' }}</span>
            <span class="dt-desc">{{ visitDesc(v) }}</span>
          </div>
        </div>
      </template>
    </div>
    </div><!-- /stats-grid -->

    <!-- 客户编辑面板 -->
    <CustomerDetailPanel
      v-model:show="showDetailPanel"
      :customer="activeCustomer"
      @updated="refreshAfterPanelUpdate"
    />

    <div class="toast" v-if="toast.show">{{ toast.message }}</div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import api from '../utils/api'
import { useToast } from '../composables/useToast'
import { useScope } from '../composables/useScope'
import { leadDateShort } from '../utils/constants'
import CustomerDetailPanel from '../components/CustomerDetailPanel.vue'
import BaseChart from '../components/BaseChart.vue'
import EmptyState from '../components/EmptyState.vue'
import { useDevice } from '../composables/useDevice'
import { useTheme } from '../composables/useTheme'

const { toast, showToast } = useToast()
const { scopeUserId, isAdmin, scopeParams, scopeUserName, loadUsers } = useScope()

// ── Bloom Hero 文案 ──
const statsHeroEyebrow = computed(() => {
  const m = new Date().getMonth() + 1
  if (m <= 3)  return 'Q1 · WINTER'
  if (m <= 6)  return 'Q2 · SPRING'
  if (m <= 9)  return 'Q3 · SUMMER'
  return 'Q4 · AUTUMN'
})
const statsHeroHeadline = computed(() => '数据会说话。')
const statsHeroPeriod = computed(() => {
  const d = new Date()
  return `${d.getFullYear()} 年 ${d.getMonth() + 1} 月`
})
const { isDesktop: isPC } = useDevice()
const { isDark } = useTheme()

// ── 数据总览 ────────────────────────────────────────────
const bigNumbers = ref({ history: 0, lastMonth: 0, month: 0, priority: 0 })
const compareBars = ref({ lastMonth: 0, month: 0 })
const monthTrendText = ref('—')
const monthTrendDir = ref('flat')
const historyTrendText = ref('累计增长中')
// 累计客户总数（范围口径）：月度业绩卡片复用，避免重复请求 /stats
const totalCustomers = ref(0)

function formatNumber(n) {
  if (n === null || n === undefined || Number.isNaN(n)) return '0'
  return Number(n).toLocaleString('en-US')
}
function formatAmount(n) { return Number(n).toLocaleString() }

// ── 趋势 ────────────────────────────────────────────────
const trendDays = ref(7)
const trendDates = ref([])
const trendCounts = ref([])
const trendPrevCounts = ref([])
const trendPrevDates = ref([])
const trendSummary = ref(null)

// "MM-DD" → "MM/DD"；区间显示为首尾日期，如 08/12 ~ 09/10
function fmtRange(arr) {
  if (!Array.isArray(arr) || arr.length === 0) return '—'
  const f = (d) => String(d).replace('-', '/')
  return `${f(arr[0])} ~ ${f(arr[arr.length - 1])}`
}

// 三个周期档位各自的日期区间（与后端口径一致：截止昨天），供切换按钮即时显示
const trendRangeOptions = computed(() => {
  const fmt = (d) => `${String(d.getMonth() + 1).padStart(2, '0')}/${String(d.getDate()).padStart(2, '0')}`
  const out = {}
  for (const n of [7, 15, 30]) {
    const end = new Date(); end.setHours(0, 0, 0, 0); end.setDate(end.getDate() - 1)
    const start = new Date(end); start.setDate(start.getDate() - (n - 1))
    out[n] = `${fmt(start)} ~ ${fmt(end)}`
  }
  return out
})

const dealChartHeight = computed(() => (isPC.value ? '150px' : '120px'))

// 三张图共用的悬浮提示样式：PC 悬停 / 移动端点按都会显示数值（随夜间模式换肤）
const tooltipStyle = computed(() => ({
  trigger: 'axis',
  confine: true,
  backgroundColor: isDark.value ? 'rgba(44, 44, 48, 0.98)' : 'rgba(255,255,255,0.98)',
  borderColor: isDark.value ? 'rgba(255,255,255,0.08)' : 'rgba(0,0,0,0.06)',
  borderRadius: 10,
  padding: [8, 12],
  textStyle: { color: isDark.value ? '#F2F2F7' : '#1D1D1F', fontSize: 12 },
  extraCssText: 'box-shadow: 0 4px 16px rgba(0,0,0,0.10);',
}))
// 图表坐标轴/标题的随主题色
const axisLabelColor = computed(() => (isDark.value ? '#A6A6AD' : '#8E8E93'))
const axisLineColor = computed(() => (isDark.value ? 'rgba(255,255,255,0.14)' : 'rgba(0,0,0,0.08)'))
const splitLineColor = computed(() => (isDark.value ? 'rgba(255,255,255,0.08)' : 'rgba(0,0,0,0.05)'))
const chartTitleColor = computed(() => (isDark.value ? '#F2F2F7' : '#1D1D1F'))

// axis 触发的悬浮提示：首行显示完整日期（x 轴只展示 MM-DD，悬浮时补全），其后每系列一行数值
function axisTooltip(dates, unit) {
  return {
    ...tooltipStyle.value,
    formatter: (params) => {
      const arr = Array.isArray(params) ? params : [params]
      const first = arr[0] || {}
      const date = (dates && dates[first.dataIndex]) || first.axisValue || ''
      const rows = arr.map((p) => `${p.marker}${p.seriesName ? p.seriesName + '：' : ''}${p.value ?? 0} ${unit}`)
      return `${date}<br/>${rows.join('<br/>')}`
    },
  }
}

// 客户趋势：本期/上期双折线（渐变面积 + 辉光线条 + 峰值标记）
const trendOption = computed(() => ({
  grid: { left: 6, right: 12, top: 26, bottom: 2, containLabel: true },
  tooltip: axisTooltip(trendDates.value, '位'),
  animationDuration: 600,
  animationEasing: 'cubicOut',
  xAxis: {
    type: 'category',
    boundaryGap: false,
    data: trendDates.value.map((d) => d.slice(5)),
    axisTick: { show: false },
    axisLine: { lineStyle: { color: axisLineColor.value } },
    axisLabel: { color: axisLabelColor.value, fontSize: 10 },
  },
  yAxis: {
    type: 'value',
    minInterval: 1,
    axisLabel: { color: axisLabelColor.value, fontSize: 10 },
    splitLine: { lineStyle: { color: splitLineColor.value } },
  },
  series: [
    {
      name: '上期',
      type: 'line',
      smooth: true,
      smoothMonotone: 'x',
      data: trendPrevCounts.value,
      showSymbol: false,
      symbol: 'circle',
      symbolSize: 6,
      lineStyle: { width: 2, color: '#C7C7CC', type: 'dashed' },
      itemStyle: { color: '#C7C7CC' },
      areaStyle: { color: 'rgba(199,199,204,0.08)' },
      emphasis: { focus: 'series' },
    },
    {
      name: '本期',
      type: 'line',
      smooth: true,
      smoothMonotone: 'x',
      data: trendCounts.value,
      showSymbol: false,
      symbol: 'circle',
      symbolSize: 7,
      lineStyle: {
        width: 3, color: '#007AFF',
        shadowColor: 'rgba(0,122,255,0.45)', shadowBlur: 10, shadowOffsetY: 4,
      },
      itemStyle: { color: '#007AFF', borderColor: isDark.value ? '#1C1C1E' : '#fff', borderWidth: 2 },
      emphasis: { focus: 'series', scale: 1.6 },
      areaStyle: {
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: 'rgba(0,122,255,0.28)' },
            { offset: 1, color: 'rgba(0,122,255,0)' },
          ],
        },
      },
      markPoint: {
        symbol: 'circle',
        symbolSize: 30,
        itemStyle: {
          color: isDark.value ? 'rgba(0,122,255,0.18)' : 'rgba(0,122,255,0.10)',
          borderColor: '#007AFF', borderWidth: 1.5,
        },
        label: { show: true, color: isDark.value ? '#6EB8FF' : '#007AFF', fontSize: 10, fontWeight: 700 },
        data: [{ type: 'max', name: '峰值' }],
      },
    },
  ],
}))

// 历史客户卡片：最近 7 天新增迷你曲线
const sparkCounts = computed(() => trendCounts.value.slice(-7))
const sparkOption = computed(() => ({
  grid: { left: 2, right: 2, top: 5, bottom: 5 },
  tooltip: axisTooltip(trendDates.value.slice(-7), '位'),
  xAxis: { type: 'category', boundaryGap: false, data: trendDates.value.slice(-7).map((d) => d.slice(5)), show: false },
  yAxis: { type: 'value', show: false },
  series: [
    {
      type: 'line',
      smooth: true,
      data: sparkCounts.value,
      showSymbol: false,
      symbol: 'circle',
      symbolSize: 6,
      lineStyle: { width: 1.5, color: '#007AFF' },
      itemStyle: { color: '#007AFF' },
      areaStyle: {
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: 'rgba(0,122,255,0.18)' },
            { offset: 1, color: 'rgba(0,122,255,0)' },
          ],
        },
      },
    },
  ],
}))

// 月度成交单数柱状图
const dealMonthlyOption = computed(() => ({
  grid: { left: 6, right: 6, top: 22, bottom: 2, containLabel: true },
  tooltip: axisTooltip(dealStats.value.monthly?.months || [], '单'),
  xAxis: {
    type: 'category',
    data: (dealStats.value.monthly?.months || []).map((ym) => ym.slice(5) + '月'),
    axisTick: { show: false },
    axisLine: { lineStyle: { color: axisLineColor.value } },
    axisLabel: { color: axisLabelColor.value, fontSize: 10 },
  },
  yAxis: {
    type: 'value',
    minInterval: 1,
    axisLabel: { color: axisLabelColor.value, fontSize: 10 },
    splitLine: { lineStyle: { color: splitLineColor.value } },
  },
  series: [
    {
      type: 'bar',
      data: dealStats.value.monthly?.counts || [],
      barMaxWidth: 26,
      itemStyle: {
        borderRadius: [6, 6, 2, 2],
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: '#5AC8FA' },
            { offset: 1, color: '#007AFF' },
          ],
        },
      },
      label: { show: true, position: 'top', fontSize: 10, fontWeight: 700, color: '#6E6E73' },
    },
  ],
}))

// ── 成交结构：类型环形图 + 两地牌细分 ────────────────────
// 百分比：整数直接显示，带小数保留一位（避免 62.5% 被抹成整数后合计不为 100%）
function fmtPct(n) { return n % 1 ? n.toFixed(1) : String(Math.round(n)) }

const typeDonutOption = computed(() => ({
  tooltip: { ...tooltipStyle.value, trigger: 'item', formatter: (p) => `${p.name}<br/><b>${p.value} 单</b> · 占总成交 ${p.percent}%` },
  title: {
    text: String(dealStats.value.total_count || 0),
    subtext: '总成交单',
    left: 'center',
    top: '31%',
    textStyle: { fontSize: 28, fontWeight: 700, color: chartTitleColor.value },
    subtextStyle: { fontSize: 11, color: axisLabelColor.value },
  },
  series: [{
    type: 'pie',
    radius: ['58%', '82%'],
    center: ['50%', '50%'],
    label: { show: false },
    labelLine: { show: false },
    itemStyle: { borderColor: isDark.value ? "#1C1C1E" : "#fff", borderWidth: 2, borderRadius: 4 },
    data: [
      { name: '车辆', value: dealStats.value.vehicle_count || 0, itemStyle: { color: '#007AFF' } },
      { name: '两地牌', value: dealStats.value.plate_count || 0, itemStyle: { color: '#AF52DE' } },
      { name: '综合', value: dealStats.value.comprehensive_count || 0, itemStyle: { color: '#34C759' } },
      { name: '香港移民', value: dealStats.value.hk_migration_count || 0, itemStyle: { color: '#FF9500' } },
    ],
  }],
}))

const portRows = computed(() =>
  Object.entries(dealStats.value.by_port || {})
    .map(([name, value]) => ({ name, value }))
    .sort((a, b) => b.value - a.value)
)

const kindRows = computed(() =>
  Object.entries(dealStats.value.by_plate_kind || {})
    .map(([name, value]) => ({ name, value, pct: pct(value, dealStats.value.plate_count) }))
)

const portsOption = computed(() => ({
  grid: { left: 4, right: 4, top: 8, bottom: 4, containLabel: true },
  tooltip: {
    ...tooltipStyle.value,
    trigger: 'axis',
    axisPointer: { type: 'shadow', shadowStyle: { color: isDark.value ? 'rgba(255,255,255,0.06)' : 'rgba(0,0,0,0.04)' } },
    formatter: (ps) => {
      const p = ps[0]
      return `${p.name}<br/><b>${p.value} 单</b> · 占两地牌 ${fmtPct(p.value / (dealStats.value.plate_count || 1) * 100)}%`
    },
  },
  // x 轴以两地牌总数为满刻度：条形长度即「占两地牌」的比例，与文案口径一致
  xAxis: { type: 'value', max: dealStats.value.plate_count || 1, show: false },
  yAxis: {
    type: 'category',
    inverse: true,
    data: portRows.value.map((p) => p.name),
    axisLine: { show: false },
    axisTick: { show: false },
    axisLabel: { color: axisLabelColor.value, fontSize: 12, fontWeight: 600 },
  },
  series: [{
    type: 'bar',
    barWidth: 12,
    data: portRows.value.map((p) => p.value),
    itemStyle: {
      borderRadius: [0, 6, 6, 0],
      color: { type: 'linear', x: 0, y: 0, x2: 1, y2: 0, colorStops: [{ offset: 0, color: '#5AC8FA' }, { offset: 1, color: '#007AFF' }] },
    },
    label: {
      show: true,
      position: 'right',
      formatter: (p) => `${p.value}单 · ${fmtPct(p.value / (dealStats.value.plate_count || 1) * 100)}%`,
      color: '#6E6E73',
      fontSize: 11,
      fontWeight: 600,
    },
  }],
}))

// ── 更新日历 ────────────────────────────────────────────
const calWeekdays = ['日', '一', '二', '三', '四', '五', '六']
const calendarYear = ref(new Date().getFullYear())
const calendarMonth = ref(new Date().getMonth() + 1)
const calendarDays = ref([])
const calendarData = ref(null)
const isCurrentMonth = computed(() =>
  calendarYear.value === new Date().getFullYear() && calendarMonth.value === new Date().getMonth() + 1
)

// ── 成交统计 ────────────────────────────────────────────
const dealStats = ref({
  total_count: 0, customer_count: 0, vehicle_count: 0, plate_count: 0, comprehensive_count: 0, hk_migration_count: 0, month_count: 0,
  monthly: { months: [], counts: [] }, by_port: {}, by_plate_kind: {}, recent: [],
})
function pct(part, total) { return total > 0 ? Math.round((part / total) * 100) : 0 }
function dealDesc(d) {
  if (d.deal_type === 'vehicle') return d.vehicle_desc || d.vin || '车辆'
  if (d.deal_type === 'comprehensive') return d.vehicle_desc || '综合业务'
  if (d.deal_type === 'hk_migration') return d.vehicle_desc || '香港移民服务'
  return [d.port, d.plate_kind, d.plate_number].filter(Boolean).join(' · ')
}
function visitDesc(v) {
  if (v.is_deal) {
    if (v.deal_type === 'vehicle') return v.vehicle_desc ? `成交 · ${v.vehicle_desc}` : '成交 · 车辆'
    if (v.deal_type === 'comprehensive') return v.vehicle_desc ? `成交 · ${v.vehicle_desc}` : '成交 · 综合业务'
    if (v.deal_type === 'hk_migration') return v.vehicle_desc ? `成交 · ${v.vehicle_desc}` : '成交 · 香港移民'
    const p = [v.port, v.plate_kind].filter(Boolean).join(' ')
    return `成交 · ${p || '两地牌'}`
  }
  return v.needs || '（未填写需求）'
}

// ── 成交/到店明细（月份切换）────────────────────────────
const detailTab = ref('deal') // 'deal' | 'visit'
const viewMonth = ref(currentYM())
const monthDeals = ref([])
const monthVisits = ref([])

function currentYM() {
  const d = new Date()
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`
}
// 不允许切到未来月份（>= 当前月即禁用右箭头）
const monthIsCurrent = computed(() => viewMonth.value >= currentYM())
const viewMonthText = computed(() => {
  const [y, m] = viewMonth.value.split('-').map(Number)
  return m === new Date().getMonth() + 1 && y === new Date().getFullYear() ? `${y}年${m}月（本月）` : `${y}年${m}月`
})

function shiftMonth(delta) {
  const [y, m] = viewMonth.value.split('-').map(Number)
  const d = new Date(y, m - 1 + delta, 1)
  viewMonth.value = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`
  loadMonthData()
}

async function loadMonthData() {
  try {
    const params = scopeParams({ month: viewMonth.value })
    const [dealsRes, visitsRes] = await Promise.all([
      api.get('/customers/deal-list', { params }),
      api.get('/customers/visit-list', { params }),
    ])
    monthDeals.value = (Array.isArray(dealsRes) ? dealsRes : []).map((d) => ({
      ...d,
      lead_date_short: leadDateShort(d.lead_date),
    }))
    monthVisits.value = (Array.isArray(visitsRes) ? visitsRes : []).map((v) => ({
      ...v,
      lead_date_short: leadDateShort(v.lead_date),
    }))
  } catch (e) {
    showToast(e.message || '加载明细失败')
  }
}

// ── 月度业绩（默认上月，可左右切换）─────────────────────
// 线索数按 lead_date 汇总（与日历/趋势同口径）；成交按 deal_time 取当月明细。
// 每单优先展示服务群名称，未填群名时降级为「日期短码/客户姓名」（如 1106/jack）。
function ymString(d) {
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`
}
function previousYM() {
  const d = new Date()
  return ymString(new Date(d.getFullYear(), d.getMonth() - 1, 1))
}
const perfMonth = ref(previousYM())
const perfLeads = ref(0)
const perfDeals = ref([])
const perfLoading = ref(false)
let perfSeq = 0

const perfMonthIsCurrent = computed(() => perfMonth.value >= currentYM())
const perfMonthText = computed(() => {
  const [y, m] = perfMonth.value.split('-').map(Number)
  let suffix = ''
  if (perfMonth.value === currentYM()) suffix = '（本月）'
  else if (perfMonth.value === previousYM()) suffix = '（上月）'
  return `${y}年${m}月${suffix}`
})

const PERF_GROUPS = [
  { key: 'plate', label: '两地牌' },
  { key: 'vehicle', label: '车辆' },
  { key: 'comprehensive', label: '综合' },
  { key: 'hk_migration', label: '香港移民' },
]
const perfGroups = computed(() =>
  PERF_GROUPS.map((g) => ({ ...g, deals: perfDeals.value.filter((d) => d.deal_type === g.key) }))
)
const perfDealCount = computed(() => perfDeals.value.length)
const perfCustomerCount = computed(() => new Set(perfDeals.value.map((d) => d.customer_id)).size)

function hasServiceGroup(d) {
  return !!(d.service_group && String(d.service_group).trim())
}
function perfDealLabel(d) {
  if (hasServiceGroup(d)) return String(d.service_group).trim()
  const lead = leadDateShort(d.lead_date)
  return lead ? `${lead}/${d.customer_name || ''}` : (d.customer_name || '未命名客户')
}
function perfDealDate(d) {
  return d.deal_time ? String(d.deal_time).slice(5).replace('-', '/') : ''
}

function shiftPerfMonth(delta) {
  if (delta > 0 && perfMonthIsCurrent.value) return // 不允许切到未来月份
  const [y, m] = perfMonth.value.split('-').map(Number)
  const d = new Date(y, m - 1 + delta, 1)
  perfMonth.value = ymString(d)
  loadPerformance()
}

async function loadPerformance() {
  const seq = ++perfSeq
  const [year, month] = perfMonth.value.split('-').map(Number)
  perfLoading.value = true
  try {
    const [calRes, dealsRes] = await Promise.all([
      api.get('/customers/calendar', { params: scopeParams({ year, month }) }),
      api.get('/customers/deal-list', { params: scopeParams({ month: perfMonth.value }) }),
    ])
    if (seq !== perfSeq) return
    perfLeads.value = (calRes.days || []).reduce((sum, d) => sum + (d.count || 0), 0)
    perfDeals.value = (Array.isArray(dealsRes) ? dealsRes : []).map((d) => ({
      ...d,
      lead_date_short: leadDateShort(d.lead_date),
    }))
  } catch (e) {
    if (seq === perfSeq) showToast(e.message || '加载月度业绩失败')
  } finally {
    if (seq === perfSeq) perfLoading.value = false
  }
}

// ── 文字版月报（直接复制到微信）─────────────────────────
// 格式：2026年11月： / 加线索：489（截止20261202总数6340） / 成交高才*2：...
// 每单：优先输出服务群名称；没有群名才回退到 日期短码+姓名+空格+业务内容
const PERF_TEXT_GROUPS = [
  { key: 'hk_migration', label: '成交高才' },
  { key: 'vehicle', label: '成交车辆' },
  { key: 'plate', label: '成交两地牌' },
  { key: 'comprehensive', label: '成交综合' },
]

function perfTextDetail(d) {
  if (d.deal_type === 'plate') {
    return [d.port, d.plate_kind, d.plate_number].filter(Boolean).join('')
  }
  if (d.deal_type === 'vehicle') {
    return d.vehicle_desc || d.vin || d.remark || ''
  }
  return d.vehicle_desc || d.remark || ''
}

function perfTextLine(d) {
  // 成交归属以服务群为准：有群名直接输出群名，不再自行拼接
  if (hasServiceGroup(d)) return String(d.service_group).trim()
  // 没有群名才回退到「日期短码 + 姓名 + 空格 + 业务内容」
  const lead = leadDateShort(d.lead_date)
  const name = d.customer_name || ''
  const detail = perfTextDetail(d)
  const head = `${lead}${name}`
  return detail ? `${head} ${detail}` : head
}

function todayCompact() {
  const d = new Date()
  const pad = (n) => String(n).padStart(2, '0')
  return `${d.getFullYear()}${pad(d.getMonth() + 1)}${pad(d.getDate())}`
}

function buildPerformanceText() {
  const [y, m] = perfMonth.value.split('-').map(Number)
  const lines = [
    `${y}年${m}月：`,
    `加线索：${perfLeads.value}（截止${todayCompact()}总数${totalCustomers.value}）`,
  ]
  for (const g of PERF_TEXT_GROUPS) {
    const deals = perfDeals.value
      .filter((d) => d.deal_type === g.key)
      // 月报按成交时间正序（早 → 晚），与手工月报习惯一致
      .sort((a, b) => {
        const at = a.deal_time || '9999-12-31'
        const bt = b.deal_time || '9999-12-31'
        return String(at).localeCompare(String(bt)) || String(a.created_at || '').localeCompare(String(b.created_at || ''))
      })
    if (!deals.length) continue
    lines.push(`${g.label}*${deals.length}：`)
    for (const d of deals) lines.push(perfTextLine(d))
  }
  return lines.join('\n')
}

async function copyPerformanceText() {
  if (perfLoading.value) return
  const text = buildPerformanceText()
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text)
    } else {
      const ta = document.createElement('textarea')
      ta.value = text
      ta.style.position = 'fixed'
      ta.style.opacity = '0'
      document.body.appendChild(ta)
      ta.select()
      document.execCommand('copy')
      document.body.removeChild(ta)
    }
    showToast('文字版已复制，可直接粘贴')
  } catch (_) {
    showToast('复制失败，请手动选取')
  }
}

// ── 编辑面板（明细行点击打开；is_priority 按业务规则推定，面板内列表为准）──
const showDetailPanel = ref(false)
const activeCustomer = ref({})

function tryOpenPanel(c) {
  if (isAdmin.value) {
    showToast('管理员仅查看，不可编辑')
    return
  }
  activeCustomer.value = c
  showDetailPanel.value = true
}

function onDealRowTap(d) {
  // 成交后自动移出重点 → is_priority 推定为 false
  tryOpenPanel({
    id: d.customer_id,
    customer_name: d.customer_name,
    lead_date: d.lead_date,
    lead_date_short: d.lead_date_short,
    is_priority: false,
    last_visit_at: d.deal_time || null,
  })
}

function onVisitRowTap(v) {
  // 到店登记自动标重点 → is_priority 推定为 true
  tryOpenPanel({
    id: v.customer_id,
    customer_name: v.customer_name,
    lead_date: v.lead_date,
    lead_date_short: v.lead_date_short,
    is_priority: true,
    last_visit_at: v.visit_time || null,
  })
}

// ── 数据加载 ────────────────────────────────────────────
async function loadAll() {
  await Promise.all([loadStats(), loadTrend(), loadDealStats(), loadCalendar(), loadMonthData(), loadDailyAdditions(), loadPerformance()])
}

async function loadStats() {
  try {
    const res = await api.get('/customers/stats', { params: scopeParams() })
    const totalCount = res.total_count || 0
    const lastMonthTotal = res.last_month_total || 0
    const lastMonthCount = res.last_month_count || 0
    const monthCount = res.month_count || 0
    const priorityCount = res.priority_count || 0

    const lastMonthBar = totalCount > 0 ? Math.min(100, (lastMonthTotal / totalCount) * 100) : 0
    const monthBar = totalCount > 0 ? Math.min(100, (monthCount / totalCount) * 100) : 0

    let mTrendText = '— 持平', mTrendDir = 'flat'
    if (lastMonthCount > 0) {
      const diff = monthCount - lastMonthCount
      if (diff > 0) { mTrendText = `↑ 多 ${diff} 位`; mTrendDir = 'up' }
      else if (diff < 0) { mTrendText = `↓ 少 ${Math.abs(diff)} 位`; mTrendDir = 'down' }
    } else if (monthCount > 0) {
      mTrendText = '↑ 新增'
      mTrendDir = 'up'
    }

    const historyText = lastMonthTotal > 0
      ? `累计 ${formatNumber(totalCount)}，上月 ${formatNumber(lastMonthTotal)}`
      : `累计 ${formatNumber(totalCount)}`

    compareBars.value = { lastMonth: Math.round(lastMonthBar), month: Math.round(monthBar) }
    monthTrendText.value = mTrendText
    monthTrendDir.value = mTrendDir
    historyTrendText.value = historyText
    totalCustomers.value = totalCount

    animateBigNumbers({ history: totalCount, lastMonth: lastMonthTotal, month: monthCount, priority: priorityCount })
  } catch (e) {
    showToast(e.message || '加载统计失败')
  }
}

let bigNumberAnimTimer = null

function animateBigNumbers(target) {
  if (bigNumberAnimTimer) clearTimeout(bigNumberAnimTimer)
  const steps = 25
  let step = 0
  const start = { ...bigNumbers.value }

  const tick = () => {
    step++
    const progress = Math.min(step / steps, 1)
    const ease = 1 - Math.pow(1 - progress, 3)   // easeOutCubic
    bigNumbers.value = {
      history: Math.round(start.history + (target.history - start.history) * ease),
      lastMonth: Math.round(start.lastMonth + (target.lastMonth - start.lastMonth) * ease),
      month: Math.round(start.month + (target.month - start.month) * ease),
      priority: Math.round(start.priority + (target.priority - start.priority) * ease),
    }
    if (step < steps) bigNumberAnimTimer = setTimeout(tick, 32)
  }
  tick()
}

async function loadTrend() {
  try {
    const res = await api.get('/customers/trend', { params: scopeParams({ days: trendDays.value }) })
    const counts = Array.isArray(res.counts) ? res.counts : []
    const prevCounts = Array.isArray(res.prev_counts) ? res.prev_counts : []
    const dates = Array.isArray(res.dates) ? res.dates : []

    const currentTotal = counts.reduce((a, b) => a + b, 0)
    const prevTotal = prevCounts.reduce((a, b) => a + b, 0)
    let compareDir = 'up', compareText = '—'
    if (prevTotal > 0) {
      const p = Math.round(((currentTotal - prevTotal) / prevTotal) * 100)
      compareDir = p >= 0 ? 'up' : 'down'
      compareText = `${p >= 0 ? '↑' : '↓'} ${Math.abs(p)}%`
    } else {
      compareText = currentTotal > 0 ? '↑新增' : '—'
    }

    trendDates.value = dates
    trendCounts.value = counts
    trendPrevCounts.value = prevCounts
    trendPrevDates.value = Array.isArray(res.prev_dates) ? res.prev_dates : []
    trendSummary.value = {
      currentTotal,
      prevTotal,
      compareDir,
      compareText,
      currentRange: fmtRange(dates),
      prevRange: fmtRange(trendPrevDates.value),
    }
  } catch (e) {
    showToast(e.message || '加载趋势失败')
  }
}

function switchTrendDays(days) {
  trendDays.value = days
  loadTrend()
}

// ── 每日新增 ────────────────────────────────────────────
const dailyDays = ref(7)
const dailyList = ref([]) // [{ date, date_full, count, customers }]
const dailyTotal = ref(0)

// 今日（YYYY-MM-DD，本地时区）：流水「今日」标记 / Hero 日期章共用
const todayStr = computed(() => {
  const d = new Date()
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`
})
const WEEKDAYS = ['日', '一', '二', '三', '四', '五', '六']
function weekdayOf(dateFull) {
  const d = new Date(dateFull + 'T00:00:00')
  return Number.isNaN(d.getTime()) ? '' : `周${WEEKDAYS[d.getDay()]}`
}
const heroDateShort = computed(() => todayStr.value.slice(5).replace('-', '/'))
const heroWeekdayText = computed(() => weekdayOf(todayStr.value))
const heroTodayAdds = computed(() => {
  const t = dailyList.value.find((x) => x.date_full === todayStr.value)
  return t ? t.count : 0
})
// 单日超过 8 人默认折叠，点「+N 人」展开
const expandedDays = ref(new Set())

async function loadDailyAdditions() {
  try {
    const res = await api.get('/customers/daily-additions', { params: scopeParams({ days: dailyDays.value }) })
    dailyList.value = Array.isArray(res.items) ? res.items : []
    dailyTotal.value = res.total || 0
  } catch (e) {
    showToast(e.message || '加载每日新增失败')
  }
}

function switchDailyDays(days) {
  dailyDays.value = days
  loadDailyAdditions()
}

// ── 更新日历 ────────────────────────────────────────────
function prevMonth() {
  let year = calendarYear.value
  let month = calendarMonth.value - 1
  if (month < 1) { month = 12; year-- }
  loadCalendar(year, month)
}

function nextMonth() {
  const today = new Date()
  if (calendarYear.value > today.getFullYear() ||
      (calendarYear.value === today.getFullYear() && calendarMonth.value >= today.getMonth() + 1)) {
    return
  }
  let year = calendarYear.value
  let month = calendarMonth.value + 1
  if (month > 12) { month = 1; year++ }
  loadCalendar(year, month)
}

async function loadCalendar(year, month) {
  try {
    const params = scopeParams()
    if (year && month) { params.year = year; params.month = month }
    const res = await api.get('/customers/calendar', { params })

    const firstDay = new Date(res.year, res.month - 1, 1).getDay()
    const days = Array.isArray(res.days) ? res.days : []
    const gridDays = []
    for (let i = 0; i < firstDay; i++) gridDays.push(null)
    for (const d of days) gridDays.push(d)

    calendarYear.value = res.year
    calendarMonth.value = res.month
    calendarDays.value = gridDays
    calendarData.value = {
      updated_count: res.updated_count,
      missed_count: res.missed_count,
      update_rate: res.update_rate,
    }
  } catch (e) {
    showToast(e.message || '加载日历失败')
  }
}

// ── 成交统计 ────────────────────────────────────────────
async function loadDealStats() {
  try {
    dealStats.value = await api.get('/customers/deal-stats', { params: scopeParams() })
  } catch (e) {
    showToast(e.message || '加载成交统计失败')
  }
}

// 面板内数据变更后刷新统计与明细
function refreshAfterPanelUpdate() {
  loadStats()
  loadDealStats()
  loadMonthData()
  loadPerformance()
}

// ── 生命周期 ────────────────────────────────────────────
watch(scopeUserId, () => loadAll())

// ── 本周重点分析（线索→重点转化 + AI 板块归类）──────────
const paData = ref(null)
const paLoading = ref(false)
const paShortRange = computed(() => {
  if (!paData.value) return ''
  const f = (s) => String(s).slice(5).replace('-', '/')
  return `${f(paData.value.start)} ~ ${f(paData.value.end)}`
})
const paRate = computed(() => {
  const d = paData.value
  if (!d || !d.leads) return '—'
  return Math.round((d.priority / d.leads) * 100) + '%'
})
// 名单显示「日期短码/姓名」（如 60908/郑泽坚），与工作台列表口径一致
function paDisplayName(c) {
  const lead = c?.lead_date ? leadDateShort(c.lead_date) : ''
  return lead ? `${lead}/${c.name}` : (c?.name || '')
}
function paBarWidth(count) {
  const d = paData.value
  if (!d || !Array.isArray(d.modules) || d.modules.length === 0) return '0%'
  const max = Math.max(1, ...d.modules.map((m) => Number(m?.count) || 0))
  return Math.round((count / max) * 100) + '%'
}
async function loadPriorityAnalysis() {
  paLoading.value = true
  try {
    paData.value = await api.get('/customers/priority-analysis', { params: scopeParams({ days: 7 }) })
  } catch (e) {
    showToast(e.message || '重点分析加载失败')
  } finally {
    paLoading.value = false
  }
}

onMounted(() => {

  loadAll()
  loadPriorityAnalysis()
  if (isAdmin.value) loadUsers()
})

onUnmounted(() => {

  if (bigNumberAnimTimer) clearTimeout(bigNumberAnimTimer)
})
</script>

<style scoped>
.stats-page {
  padding: 18px 14px calc(80px + env(safe-area-inset-bottom));
  min-height: 100vh;
  background: var(--bloom-canvas);
}

/* ── 12 栏显式网格：每张卡声明栏位，杜绝自动流空洞 ── */
.stats-grid { display: grid; grid-template-columns: repeat(12, minmax(0, 1fr)); gap: 13px; }
.s3 { grid-column: span 3; } .s4 { grid-column: span 4; }
.s5 { grid-column: span 5; } .s7 { grid-column: span 7; }
.s8 { grid-column: span 8; } .s12 { grid-column: span 12; }

/* 趋势 + 每日新增同行等高：PC 固定行高，趋势图吃满剩余空间，流水内部滚动 */
.card-trend { display: flex; flex-direction: column; }
.trend-chart-wrap { flex: 1; min-height: 150px; }
.daily-card { display: flex; flex-direction: column; }
.daily-feed { flex: 1; min-height: 0; overflow-y: auto; }

@media (max-width: 1279px) {
  .stats-grid .s8 { grid-column: span 12; }
  .stats-grid .s4 { grid-column: span 6; }
  .stats-grid .s5 { grid-column: span 6; }
  .stats-grid .s7 { grid-column: span 12; }
  .stats-grid .s3 { grid-column: span 6; }
}
@media (max-width: 1023px) {
  .stats-grid > * { grid-column: 1 / -1; }
  .stats-grid .kpi-card { grid-column: span 6; }
  .stats-grid .kpi-hero { grid-column: 1 / -1; }
  .daily-feed { max-height: 420px; }
  .deal-lower { grid-template-columns: 1fr; }
}
@media (min-width: 1280px) {
  .card-trend, .daily-card { height: 600px; }
}
@media (min-width: 1024px) and (max-width: 1279px) {
  .daily-card { height: 540px; }
}

.stats-hero { position: relative; padding: 20px 24px 18px; border-radius: 20px; overflow: hidden; border: 1px solid var(--bloom-rule); }
.stats-hero-row { position: relative; z-index: 2; display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; }
.stats-hero-eyebrow {
  font-family: "JetBrains Mono", ui-monospace, monospace;
  font-size: 10.5px; font-weight: 700; letter-spacing: 0.14em;
  color: var(--bloom-coral); margin-bottom: 8px;
}
.stats-hero-h1 {
  font-family: "Noto Serif SC", Georgia, serif;
  font-size: 26px; font-weight: 600; letter-spacing: -0.005em;
  color: var(--bloom-ink); line-height: 1.25;
  text-wrap: balance;
}
.stats-hero-sub { margin-top: 8px; font-size: 12.5px; color: var(--bloom-ink-2); }
/* 右侧日期章：MM/DD 大字 + 周几/今日新增 */
.stats-hero-row { align-items: center; }
.stats-hero-date { flex-shrink: 0; text-align: right; font-family: "Noto Serif SC", Georgia, serif; }
.stats-hero-date .shd-day { font-size: 34px; font-weight: 900; line-height: 1; color: var(--bloom-ink); letter-spacing: -0.01em; }
.stats-hero-date .shd-meta { font-size: 10px; font-weight: 700; letter-spacing: 0.12em; color: var(--bloom-ink-3); margin-top: 6px; text-transform: uppercase; }
@media (min-width: 1024px) { .stats-hero-h1 { font-size: 30px; } }

.card {
  background: var(--bloom-surface);
  border: 1px solid var(--border-glass);
  border-radius: 16px;
  padding: 16px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
}
.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 14px;
}
.card-title {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 15px;
  font-weight: 700;
  color: var(--text-primary);
}
.title-chip {
  width: 26px; height: 26px; border-radius: 8px;
  display: inline-flex; align-items: center; justify-content: center;
  background: rgba(0, 122, 255, 0.12); color: var(--primary);
  flex-shrink: 0;
}
.title-chip svg { width: 15px; height: 15px; }
.title-chip.ti-blue   { background: var(--bloom-coral-soft);    color: var(--bloom-coral-ink); }
.title-chip.ti-green  { background: var(--bloom-mint-soft);     color: var(--bloom-mint-ink); }
.title-chip.ti-purple { background: var(--bloom-lavender-soft); color: var(--bloom-lavender-ink); }
.title-chip.ti-orange { background: var(--bloom-sun-soft);      color: var(--bloom-sun-ink); }

/* ── 本周重点分析 ── */
.pa-range { font-size: 12px; font-weight: 600; color: var(--text-tertiary); }
.pa-loading { font-size: 13px; color: var(--text-secondary); padding: 6px 0 2px; }
.pa-overview { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 12px; }
.pa-cell { background: var(--bg-primary); border-radius: 10px; padding: 10px 12px; text-align: center; }
.pa-num { font-size: 18px; font-weight: 700; color: var(--text-primary); }
.pa-cap { font-size: 10px; color: var(--text-tertiary); margin-top: 2px; font-weight: 600; }
.pa-modules { display: grid; gap: 12px; }
.pa-module-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 5px; }
.pa-module-name { font-size: 13px; font-weight: 700; color: var(--text-primary); }
.pa-module-count { font-size: 12px; font-weight: 700; color: var(--primary); }
.pa-bar { height: 8px; border-radius: 4px; background: var(--bg-primary); overflow: hidden; }
.pa-bar-fill { height: 100%; border-radius: 4px; background: linear-gradient(90deg, #5AC8FA, #007AFF); transition: width 0.5s ease; }
.pa-bar-fill.bar-1 { background: linear-gradient(90deg, #B8A7F8, #AF52DE); }
.pa-bar-fill.bar-2 { background: linear-gradient(90deg, #FFD488, #FF9F0A); }
.pa-names { margin-top: 5px; font-size: 11.5px; color: var(--text-secondary); line-height: 1.5; }
.pa-names.empty { color: var(--text-tertiary); }
.title-chip.ti-orange { background: var(--orange-light); color: var(--warning); }

/* ── KPI 卡（原 Bento 矩阵拆为独立卡片，等高拉伸） ── */
.kpi-card {
  display: flex;
  flex-direction: column;
}
/* 每张指标卡一个专属色的角落光晕，低透明度不抢数据 */
.tint-blue { background: radial-gradient(110px 90px at top right, var(--bloom-coral-soft), transparent 70%), var(--bloom-surface); }
.tint-purple { background: radial-gradient(110px 90px at top right, var(--bloom-lavender-soft), transparent 70%), var(--bloom-surface); }
.tint-green { background: radial-gradient(110px 90px at top right, var(--bloom-mint-soft), transparent 70%), var(--bloom-surface); }
.tint-orange { background: radial-gradient(110px 90px at top right, var(--bloom-sun-soft), transparent 70%), var(--bloom-surface); }
/* 夜间：角落光晕提亮，深色卡片上仍可感知 */
:root.dark .tint-blue { background: radial-gradient(110px 90px at top right, var(--bloom-coral-soft), transparent 70%), var(--bloom-surface); }
:root.dark .tint-purple { background: radial-gradient(110px 90px at top right, var(--bloom-lavender-soft), transparent 70%), var(--bloom-surface); }
:root.dark .tint-green { background: radial-gradient(110px 90px at top right, var(--bloom-mint-soft), transparent 70%), var(--bloom-surface); }
:root.dark .tint-orange { background: radial-gradient(110px 90px at top right, var(--bloom-sun-soft), transparent 70%), var(--bloom-surface); }
.bento-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px; }
.bento-label-wrap { display: flex; align-items: center; gap: 6px; min-width: 0; }
.bento-label { font-size: 12px; color: var(--text-secondary); font-weight: 600; }
.bento-icon {
  width: 22px; height: 22px; border-radius: 7px;
  display: inline-flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.bento-icon svg { width: 13px; height: 13px; }
.bento-icon.bi-blue   { background: var(--bloom-coral-soft);    color: var(--bloom-coral-ink); }
.bento-icon.bi-purple { background: var(--bloom-lavender-soft); color: var(--bloom-lavender-ink); }
.bento-icon.bi-green  { background: var(--bloom-mint-soft);     color: var(--bloom-mint-ink); }
.bento-icon.bi-orange { background: var(--bloom-sun-soft);      color: var(--bloom-sun-ink); }
.bento-tag {
  font-size: 9px; font-weight: 800; letter-spacing: 1px;
  color: var(--primary); background: var(--primary-light);
  padding: 2px 7px; border-radius: 99px;
}
.bento-value { font-family: "Noto Serif SC", Georgia, serif; font-size: 32px; font-weight: 700; color: var(--text-primary); letter-spacing: -0.5px; line-height: 1.1; }
.bento-spark-wrap { margin-top: 8px; height: 36px; }
.bento-trend-row { display: flex; align-items: center; gap: 6px; margin-top: 8px; }
.bento-trend-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--bloom-mint); }
.bento-trend-text { font-size: 11px; color: var(--text-secondary); font-weight: 500; }
.bento-trend-text.up { color: var(--success); }
.bento-trend-text.down { color: var(--danger); }
.bento-compare-bar {
  height: 6px; border-radius: 99px; background: var(--bg-primary);
  margin-top: auto; overflow: hidden;
}
.bento-compare-fill { height: 100%; border-radius: 99px; }
.bento-compare-fill.last { background: var(--blue-light); }
.bento-compare-fill.current { background: var(--primary); }
.bento-dot-grid { display: flex; gap: 4px; margin-top: auto; flex-wrap: wrap; }
.bento-dot-cell { width: 8px; height: 8px; border-radius: 2px; }
.bento-dot-cell.filled { background: var(--warning); }
.bento-dot-cell.empty { background: var(--bg-primary); }

/* ── 趋势 ── */
.trend-pills { display: flex; gap: 3px; background: var(--bg-primary); padding: 3px; border-radius: 9px; }
.pill { font-size: 11px; font-weight: 700; padding: 5px 12px; border-radius: 7px; color: var(--text-secondary); cursor: pointer; }
.pill.active { background: var(--surface); color: var(--primary); box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1); }
.legend { display: flex; gap: 16px; font-size: 13px; font-weight: 600; color: var(--text-secondary); margin-bottom: 6px; }
.legend-range { margin-left: auto; font-size: 12px; font-weight: 600; color: var(--text-tertiary); }
.legend-item { display: flex; align-items: center; gap: 6px; }
.legend-dot { width: 11px; height: 11px; border-radius: 3px; }
.legend-dot.current { background: var(--primary); }
.legend-dot.previous { background: #C7C7CC; }
.summary { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 12px; }
.summary-item { background: var(--bg-primary); border-radius: 10px; padding: 10px 12px; text-align: center; min-width: 0; overflow: hidden; }
.summary-range { font-size: 10.5px; font-weight: 600; color: var(--text-tertiary); margin-bottom: 2px; white-space: nowrap; }
.summary-value { font-size: 18px; font-weight: 700; color: var(--text-primary); }
.summary-value.secondary { color: var(--text-secondary); }
.summary-value.up { color: var(--success); }
.summary-value.down { color: var(--danger); }
.summary-label { font-size: 10px; color: var(--text-tertiary); margin-top: 2px; font-weight: 600; }
.summary-compare { font-size: 11px; font-weight: 700; margin-top: 3px; }
.summary-compare.up { color: var(--success); }
.summary-compare.down { color: var(--danger); }

/* ── 更新日历 ── */
.cal-nav { display: flex; align-items: center; gap: 6px; }
.cal-nav-btn {
  width: 32px; height: 32px; border-radius: 8px;
  background: var(--bg-primary); color: var(--text-secondary);
  display: flex; align-items: center; justify-content: center;
  font-size: 14px; cursor: pointer;
}
.cal-nav-btn.disabled { opacity: 0.3; }
.cal-month-label { font-size: 12px; font-weight: 700; color: var(--text-primary); min-width: 66px; text-align: center; }
.cal-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 4px; }
.cal-cell-header { text-align: center; font-size: 10px; color: var(--text-tertiary); font-weight: 700; padding-bottom: 4px; }
.cal-day-inner {
  position: relative;
  aspect-ratio: 1; border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; font-weight: 600; color: var(--text-secondary);
  background: var(--bg-primary);
}
/* 悬浮提示：绿格显示当天新增人数（数据来自 /calendar 的 count 字段） */
.cal-tip {
  position: absolute; bottom: calc(100% + 7px); left: 50%;
  transform: translateX(-50%) translateY(3px);
  background: var(--text-primary); color: var(--bg-primary);
  font-size: 10.5px; font-weight: 600;
  padding: 4px 9px; border-radius: 7px; white-space: nowrap;
  opacity: 0; pointer-events: none;
  transition: opacity .15s, transform .15s; z-index: 5;
}
.cal-updated:hover .cal-tip { opacity: 1; transform: translateX(-50%) translateY(0); }
.cal-updated { background: var(--bloom-mint); color: var(--bloom-ink-on-accent); font-weight: 800; box-shadow: 0 2px 8px rgba(43, 176, 127, 0.35); }
.cal-missed  { background: var(--bloom-coral); color: var(--bloom-ink-on-accent); font-weight: 800; box-shadow: 0 2px 8px rgba(255, 107, 71, 0.3); }
.cal-summary {
  display: flex; align-items: center;
  margin-top: 14px; padding: 10px;
  background: var(--bg-primary); border-radius: 10px;
}
.cal-summary-item { flex: 1; text-align: center; }
.cal-summary-value { font-size: 17px; font-weight: 700; }
.cal-text-updated { color: var(--success); }
.cal-text-missed { color: var(--danger); }
.cal-text-rate { color: var(--primary); }
.cal-summary-label { display: flex; align-items: center; justify-content: center; gap: 4px; font-size: 10px; color: var(--text-tertiary); margin-top: 1px; font-weight: 600; }
.cal-label-icon { width: 11px; height: 11px; flex-shrink: 0; }
.cal-label-icon.c-updated { color: var(--success); }
.cal-label-icon.c-missed { color: var(--danger); }
.cal-label-icon.c-rate { color: var(--primary); }
.cal-summary-divider { width: 1px; height: 26px; background: var(--border-glass); }

/* ── 每日新增流水 ── */
.daily-total { font-size: 12px; font-weight: 600; color: var(--text-secondary); margin-bottom: 10px; }
.daily-total b { font-family: "Noto Serif SC", Georgia, serif; font-size: 17px; font-weight: 700; color: var(--text-primary); margin: 0 2px; }
.daily-feed { margin: 0 -6px; padding: 0 6px; scrollbar-width: thin; }
.daily-feed::-webkit-scrollbar { width: 4px; }
.daily-feed::-webkit-scrollbar-thumb { background: var(--border-glass); border-radius: 99px; }
.daily-feed-empty { padding: 12px 0; }
.feed-row { display: flex; gap: 12px; padding: 11px 2px; border-bottom: 1px dashed var(--border-glass); }
.feed-row:last-child { border-bottom: none; }
.feed-date { width: 44px; flex-shrink: 0; text-align: center; padding-top: 2px; }
.feed-day { font-family: "Noto Serif SC", Georgia, serif; font-size: 21px; font-weight: 700; line-height: 1; color: var(--text-primary); }
.feed-row.today .feed-day { color: var(--bloom-coral); }
.feed-wk { font-size: 9.5px; color: var(--text-tertiary); margin-top: 3px; font-weight: 600; }
.feed-body { flex: 1; min-width: 0; }
.feed-meta { display: flex; align-items: center; gap: 7px; margin-bottom: 6px; }
.feed-count { font-size: 10.5px; font-weight: 800; color: var(--primary); background: var(--primary-light); padding: 1.5px 8px; border-radius: 99px; }
.feed-row.today .feed-count { color: var(--bloom-coral-ink); background: var(--bloom-coral-soft); }
.feed-today-tag { font-size: 9.5px; font-weight: 800; color: var(--bloom-coral); border: 1px solid var(--bloom-coral); border-radius: 99px; padding: 1px 7px; }
.chips { display: flex; flex-wrap: wrap; gap: 5px; }
.name-chip {
  font-size: 11px; font-weight: 600; color: var(--text-secondary);
  background: var(--bg-primary); border: 1px solid var(--border-glass);
  padding: 2.5px 9px; border-radius: 99px; white-space: nowrap;
  cursor: default; transition: color .15s, border-color .15s, background .15s;
}
.name-chip b { font-weight: 800; color: var(--text-tertiary); margin-right: 1px; }
.name-chip:hover { border-color: var(--primary); color: var(--primary); background: var(--primary-light); }
.name-chip:hover b { color: inherit; }
.name-chip.more { color: var(--text-tertiary); cursor: pointer; border-style: dashed; }

/* ── 月度业绩 ── */
.perf-card .card-header { margin-bottom: 12px; gap: 10px; }
.perf-card .card-title { flex-shrink: 0; }
.perf-card .dt-month { flex-shrink: 0; }
.perf-head-right { display: flex; align-items: center; gap: 8px; }
.perf-copy-btn {
  height: 32px; padding: 0 10px; border-radius: 8px;
  display: inline-flex; align-items: center; gap: 5px;
  border: 1px solid var(--border-glass);
  background: var(--bg-primary); color: var(--text-secondary);
  font-family: inherit; font-size: 11.5px; font-weight: 700;
  cursor: pointer;
  transition: background 0.15s, color 0.15s, border-color 0.15s;
}
.perf-copy-btn svg { width: 13px; height: 13px; }
.perf-copy-btn:hover:not(:disabled) { background: var(--bg-hover); color: var(--text-primary); border-color: var(--border-glass); }
.perf-copy-btn:disabled { opacity: 0.45; cursor: default; }
.perf-overview { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 14px; }
.perf-kpi { background: var(--bg-primary); border-radius: 11px; padding: 12px 10px; text-align: center; }
.perf-kpi-val { font-size: 22px; font-weight: 800; color: var(--text-primary); line-height: 1.1; }
.perf-kpi-lbl { margin-top: 4px; font-size: 10.5px; font-weight: 600; color: var(--text-secondary); }
.perf-loading { padding: 18px 0; text-align: center; font-size: 13px; color: var(--text-tertiary); }
.perf-groups { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
.perf-group { background: var(--bg-primary); border-radius: 12px; padding: 12px; min-width: 0; }
.perf-group-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px; }
.perf-group-name { display: inline-flex; align-items: center; gap: 6px; font-size: 13px; font-weight: 700; color: var(--text-primary); }
.perf-group-name::before { content: ''; width: 8px; height: 8px; border-radius: 3px; background: #AF52DE; }
.perf-group.pg-vehicle .perf-group-name::before { background: #007AFF; }
.perf-group.pg-comprehensive .perf-group-name::before { background: #34C759; }
.perf-group.pg-hk_migration .perf-group-name::before { background: #FF9500; }
.perf-group-count { font-size: 11px; font-weight: 700; color: var(--text-secondary); background: var(--surface); border-radius: 99px; padding: 2px 8px; }
.perf-list { display: flex; flex-direction: column; max-height: 240px; overflow-y: auto; }
.perf-row { padding: 8px 4px; border-bottom: 1px solid var(--border-glass); cursor: pointer; }
.perf-row:last-child { border-bottom: none; }
.perf-row:active { background: var(--bg-hover); }
.perf-row-main { display: flex; align-items: baseline; justify-content: space-between; gap: 8px; }
.perf-name { font-size: 13px; font-weight: 700; color: var(--text-primary); min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.perf-name.is-fallback { color: var(--text-secondary); font-weight: 600; }
.perf-date { font-size: 10.5px; font-weight: 700; color: var(--text-tertiary); flex-shrink: 0; }
.perf-row-sub { display: flex; align-items: baseline; justify-content: space-between; gap: 8px; margin-top: 2px; }
.perf-desc { font-size: 11.5px; color: var(--text-secondary); min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.perf-amount { font-size: 11.5px; font-weight: 800; color: #EA580C; flex-shrink: 0; }
.perf-empty { padding: 10px 4px; font-size: 11.5px; color: var(--text-tertiary); }

@media (max-width: 1023px) {
  .perf-card .card-header { flex-wrap: wrap; }
  .perf-head-right { width: 100%; justify-content: space-between; }
  .perf-overview { grid-template-columns: repeat(2, 1fr); }
  .perf-groups { grid-template-columns: 1fr; }
  .perf-list { max-height: none; }
}
@media (min-width: 1024px) {
  .perf-row:hover { background: var(--bg-hover); border-radius: 8px; }
}

/* ── 成交统计 ── */
.deal-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
.deal-cell {
  background: var(--bg-primary); border-radius: 11px; padding: 12px 8px 11px;
  text-align: center;
  display: flex; flex-direction: column; align-items: center;
}
.deal-cell-icon {
  width: 26px; height: 26px; border-radius: 8px;
  display: inline-flex; align-items: center; justify-content: center;
  margin-bottom: 6px;
}
.deal-cell-icon svg { width: 14px; height: 14px; }
.deal-cell-icon.di-blue   { background: var(--bloom-coral-soft);    color: var(--bloom-coral-ink); }
.deal-cell-icon.di-green  { background: var(--bloom-mint-soft);     color: var(--bloom-mint-ink); }
.deal-cell-icon.di-green-soft { background: color-mix(in srgb, var(--bloom-mint) 22%, transparent); color: var(--bloom-mint-ink); }
.deal-cell-icon.di-sun-soft { background: color-mix(in srgb, var(--bloom-sun) 22%, transparent); color: var(--bloom-sun-ink); }
.deal-cell-icon.di-purple { background: var(--bloom-lavender-soft); color: var(--bloom-lavender-ink); }
.deal-cell-icon.di-orange { background: var(--bloom-sun-soft);      color: var(--bloom-sun-ink); }
.deal-val { font-size: 20px; font-weight: 700; color: var(--text-primary); }
.deal-lbl { font-size: 10.5px; color: var(--text-secondary); margin-top: 2px; font-weight: 600; }
.deal-section { margin-top: 16px; }
.deal-sub-title {
  display: flex; align-items: center; gap: 7px;
  font-size: 13px; font-weight: 700; color: var(--text-primary); margin-bottom: 10px;
}
.deal-sub-title::before {
  content: ''; width: 3px; height: 12px; border-radius: 2px;
  background: linear-gradient(180deg, #5AC8FA, #007AFF);
}
/* ── 成交结构：左（月度+口岸）右（环形+牌照）分栏 ── */
.deal-lower { display: grid; grid-template-columns: minmax(0, 7fr) minmax(0, 5fr); gap: 20px; }
.deal-col { min-width: 0; }
.deal-struct { display: flex; align-items: center; gap: 16px; }
.ds-legend { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 6px; margin-top: 2px; }
.ds-item { display: flex; align-items: center; gap: 7px; background: var(--bg-primary); border-radius: 9px; padding: 7px 11px; font-size: 12px; }
.ds-dot { width: 9px; height: 9px; border-radius: 3px; flex-shrink: 0; }
.ds-item span { color: var(--text-secondary); font-weight: 600; }
.ds-item b { margin-left: auto; font-size: 12.5px; color: var(--text-primary); }
.ds-item em { font-style: normal; color: var(--text-tertiary); font-size: 11px; width: 38px; text-align: right; }
.ds-cap { font-size: 10px; font-weight: 600; color: var(--text-tertiary); background: var(--bg-primary); border-radius: 99px; padding: 2px 8px; }
.ds-seg { display: flex; height: 30px; border-radius: 9px; overflow: hidden; margin-top: 10px; }
.ds-seg-item { display: flex; align-items: center; justify-content: center; font-size: 11.5px; font-weight: 700; color: var(--bloom-ink-on-accent); white-space: nowrap; overflow: hidden; }
.ds-seg-item.seg-0 { background: var(--bloom-lavender); }
.ds-seg-item.seg-1 { background: var(--bloom-lavender-soft); color: var(--bloom-lavender-ink); }
.ds-seg-legend { display: flex; justify-content: space-between; margin-top: 6px; font-size: 11px; color: var(--text-tertiary); }

/* ── 明细 ── */
.dt-tabs { display: flex; gap: 3px; background: var(--bg-primary); padding: 3px; border-radius: 10px; }
.dt-tab { font-size: 12px; font-weight: 700; padding: 6px 14px; border-radius: 8px; color: var(--text-secondary); cursor: pointer; }
.dt-tab.active { background: var(--surface); color: var(--primary); box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1); }
.dt-month { display: flex; align-items: center; gap: 6px; }
.dt-month-btn {
  width: 32px; height: 32px; border-radius: 8px;
  background: var(--bg-primary); color: var(--text-secondary);
  display: flex; align-items: center; justify-content: center;
  font-size: 14px; cursor: pointer;
}
.dt-month-btn.disabled { opacity: 0.3; }
.dt-month-text { font-size: 12px; font-weight: 700; color: var(--text-primary); white-space: nowrap; }
/* ── 移动端：明细头部单行布局 ──
   分段切换（成交/到店）拉通占满剩余宽度、等分且文字不换行，
   月份切换器紧凑化靠右，两者同一行，不再上下堆叠 */
@media (max-width: 1023px) {
  .detail-card .card-header { flex-wrap: nowrap; gap: 10px; }
  .dt-tabs { flex: 1; min-width: 0; }
  .dt-tab { flex: 1; text-align: center; padding: 7px 0; font-size: 12.5px; white-space: nowrap; }
  .dt-month { flex-shrink: 0; gap: 4px; }
  .dt-month-btn { width: 30px; height: 30px; }
  .dt-month-text { min-width: 62px; text-align: center; }
}
.dt-list { display: flex; flex-direction: column; }
.dt-row {
  display: flex; align-items: center; gap: 9px;
  padding: 11px 2px; border-bottom: 1px solid var(--border-glass);
  font-size: 13px; cursor: pointer;
}
.dt-row:last-child { border-bottom: none; }
.dt-row:active { background: var(--bg-hover); }
.dt-date { font-size: 11px; font-weight: 800; color: var(--text-tertiary); width: 36px; flex-shrink: 0; }
.dt-name { font-weight: 600; color: var(--text-primary); flex-shrink: 0; max-width: 110px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.dt-name .lead { color: var(--text-tertiary); font-weight: 600; font-size: 10.5px; }
.dt-tag { display: inline-flex; align-items: center; gap: 3px; font-size: 10px; font-weight: 800; padding: 2px 8px; border-radius: 99px; flex-shrink: 0; }
.dt-tag-icon { width: 11px; height: 11px; }
.dt-tag.vehicle { background: var(--blue-light); color: var(--primary); }
.dt-tag.plate { background: var(--purple-light); color: var(--purple); }
.dt-tag.comprehensive { background: rgba(52, 199, 89, 0.12); color: var(--success); }
.dt-tag.hk_migration { background: rgba(255, 149, 0, 0.12); color: var(--warning); }
.dt-tag.ok { background: rgba(52, 199, 89, 0.12); color: var(--success); }
.dt-tag.no { background: var(--orange-light); color: var(--warning); }
.dt-desc { flex: 1; min-width: 0; color: var(--text-secondary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.dt-amount { font-weight: 800; font-size: 12.5px; color: #EA580C; flex-shrink: 0; }

@media (max-width: 360px) {
  .dt-name { max-width: 76px; }
}

/* ── PC ── */
@media (min-width: 1024px) {
  .stats-page { padding: 24px 28px 40px; }
  .st-title { font-size: 26px; }
  .card { padding: 20px 22px; border-radius: 18px; }
  .cal-day-inner { aspect-ratio: auto; height: 46px; font-size: 12.5px; }
  .deal-grid { gap: 10px; grid-template-columns: repeat(5, 1fr); }
  .deal-cell { padding: 14px 10px; }
  .dt-row:hover { background: var(--bg-hover); border-radius: 8px; }
  .pill:hover, .dt-tab:hover { opacity: 0.72; }
  .cal-nav-btn:hover, .dt-month-btn:not(.disabled):hover { background: var(--bg-hover); }
  .btn-add:hover { filter: brightness(1.08); }
}

/* ── 超宽屏 ── */
@media (min-width: 1440px) {
  .deal-grid { grid-template-columns: repeat(5, 1fr); }
}
</style>





