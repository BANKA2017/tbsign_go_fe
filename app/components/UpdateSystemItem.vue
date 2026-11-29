<script setup lang="ts">
import { Notice, Request } from '~/share/Tools'
import Modal from './Modal.vue'
import { getPubDate } from '~/share/Time'

const props = defineProps({
    item: Object,
    current: String,
    url: String,
    os: String,
    arch: String,
    base: String,
    prerelease: Boolean
})

const store = useMainStore()

const targetVersion = computed(() => props.item.name.replace('tbsign_go.', '').replace(`.${props.os}-${props.arch}`, '').replace(/.exe/g, ''))
const sizeLabel = computed(() => `${(props.item.size / 1024 / 1024).toFixed(2)} MB`)
const isCurrent = computed(() => targetVersion.value === props.current)

const flowStep = ref<number>(0)
const autoRestart = ref<boolean>(false)

const upgradeToVersion = (version: string = '') => {
    Request(store.basePath + '/admin/server/upgrade', {
        headers: {
            Authorization: store.authorization,
            'Content-Type': 'application/x-www-form-urlencoded'
        },
        body: new URLSearchParams({
            version,
            auto_restart: autoRestart.value ? '1' : '0'
        }),
        method: 'POST'
    })
        .then((res) => {
            if (res.code !== 200) {
                Notice(res.message, 'error')
                return
            }
            Notice('🎉已更新到 ' + version, 'success')
            flowStep.value = 1
            //console.log(res)
        })
        .catch((e) => {
            Notice(e.toString(), 'error')
            console.error(e)
        })
}

const refreshPage = () => {
    window.location.href = window.location.pathname + '?_=' + Date.now()
}
</script>

<template>
    <div class="relative my-0 overflow-hidden rounded-xl bg-gray-200 p-3 pl-4 dark:bg-gray-800">
        <span :class="['absolute inset-y-0 left-0 w-1.5', prerelease ? 'bg-yellow-500' : 'bg-sky-500']" aria-hidden="true"></span>
        <div class="flex flex-col gap-2 lg:flex-row lg:items-center lg:gap-4">
            <div class="grid min-w-0 flex-1 grid-cols-[minmax(0,1fr)_auto] items-center gap-x-2 lg:flex-none lg:grid-cols-[auto_auto_auto] lg:gap-x-3">
                <div class="col-span-2 row-start-1 flex min-w-0 items-center gap-2 lg:col-span-1 lg:col-start-1">
                    <code class="min-w-0 flex-1 truncate">{{ targetVersion }}</code>
                    <span v-if="isCurrent" class="flex shrink-0 items-center gap-1 lg:hidden text-green-500">
                        <uno-icon class="i-bi:check-circle-fill text-sm" title="当前运行版本" aria-label="当前运行版本" />
                    </span>
                    <span class="ml-auto shrink-0 text-sm lg:hidden">{{ sizeLabel }}</span>
                </div>
                <div class="col-start-1 row-start-2 flex items-center justify-between gap-2 lg:col-start-2 lg:row-start-1">
                    <span class="text-xs font-mono text-gray-600 dark:text-gray-300">{{ os }} / {{ arch }}</span>
                </div>
                <span class="col-start-2 row-start-2 hidden shrink-0 font-mono text-xs text-gray-600 dark:text-gray-300 lg:col-start-3 lg:row-start-1 lg:inline">{{ sizeLabel }}</span>
            </div>
            <div v-if="isCurrent" class="hidden shrink-0 items-center gap-2 lg:flex text-green-500">
                <uno-icon class="i-bi:check-circle-fill text-sm" title="当前运行版本" aria-label="当前运行版本" />
            </div>
            <div class="whitespace-nowrap text-left text-sm lg:flex-1 lg:text-right">{{ getPubDate(new Date(item.created_at)) }}</div>
            <div :class="['flex justify-start gap-2 text-sm lg:justify-end', { 'lg:mr-8': isCurrent }]">
                <Modal :title="'软件更新: ' + targetVersion" :aria-label="'软件更新: ' + targetVersion" v-if="!isCurrent">
                    <template #default>
                        <button class="rounded-lg bg-pink-500 px-3 py-1 text-sm text-gray-100 transition-colors hover:bg-pink-600 dark:hover:bg-pink-400" title="安装" aria-label="安装">安装</button>
                    </template>
                    <template #container>
                        <div v-if="flowStep === 0">
                            <ul role="list" class="mb-3 marker:text-sky-500 list-disc list-inside">
                                <li>确认后将会更新程序，本操作不可逆！</li>
                                <li v-if="prerelease">这是预发布版本，可能不稳定，请确认风险后再安装。</li>
                                <li>本操作可能需要较长时间，请等到右上角圈圈消失并弹出消息后再关闭本窗口！</li>
                                <li v-if="autoRestart">自动重启可能会失败。</li>
                                <li v-else>若更新成功，程序将会自动退出，请自行启动。</li>
                            </ul>

                            <div class="mb-2 text-sm">
                                <input type="checkbox" class="form-checkbox bg-gray-100 dark:bg-gray-800 dark:checked:bg-blue-500 my-4" v-model="autoRestart" :id="'upgrade-auto-restart-' + targetVersion" /><label
                                    class="ml-2 break-all"
                                    :for="'upgrade-auto-restart-' + targetVersion"
                                    >更新成功后尝试重启软件</label
                                >
                            </div>

                            <button class="bg-pink-500 hover:bg-pink-600 dark:hover:bg-pink-400 px-3 py-1 rounded-lg transition-colors text-gray-100 w-full text-lg" @click="upgradeToVersion(targetVersion)">确认更新</button>
                        </div>
                        <div v-else-if="flowStep === 1">
                            <ul role="list" class="mb-3 marker:text-sky-500 list-disc list-inside">
                                <li>更新已完成，下次启动本程序将会使用新版本</li>
                                <li>请点击下方刷新按钮刷新页面</li>
                            </ul>

                            <button class="bg-pink-500 hover:bg-pink-600 dark:hover:bg-pink-400 px-3 py-1 rounded-lg transition-colors text-gray-100 w-full text-lg" @click="refreshPage">刷新</button>
                        </div>
                    </template>
                </Modal>
                <NuxtLink class="rounded-lg bg-gray-300 px-3 py-1 text-sm text-gray-900 transition-colors hover:bg-gray-400 dark:bg-gray-700 dark:text-gray-100 dark:hover:bg-gray-600" role="button" :to="url" target="blank">信息</NuxtLink>
            </div>
        </div>
    </div>
</template>
