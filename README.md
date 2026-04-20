# RtcPlayer 组件

基于 WebRTC 技术实现的实时音视频播放组件，用于连接后端 RTC 服务并播放远程媒体流。

## 功能特性

- ✅ WebRTC 点对点实时音视频传输
- ✅ 自动/手动连接控制
- ✅ 状态管理与事件通知
- ✅ 资源自动清理
- ✅ 兼容多种后端返回格式

## 安装与引入

```typescript
// 在 Vue 组件中引入
import RtcPlayer from '@/components/RtcPlayer/index.vue'
```

## 基本用法

```vue
<template>
  <div class="rtc-wrapper">
    <RtcPlayer
      :auto-connect="true"
      :muted="true"
      :show-controls="true"
      @session="handleSession"
      @state="handleState"
      @error="handleError"
      @track="handleTrack"
    />
  </div>
</template>

<script setup lang="ts">
import RtcPlayer from '@/components/RtcPlayer/index.vue'

const handleSession = (sessionId: string) => {
  console.log('会话创建成功:', sessionId)
}

const handleState = (state: 'idle' | 'connecting' | 'connected' | 'error') => {
  console.log('连接状态变化:', state)
}

const handleError = (error: unknown) => {
  console.error('RTC 错误:', error)
}

const handleTrack = () => {
  console.log('媒体流已到达')
}
</script>

<style scoped>
.rtc-wrapper {
  width: 640px;
  height: 360px;
}
</style>
```

## Props 参数

| 参数名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| autoConnect | boolean | `true` | 是否自动连接 RTC 服务 |
| muted | boolean | `true` | 是否静音（避免浏览器自动播放策略拦截） |
| showControls | boolean | `true` | 是否显示组件内置的连接/断开按钮 |
| quitType | 0 \| 1 | `0` | 退出类型：0=超时/离开页面，1=用户主动返回首页 |
| iceServers | RTCIceServer[] | `[{ urls: 'stun:stun.l.google.com:19302' }]` | STUN/TURN 服务器配置 |

## 事件说明

| 事件名 | 参数 | 触发时机 |
|--------|------|----------|
| session | `sessionId: string` | 会话创建成功时 |
| state | `state: RtcState` | 连接状态发生变化时 |
| error | `error: unknown` | 连接过程中发生错误时 |
| track | 无 | 远端媒体轨道到达时 |

## 状态说明

| 状态值 | 说明 |
|--------|------|
| idle | 空闲状态，未连接 |
| connecting | 连接中，正在进行信令协商 |
| connected | 连接成功，媒体流正在传输 |
| error | 连接失败 |

## 连接流程

```
1. 创建会话 (POST /create)
    ↓
2. 创建 PeerConnection
    ↓
3. 监听 ontrack 事件
    ↓
4. 创建 Offer 并发送 (POST /offer)
    ↓
5. 接收 Answer 并设置远端描述
    ↓
6. 媒体流到达，开始播放
    ↓
7. 断开连接时通知后端 (POST /quit)
```

## 注意事项

1. **HTTPS 环境**：WebRTC API 需要在 HTTPS 环境下运行
2. **自动播放策略**：浏览器要求音频播放必须由用户手势触发，建议保持 `muted: true`，在用户交互后取消静音
3. **资源清理**：组件会在 `onBeforeUnmount` 时自动断开连接并清理资源
4. **后端服务**：需要部署支持 WebRTC 信令的后端服务

## 自定义 ICE 服务器

```vue
<template>
  <RtcPlayer
    :ice-servers="[
      { urls: 'stun:stun.example.com:3478' },
      { 
        urls: 'turn:turn.example.com:3478',
        username: 'user',
        credential: 'password'
      }
    ]"
  />
</template>
```

## 手动控制连接

```vue
<template>
  <div>
    <RtcPlayer
      ref="playerRef"
      :auto-connect="false"
      :show-controls="false"
    />
    <button @click="connect">手动连接</button>
    <button @click="disconnect">断开连接</button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import RtcPlayer from '@/components/RtcPlayer/index.vue'

const playerRef = ref<InstanceType<typeof RtcPlayer> | null>(null)

const connect = () => {
  // 注意：组件内部的 connect/disconnect 方法未暴露，如需手动控制请修改组件
  console.log('手动连接（需要修改组件暴露方法）')
}

const disconnect = () => {
  console.log('手动断开（需要修改组件暴露方法）')
}
</script>
```
