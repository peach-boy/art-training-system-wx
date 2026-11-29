<template>
  <view class="page">
    <view class="status" :style="{ height: statusBarHeight + 'px' }" />

    <view class="hero">
      <view class="hero-bubble hero-bubble--a" />
      <view class="hero-bubble hero-bubble--b" />
      <view class="hero-brand">
        <AppIcon src="/static/logo.svg" :size="40" />
        <text class="brand-name">乐橙美术 · 书法</text>
        <text class="brand-date">{{ todayText }}</text>
      </view>
      <text class="hero-hi">{{ greeting }}</text>
      <text class="hero-sub">{{ heroSub }}</text>

      <scroll-view v-if="children.length > 1" class="switcher" scroll-x enable-flex>
        <view
          v-for="(item, index) in children"
          :key="item.studentId"
          class="switch-item"
          :class="{ 'switch-item--on': index === activeIndex }"
          @tap="activeIndex = index"
        >
          {{ item.name || '学员' }}
        </view>
      </scroll-view>
    </view>

    <view v-if="loading && !children.length" class="card card--ghost">
      <view class="ghost-line ghost-line--lg" />
      <view class="ghost-line" />
      <view class="ghost-row">
        <view class="ghost-block" />
        <view class="ghost-block" />
        <view class="ghost-block" />
      </view>
    </view>

    <view v-else-if="!children.length" class="card empty">
      <text class="empty-title">没有找到关联学员</text>
      <text class="empty-desc">请确认学员档案里的联系电话与当前绑定的手机号一致</text>
    </view>

    <template v-else-if="current">
      <!-- 课时概况 -->
      <view class="card overview">
        <view class="ov-head" hover-class="hover" @tap="open('attendance')">
          <view class="avatar">{{ (current.name || '学').slice(0, 1) }}</view>
          <view class="ov-main">
            <view class="name-row">
              <text class="ov-name">{{ current.name || '学员' }}</text>
              <text v-if="chip" class="chip" :class="'chip--' + chip.tone">{{ chip.text }}</text>
            </view>
            <text class="ov-sub">{{ current.nickname || current.storeName || '课时概况' }}</text>
          </view>
          <text class="arrow">›</text>
        </view>

        <view v-if="!current.detailReady" class="pending">正在读取课时…</view>
        <view v-else-if="current.detailError" class="pending">课时暂时没读到，下拉可以重试</view>
        <template v-else>
          <view class="stats">
            <view class="stat" hover-class="hover" @tap="open('package')">
              <view class="stat-value-row">
                <text class="stat-num stat-num--accent">{{ hours(summary.remaining) }}</text>
                <text class="stat-unit">节</text>
              </view>
              <text class="stat-label">剩余课时</text>
            </view>
            <view class="stat-divider" />
            <view class="stat" hover-class="hover" @tap="open('attendance')">
              <view class="stat-value-row">
                <text class="stat-num">{{ summary.monthCount }}</text>
                <text class="stat-unit">节</text>
              </view>
              <text class="stat-label">本月上课</text>
            </view>
            <view class="stat-divider" />
            <view class="stat" hover-class="hover" @tap="open('attendance')">
              <view class="stat-value-row">
                <text class="stat-num">{{ summary.totalCount }}</text>
                <text class="stat-unit">节</text>
              </view>
              <text class="stat-label">累计上课</text>
            </view>
          </view>

          <view v-if="summary.focus" class="focus" hover-class="hover" @tap="open('package')">
            <view class="focus-top">
              <text class="focus-name">{{ summary.focus.packageName || '课包' }}</text>
              <text class="focus-remain">
                剩余 {{ hours(summary.focus.remainingClasses) }} / {{ hours(summary.focus.totalClasses) }}
              </text>
            </view>
            <view class="bar">
              <view class="bar-fill" :style="{ width: percent(summary.focus) + '%' }" />
            </view>
            <view class="focus-foot">
              <text class="meta">{{ summary.focus.expiryDate ? '有效期至 ' + summary.focus.expiryDate : '未设置有效期' }}</text>
              <text v-if="summary.extraActive > 0" class="meta">另有 {{ summary.extraActive }} 个课包</text>
            </view>
          </view>
          <view v-else class="focus focus--empty" hover-class="hover" @tap="open('package')">
            <text class="focus-name">当前没有进行中的课包</text>
            <text class="meta">点开查看历史课包</text>
          </view>
        </template>
      </view>

      <!-- 常用功能 -->
      <view class="grid">
        <view class="tile" hover-class="hover" @tap="open('package')">
          <view class="tile-icon tile-icon--a"><AppIcon src="/static/parent/package.svg" :size="44" /></view>
          <text class="tile-title">课包记录</text>
          <text class="tile-sub">剩余与有效期</text>
        </view>
        <view class="tile" hover-class="hover" @tap="open('attendance')">
          <view class="tile-icon tile-icon--b"><AppIcon src="/static/parent/lesson.svg" :size="44" /></view>
          <text class="tile-title">课时记录</text>
          <text class="tile-sub">每次上课扣课</text>
        </view>
        <view class="tile" hover-class="hover" @tap="previewWorks(0)">
          <view class="tile-icon tile-icon--c"><AppIcon src="/static/parent/works.svg" :size="44" /></view>
          <text class="tile-title">课堂作品</text>
          <text class="tile-sub">{{ summary && summary.photos.length ? summary.photos.length + ' 张照片' : '老师拍照留档' }}</text>
        </view>
        <view class="tile" hover-class="hover" @tap="contactStore">
          <view class="tile-icon tile-icon--d"><AppIcon src="/static/parent/store.svg" :size="44" /></view>
          <text class="tile-title">联系门店</text>
          <text class="tile-sub">{{ current.storePhone ? '电话咨询' : '地址与咨询' }}</text>
        </view>
      </view>

      <!-- 课堂作品 -->
      <view v-if="summary && summary.works.length" class="section">
        <view class="section-head">
          <text class="section-title">课堂作品</text>
          <text v-if="summary.photos.length" class="section-more" @tap="previewWorks(0)">全部 {{ summary.photos.length }} 张 ›</text>
        </view>
        <scroll-view class="works" scroll-x enable-flex>
          <view
            v-for="work in summary.works"
            :key="work.key"
            class="work"
            @tap="openWork(work)"
          >
            <image
              v-if="work.url && !failed[work.url]"
              class="work-img"
              :src="work.url"
              mode="aspectFill"
              lazy-load
              @error="failed[work.url] = true"
            />
            <view v-else class="work-img work-img--empty">
              <text class="work-empty-text">{{ work.url ? '加载失败' : '未上传' }}</text>
            </view>
            <text class="work-cap">{{ shortDate(work.date) }} · {{ work.course }}</text>
          </view>
        </scroll-view>
      </view>

      <!-- 最近上课 -->
      <view v-if="summary" class="section">
        <view class="section-head">
          <text class="section-title">最近上课</text>
          <text v-if="summary.recent.length" class="section-more" @tap="open('attendance')">全部记录 ›</text>
        </view>
        <view class="card timeline">
          <view v-if="!summary.recent.length" class="pending pending--flat">还没有上课记录</view>
          <view
            v-for="(row, index) in summary.recent"
            :key="row.recordId"
            class="tl-item"
            hover-class="hover"
            @tap="open('attendance')"
          >
            <view class="tl-rail">
              <view class="tl-dot" :class="{ 'tl-dot--first': index === 0 }" />
              <view v-if="index < summary.recent.length - 1" class="tl-line" />
            </view>
            <view class="tl-main">
              <view class="tl-top">
                <text class="tl-date">{{ shortDate(row.classDate) }}</text>
                <text class="tl-course">{{ row.courseTypeName || '课程' }}</text>
                <text class="tl-deduct">-{{ hours(row.classesDeducted) }}</text>
              </view>
              <text v-if="lessonMeta(row)" class="meta">{{ lessonMeta(row) }}</text>
              <text v-if="row.notes" class="tl-note">{{ row.notes }}</text>
            </view>
          </view>
        </view>
      </view>

      <!-- 门店 -->
      <view v-if="current.storeName || current.storeAddress" class="card store">
        <view class="store-main">
          <text class="store-name">{{ current.storeName || '乐橙美术 · 书法' }}</text>
          <text v-if="current.storeAddress" class="store-addr">{{ current.storeAddress }}</text>
          <text v-if="current.storePhone" class="store-addr">电话 {{ current.storePhone }}</text>
        </view>
        <view class="store-actions">
          <view v-if="current.storeAddress" class="store-btn" hover-class="hover" @tap="copyAddress">复制地址</view>
          <view v-if="current.storePhone" class="store-btn store-btn--solid" hover-class="hover" @tap="callStore">拨打电话</view>
        </view>
      </view>
    </template>

    <AppTabBar active="home" />
    <ObserverBar with-tab />
  </view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { onShow, onPullDownRefresh } from '@dcloudio/uni-app'
import { authAPI } from '@/api'
import AppIcon from '@/components/AppIcon.vue'
import AppTabBar from '@/components/AppTabBar.vue'
import ObserverBar from '@/components/ObserverBar.vue'
import { useUserStore, requireLogin } from '@/stores/user'
import { formatClassHours } from '@/utils/classHours'
import { labelOf } from '@/utils/lessonType'
import { imageFullUrl } from '@/utils/media'

const userStore = useUserStore()
const statusBarHeight = ref(20)
const loading = ref(false)
const children = ref([])
const activeIndex = ref(0)
/** 加载失败的图片地址，避免预览进黑屏 */
const failed = ref({})

const current = computed(() => children.value[activeIndex.value] || null)
const summary = computed(() => current.value?.summary || null)

const greeting = computed(() => {
  if (userStore.observing) return '观察员视角'
  const h = new Date().getHours()
  if (h < 6) return '夜深了'
  if (h < 12) return '早上好'
  if (h < 14) return '中午好'
  if (h < 18) return '下午好'
  return '晚上好'
})

const todayText = computed(() => {
  const d = new Date()
  const w = ['周日', '周一', '周二', '周三', '周四', '周五', '周六'][d.getDay()]
  return `${d.getMonth() + 1}月${d.getDate()}日 ${w}`
})

const heroSub = computed(() => {
  if (userStore.observing) return '正在查看以下学员的家长端内容'
  if (!children.value.length) return '用报名手机号查看孩子的课时'
  if (children.value.length > 1) return `已关联 ${children.value.length} 位学员，点名字切换`
  return `一起看看 ${current.value?.name || '孩子'} 的学习进度`
})

const chip = computed(() => {
  const active = summary.value?.active || []
  if (!active.length) return null
  if (active.every((pkg) => Number(pkg.remainingClasses) <= 0)) {
    return { text: '课时已用完', tone: 'warn' }
  }
  const soon = active
    .map((pkg) => daysUntil(pkg.expiryDate))
    .filter((days) => days !== null && days >= 0 && days <= 14)
    .sort((a, b) => a - b)[0]
  if (soon !== undefined) {
    return { text: soon === 0 ? '今天到期' : `${soon}天后到期`, tone: 'warn' }
  }
  const low = active.some((pkg) => {
    const remain = Number(pkg.remainingClasses)
    return remain > 0 && remain <= 3
  })
  return low ? { text: '课时不多了', tone: 'soft' } : null
})

function hours(value) {
  return formatClassHours(value)
}

function shortDate(value) {
  const matched = String(value || '').match(/(\d{4})-(\d{1,2})-(\d{1,2})/)
  if (!matched) return value || '—'
  return `${Number(matched[2])}月${Number(matched[3])}日`
}

function daysUntil(dateStr) {
  if (!dateStr) return null
  const date = new Date(String(dateStr).replace(/-/g, '/'))
  if (Number.isNaN(date.getTime())) return null
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  date.setHours(0, 0, 0, 0)
  return Math.round((date.getTime() - today.getTime()) / 86400000)
}

function percent(pkg) {
  const total = Number(pkg?.totalClasses) || 0
  const remain = Number(pkg?.remainingClasses) || 0
  if (total <= 0) return 0
  return Math.max(0, Math.min(100, Math.round((remain / total) * 100)))
}

function lessonMeta(row) {
  const type = row.lessonType && row.lessonType !== 'regular' ? labelOf(row.lessonType) : ''
  const teacher = row.teacherName ? `${row.teacherName}老师` : ''
  return [teacher, row.coursewareName, type].filter(Boolean).join(' · ')
}

function pickFocus(active, records) {
  if (!active.length) return null
  const latestId = records[0]?.packageId
  const fromLatest = active.find((pkg) => pkg.packageId === latestId)
  if (fromLatest) return fromLatest
  return [...active].sort((a, b) => String(a.expiryDate || '9999').localeCompare(String(b.expiryDate || '9999')))[0]
}

function buildSummary(packages, records) {
  const active = packages.filter((pkg) => pkg.status === 'active')
  const remaining = active.reduce((sum, pkg) => sum + (Number(pkg.remainingClasses) || 0), 0)
  const now = new Date()
  const monthPrefix = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`
  const focus = pickFocus(active, records)
  const works = records.map((row, index) => ({
    key: row.recordId || index,
    url: imageFullUrl(row.imageUrl),
    date: row.classDate,
    course: row.courseTypeName || '课堂'
  }))
  const photos = works.filter((work) => work.url)
  return {
    active,
    focus,
    photos,
    works: works.slice(0, 12),
    remaining: Math.round(remaining * 100) / 100,
    extraActive: focus ? Math.max(0, active.length - 1) : 0,
    monthCount: records.filter((row) => String(row.classDate || '').startsWith(monthPrefix)).length,
    totalCount: records.length,
    recent: records.slice(0, 4)
  }
}

async function load() {
  loading.value = true
  try {
    const list = (await authAPI.parentStudents()) || []
    const keepId = current.value?.studentId
    children.value = list.map((item) => ({ ...item, summary: null, detailReady: false, detailError: false }))
    const keepIndex = list.findIndex((item) => item.studentId === keepId)
    activeIndex.value = keepIndex >= 0 ? keepIndex : 0

    children.value = await Promise.all(list.map(async (item) => {
      try {
        const [packages, records] = await Promise.all([
          authAPI.parentPackages(item.studentId),
          authAPI.parentAttendance(item.studentId)
        ])
        return { ...item, summary: buildSummary(packages || [], records || []), detailReady: true, detailError: false }
      } catch (e) {
        return { ...item, summary: null, detailReady: true, detailError: true }
      }
    }))
  } catch (e) {
    uni.showToast({ title: e.message || '加载失败', icon: 'none' })
  } finally {
    loading.value = false
  }
}

onShow(async () => {
  try {
    statusBarHeight.value = uni.getSystemInfoSync().statusBarHeight || 20
  } catch (e) {
    /* ignore */
  }
  if (!requireLogin()) return
  if (userStore.role !== 'parent') {
    uni.reLaunch({ url: '/pages/home/index' })
    return
  }
  await load()
})

onPullDownRefresh(async () => {
  await load()
  uni.stopPullDownRefresh()
})

function open(tab) {
  const item = current.value
  if (!item) return
  const name = encodeURIComponent(item.name || '')
  uni.navigateTo({
    url: `/pages/parent/records?studentId=${item.studentId}&name=${name}&tab=${tab}`
  })
}

function previewWorks(index) {
  const urls = (summary.value?.photos || []).map((photo) => photo.url).filter((url) => !failed.value[url])
  if (!urls.length) {
    uni.showToast({ title: '暂时还没有课堂照片', icon: 'none' })
    return
  }
  uni.previewImage({ current: urls[index] || urls[0], urls })
}

function openWork(work) {
  if (!work.url) {
    uni.showToast({ title: `${shortDate(work.date)} 未上传照片`, icon: 'none' })
    return
  }
  if (failed.value[work.url]) {
    uni.showToast({ title: '这张照片加载失败', icon: 'none' })
    return
  }
  const urls = (summary.value?.photos || []).map((photo) => photo.url).filter((url) => !failed.value[url])
  uni.previewImage({ current: work.url, urls })
}

function copyAddress() {
  const address = current.value?.storeAddress
  if (!address) return
  uni.setClipboardData({ data: address })
}

function callStore() {
  const phone = current.value?.storePhone
  if (!phone) return
  uni.makePhoneCall({ phoneNumber: phone })
}

function contactStore() {
  const item = current.value
  if (item?.storePhone) {
    callStore()
    return
  }
  if (item?.storeAddress) {
    uni.showModal({
      title: item.storeName || '门店地址',
      content: item.storeAddress,
      confirmText: '复制地址',
      success: (res) => {
        if (res.confirm) copyAddress()
      }
    })
    return
  }
  uni.showToast({ title: '请联系上课老师', icon: 'none' })
}
</script>

<style lang="scss" scoped>
$ink: #2b1b12;
$muted: #8a8178;
$orange: #f37021;
$paper: #f7f0e6;
$line: #f0e4d6;

.page {
  min-height: 100vh;
  padding: 0 28rpx calc(200rpx + env(safe-area-inset-bottom));
  background: $paper;
  box-sizing: border-box;
}

.hover {
  opacity: 0.72;
}

.hero {
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  margin: 12rpx 0 24rpx;
  padding: 28rpx 32rpx 32rpx;
  background: linear-gradient(145deg, #f7792b 0%, #ea5d14 100%);
  border-radius: 36rpx;
  box-shadow: 0 18rpx 40rpx rgba(234, 93, 20, 0.26);
}

.hero-bubble {
  position: absolute;
  border-radius: 50%;
  border: 2rpx solid rgba(255, 226, 194, 0.4);
}

.hero-bubble--a {
  width: 280rpx;
  height: 280rpx;
  top: -130rpx;
  right: -80rpx;
}

.hero-bubble--b {
  width: 160rpx;
  height: 160rpx;
  top: -40rpx;
  right: -10rpx;
}

.hero-brand {
  position: relative;
  display: flex;
  align-items: center;
  margin-bottom: 26rpx;
}

.brand-name {
  margin-left: 12rpx;
  font-size: 26rpx;
  font-weight: 700;
  color: #fff;
}

.brand-date {
  margin-left: auto;
  font-size: 22rpx;
  color: rgba(255, 255, 255, 0.88);
}

.hero-hi {
  position: relative;
  font-size: 46rpx;
  font-weight: 800;
  line-height: 1.2;
  color: #fff;
}

.hero-sub {
  position: relative;
  margin-top: 10rpx;
  font-size: 26rpx;
  color: rgba(255, 255, 255, 0.9);
}

.switcher {
  position: relative;
  display: flex;
  flex-direction: row;
  margin-top: 24rpx;
  white-space: nowrap;
}

.switch-item {
  flex-shrink: 0;
  display: inline-flex;
  margin-right: 14rpx;
  padding: 10rpx 28rpx;
  font-size: 26rpx;
  font-weight: 700;
  color: #fff;
  background: rgba(255, 255, 255, 0.18);
  border: 2rpx solid rgba(255, 255, 255, 0.35);
  border-radius: 999rpx;
}

.switch-item--on {
  color: $orange;
  background: #fff;
  border-color: #fff;
}

.card {
  background: #fff;
  border-radius: 32rpx;
  box-shadow: 0 10rpx 28rpx rgba(42, 36, 31, 0.06);
}

.overview {
  padding-bottom: 20rpx;
  overflow: hidden;
}

.ov-head {
  display: flex;
  align-items: center;
  gap: 20rpx;
  padding: 28rpx 28rpx 12rpx;
}

.avatar {
  flex-shrink: 0;
  width: 88rpx;
  height: 88rpx;
  line-height: 88rpx;
  text-align: center;
  font-size: 36rpx;
  font-weight: 800;
  color: #fff;
  background: linear-gradient(145deg, #f7792b, #ea5d14);
  border-radius: 28rpx;
}

.ov-main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 6rpx;
}

.name-row {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.ov-name {
  max-width: 300rpx;
  overflow: hidden;
  font-size: 34rpx;
  font-weight: 800;
  color: $ink;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.ov-sub,
.meta {
  font-size: 22rpx;
  color: $muted;
}

.arrow {
  font-size: 44rpx;
  line-height: 1;
  color: #cfc6bc;
}

.chip {
  flex-shrink: 0;
  padding: 4rpx 14rpx;
  font-size: 20rpx;
  font-weight: 700;
  border-radius: 999rpx;
}

.chip--warn {
  color: #9a3412;
  background: #ffedd5;
}

.chip--soft {
  color: $orange;
  background: #fff1e4;
}

.pending {
  padding: 24rpx 28rpx 8rpx;
  font-size: 26rpx;
  color: $muted;
}

.pending--flat {
  padding: 28rpx 0;
  text-align: center;
}

.stats {
  display: flex;
  align-items: center;
  margin: 12rpx 20rpx 0;
  padding: 10rpx 0;
  background: #fbf6f0;
  border-radius: 24rpx;
}

.stat {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
  padding: 16rpx 8rpx;
}

.stat-divider {
  width: 2rpx;
  height: 56rpx;
  background: #eadccb;
}

.stat-value-row {
  display: flex;
  align-items: baseline;
  gap: 4rpx;
}

.stat-num {
  font-size: 44rpx;
  font-weight: 800;
  line-height: 1;
  color: $ink;
}

.stat-num--accent {
  color: $orange;
}

.stat-unit,
.stat-label {
  font-size: 22rpx;
  color: $muted;
}

.focus {
  margin: 16rpx 20rpx 0;
  padding: 22rpx 24rpx 18rpx;
  border: 2rpx solid $line;
  border-radius: 24rpx;
}

.focus--empty {
  display: flex;
  flex-direction: column;
  gap: 6rpx;
}

.focus-top,
.focus-foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16rpx;
}

.focus-name {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  font-size: 28rpx;
  font-weight: 700;
  color: $ink;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.focus-remain {
  flex-shrink: 0;
  font-size: 24rpx;
  font-weight: 700;
  color: $orange;
}

.bar {
  height: 12rpx;
  margin: 16rpx 0 12rpx;
  background: #f3e7da;
  border-radius: 999rpx;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  background: linear-gradient(90deg, #f98a3c, #f37021);
  border-radius: 999rpx;
}

.grid {
  display: flex;
  gap: 16rpx;
  margin-top: 24rpx;
}

.tile {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 26rpx 8rpx 22rpx;
  background: #fff;
  border-radius: 28rpx;
  box-shadow: 0 8rpx 22rpx rgba(42, 36, 31, 0.05);
}

.tile-icon {
  width: 84rpx;
  height: 84rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 14rpx;
  border-radius: 26rpx;
}

.tile-icon--a { background: #fff1e4; }
.tile-icon--b { background: #ffedd5; }
.tile-icon--c { background: #fef3c7; }
.tile-icon--d { background: #fde8dc; }

.tile-title {
  font-size: 26rpx;
  font-weight: 700;
  color: $ink;
}

.tile-sub {
  margin-top: 4rpx;
  max-width: 100%;
  overflow: hidden;
  font-size: 20rpx;
  color: $muted;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.section {
  margin-top: 32rpx;
}

.section-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  margin: 0 8rpx 16rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: 800;
  color: $ink;
}

.section-more {
  font-size: 24rpx;
  color: $orange;
}

.works {
  display: flex;
  flex-direction: row;
  white-space: nowrap;
}

.work {
  flex-shrink: 0;
  display: inline-flex;
  flex-direction: column;
  width: 220rpx;
  margin-right: 16rpx;
  padding: 10rpx;
  background: #fff;
  border-radius: 24rpx;
  box-shadow: 0 8rpx 22rpx rgba(42, 36, 31, 0.05);
}

.work-img {
  width: 200rpx;
  height: 200rpx;
  border-radius: 18rpx;
  background: #f3e7da;
}

.work-img--empty {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f7efe5;
  border: 2rpx dashed #e6d3bd;
  box-sizing: border-box;
}

.work-empty-text {
  font-size: 24rpx;
  color: #b8a593;
}

.work-cap {
  margin: 10rpx 4rpx 4rpx;
  overflow: hidden;
  font-size: 20rpx;
  color: $muted;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.timeline {
  padding: 12rpx 24rpx;
}

.tl-item {
  display: flex;
  gap: 18rpx;
}

.tl-rail {
  position: relative;
  width: 24rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.tl-dot {
  width: 16rpx;
  height: 16rpx;
  margin-top: 30rpx;
  background: #e8d8c6;
  border-radius: 50%;
}

.tl-dot--first {
  background: $orange;
  box-shadow: 0 0 0 6rpx rgba(243, 112, 33, 0.18);
}

.tl-line {
  flex: 1;
  width: 2rpx;
  margin-top: 8rpx;
  background: #efe3d5;
}

.tl-main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 6rpx;
  padding: 20rpx 0;
  border-bottom: 1rpx solid #f5ece2;
}

.tl-item:last-child .tl-main {
  border-bottom: none;
}

.tl-top {
  display: flex;
  align-items: center;
  gap: 14rpx;
}

.tl-date {
  flex-shrink: 0;
  font-size: 24rpx;
  color: $muted;
}

.tl-course {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  font-size: 28rpx;
  font-weight: 700;
  color: $ink;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.tl-deduct {
  flex-shrink: 0;
  font-size: 28rpx;
  font-weight: 800;
  color: $orange;
}

.tl-note {
  font-size: 24rpx;
  line-height: 1.5;
  color: #5c4e44;
}

.store {
  display: flex;
  align-items: center;
  gap: 20rpx;
  margin-top: 32rpx;
  padding: 28rpx;
}

.store-main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.store-name {
  font-size: 30rpx;
  font-weight: 800;
  color: $ink;
}

.store-addr {
  font-size: 24rpx;
  line-height: 1.5;
  color: $muted;
}

.store-actions {
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 12rpx;
}

.store-btn {
  padding: 12rpx 24rpx;
  font-size: 24rpx;
  font-weight: 700;
  text-align: center;
  color: $orange;
  background: #fff1e4;
  border-radius: 999rpx;
}

.store-btn--solid {
  color: #fff;
  background: $orange;
}

.empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12rpx;
  padding: 72rpx 40rpx;
  text-align: center;
}

.empty-title {
  font-size: 30rpx;
  font-weight: 700;
  color: $ink;
}

.empty-desc {
  font-size: 24rpx;
  line-height: 1.6;
  color: $muted;
}

.card--ghost {
  padding: 36rpx 28rpx 32rpx;
}

.ghost-line,
.ghost-block {
  background: #f3ebe3;
  border-radius: 12rpx;
}

.ghost-line {
  width: 46%;
  height: 28rpx;
  margin-bottom: 18rpx;
}

.ghost-line--lg {
  width: 62%;
  height: 40rpx;
}

.ghost-row {
  display: flex;
  gap: 16rpx;
  margin-top: 12rpx;
}

.ghost-block {
  flex: 1;
  height: 108rpx;
  border-radius: 20rpx;
}
</style>
