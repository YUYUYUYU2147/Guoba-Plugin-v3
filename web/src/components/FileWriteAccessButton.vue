<script setup lang="ts">
/**
 * 文件写入权限开关。
 *
 * 面板默认只允许写 data / logs / temp，其余目录只读 —— 往 plugins/ 写文件等于执行代码。
 * 这个按钮把 security.fileWriteScopes 在「默认目录」和「整个 Yunzai 根目录」之间切换，
 * 放在插件管理 / 文件管理页，主人要改插件源码时不用再上服务器改 yaml。
 *
 * 放开写入属于高危操作，点击后一律先弹确认；路由在 /api/file 下，二级密码会先挡一道。
 */
import { onMounted, ref } from 'vue'
import { Button, Modal, message } from 'ant-design-vue'
import GIcon from '@/components/GIcon.vue'
import { apiFileSetWriteAccess, apiFileWriteAccess } from '@/api'

withDefaults(defineProps<{ size?: 'small' | 'middle' | 'large' }>(), { size: 'small' })

const enabled = ref(false)
const loading = ref(true)
const saving = ref(false)

async function load() {
  try {
    const res = await apiFileWriteAccess()
    enabled.value = res.enabled === true
  } catch {
    // 读不到就按关闭显示；点按钮时会重新问后端，不拿旧状态骗人
  } finally {
    loading.value = false
  }
}

function toggle() {
  const next = !enabled.value
  Modal.confirm({
    title: next ? '开放其他文件的写入权限？' : '关闭其他文件的写入权限？',
    content: next
      ? '开放后，文件管理能写入 Yunzai 根目录下的任何文件（包括 plugins、config）。往插件目录写 .js 等于执行任意代码，请确认你完全信任能打开面板的人。'
      : '关闭后恢复默认：只有 data / logs / temp 目录可写，其余目录回到只读。',
    okText: next ? '开放' : '关闭',
    okType: next ? 'danger' : 'primary',
    cancelText: '取消',
    async onOk() {
      saving.value = true
      try {
        const res = await apiFileSetWriteAccess(next)
        enabled.value = res.enabled === true
        message.success(enabled.value ? '已开放全盘写入权限' : '已恢复默认写入目录')
      } finally {
        saving.value = false
      }
    },
  })
}

onMounted(load)
</script>

<template>
  <Button
    :size="size"
    :loading="loading || saving"
    :danger="enabled"
    :title="
      enabled
        ? '当前可写入 Yunzai 根目录下的任意文件，点击关闭'
        : '当前只能写入 data / logs / temp，点击开放其他文件'
    "
    @click="toggle"
  >
    <GIcon icon="ant-design:key-outlined" :size="13" />
    <span class="g-perm-text">{{ enabled ? '关闭写入权限' : '开放写入权限' }}</span>
  </Button>
</template>

<style scoped>
.g-perm-text {
  margin-left: 5px;
}
</style>
