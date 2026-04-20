<template>
  <div class="rtc-player">
    <video ref="videoRef" class="rtc-video" :muted="muted" autoplay playsinline controls></video>

    <div v-if="showControls" class="rtc-controls">
      <button class="rtc-btn" :disabled="state === 'connecting'" @click="connect">
        {{ state === 'connected' ? '已连接' : state === 'connecting' ? '连接中...' : '连接RTC' }}
      </button>
      <button class="rtc-btn" :disabled="state === 'idle'" @click="disconnect">断开</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import { createSession, getOffer, quiteManual } from '@/api/metaHuman/rtc'

type RtcState = 'idle' | 'connecting' | 'connected' | 'error'

const props = withDefaults(
  defineProps<{
    /** 是否自动连接 */
    autoConnect?: boolean
    /** 是否静音（避免自动播放策略拦截音频） */
    muted?: boolean
    /** 是否显示组件内置按钮 */
    showControls?: boolean
    /** 退出类型：0 超时/离开页面，1 用户返回首页 */
    quitType?: 0 | 1
    /** STUN/TURN，可不传 */
    iceServers?: RTCIceServer[]
  }>(),
  {
    autoConnect: true,
    muted: true,
    showControls: true,
    quitType: 0,
    iceServers: () => [{ urls: 'stun:stun.l.google.com:19302' }],
  }
)

const emit = defineEmits<{
  (e: 'session', sessionId: string): void
  (e: 'state', state: RtcState): void
  (e: 'error', error: unknown): void
  (e: 'track'): void
}>()

const videoRef = ref<HTMLVideoElement | null>(null)
const pcRef = ref<RTCPeerConnection | null>(null)
const sessionIdRef = ref<string>('')
const state = ref<RtcState>('idle')

const effectiveIceServers = computed(() => props.iceServers ?? [])

function setState(s: RtcState) {
  state.value = s
  emit('state', s)
}

function pickAnswer(payload: any): { sdp: string; type: RTCSdpType } {
  // 兼容不同后端返回结构：{data:{sdp,type}} / {sdp,type} / {data:{data:{...}}}
  const root = payload?.data?.data ?? payload?.data ?? payload
  const sdp = root?.sdp ?? root?.answerSdp ?? root?.answer?.sdp
  const type = (root?.type ?? root?.answerType ?? root?.answer?.type ?? 'answer') as RTCSdpType
  if (!sdp) throw new Error('RTC answer sdp 缺失（/offer 返回中未找到 sdp 字段）')
  return { sdp, type }
}

async function ensureVideoPlay() {
  if (!videoRef.value) return
  try {
    await videoRef.value.play()
  } catch {
    // 交给外层触发用户手势后再 play
  }
}

async function connect() {
  if (state.value === 'connecting' || state.value === 'connected') return
  setState('connecting')

  try {
    // 1) create session
    const sessionRes: any = await createSession()
    const sessionId = String(sessionRes?.data?.sessionId ?? sessionRes?.data?.data?.sessionId ?? '')
    if (!sessionId) throw new Error('createSession 未返回 sessionId')
    sessionIdRef.value = sessionId
    emit('session', sessionId)

    // 2) create pc
    const pc = new RTCPeerConnection({ iceServers: effectiveIceServers.value })
    pcRef.value = pc

    pc.ontrack = (e) => {
      const stream = e.streams?.[0]
      if (videoRef.value && stream) {
        videoRef.value.srcObject = stream
        emit('track')
        void ensureVideoPlay()
      }
    }

    // 3) create offer
    const offer = await pc.createOffer({ offerToReceiveAudio: true, offerToReceiveVideo: true })
    await pc.setLocalDescription(offer)

    // 4) exchange via backend /offer
    const offerRes = await getOffer(offer.sdp || '', offer.type, sessionId)
    const answer = pickAnswer(offerRes)
    await pc.setRemoteDescription(new RTCSessionDescription(answer))

    setState('connected')
  } catch (error) {
    setState('error')
    emit('error', error)
    // 清理半连接状态
    await disconnect(true)
  }
}

async function disconnect(silent: boolean = false): Promise<void> {
  const sessionId = sessionIdRef.value

  // 先停媒体
  if (videoRef.value?.srcObject instanceof MediaStream) {
    videoRef.value.srcObject.getTracks().forEach((t: MediaStreamTrack) => t.stop())
  }
  if (videoRef.value) videoRef.value.srcObject = null

  // 关闭 peer connection
  try {
    pcRef.value?.close()
  } catch {}
  pcRef.value = null

  // 通知后端 quit
  if (sessionId) {
    try {
      await quiteManual({ type: props.quitType, sessionId })
    } catch (e) {
      if (!silent) emit('error', e)
    }
  }

  sessionIdRef.value = ''
  setState('idle')
}

watch(
  () => props.autoConnect,
  (v: boolean) => {
    if (v) void connect()
  },
  { immediate: true }
)

onBeforeUnmount(() => {
  void disconnect(true)
})
</script>

<style scoped lang="scss">
.rtc-player {
  position: relative;
  width: 100%;
}

.rtc-video {
  width: 100%;
  height: 100%;
  background: #000;
  border-radius: 12px;
}

.rtc-controls {
  position: absolute;
  left: 12px;
  bottom: 12px;
  display: flex;
  gap: 8px;
}

.rtc-btn {
  height: 32px;
  padding: 0 12px;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.35);
  color: #fff;
  background: rgba(0, 0, 0, 0.35);
  cursor: pointer;
}

.rtc-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
