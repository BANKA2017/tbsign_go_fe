<script setup lang="ts">
import { clamp } from '@vueuse/core'
import { Eta, getPubDate } from '~/share/Time'
import { Notice, Request } from '~/share/Tools'

const store = useMainStore()
const pidNameKV = computed(() => store.pidNameKV)
const loading = computed(() => store.loading)
const now = ref<number>(0)
let nowIntervalHandle: any = null

const tasksList = ref<
    {
        id: number
        pid: number
        uid: number
        fname: string
        fid: number
        tid: string
        status: string
        date: number
        end: number
        log: string
    }[]
>([])

const expandedTaskIds = ref<number[]>([])

const isTaskExpanded = (id: number) => expandedTaskIds.value.includes(id)

const toggleTaskExpanded = (id: number) => {
    if (isTaskExpanded(id)) {
        expandedTaskIds.value = expandedTaskIds.value.filter((taskId) => taskId !== id)
    } else {
        expandedTaskIds.value.push(id)
    }
}

const taskToAdd = ref<{
    pid: number
    fname: string
    tid: string
}>({
    pid: 0,
    fname: '',
    tid: ''
})

const deleteTask = (id = 0) => {
    if (id <= 0) {
        return
    }
    Request(store.basePath + '/plugins/kd_renew_manager/list/' + id, {
        headers: {
            Authorization: store.authorization
        },
        method: 'DELETE'
    }).then((res) => {
        if (res.code !== 200) {
            Notice(res.message, 'error')
            return
        }
        if (res.data.success) {
            Notice('已删除 任务:' + id, 'success')
            tasksList.value = tasksList.value.filter((x) => x.id.toString() !== res.data.id)
        } else {
            Notice('未能删除 任务:' + id, 'error')
        }
        //console.log(res)
    })
}

const addTask = () => {
    if (!Object.keys(pidNameKV.value).includes(taskToAdd.value.pid.toString())) {
        return
    }
    Request(store.basePath + '/plugins/kd_renew_manager/list', {
        headers: {
            Authorization: store.authorization,
            'Content-Type': 'application/x-www-form-urlencoded'
        },
        method: 'PATCH',
        body: new URLSearchParams({
            pid: taskToAdd.value.pid.toString(),
            fname: taskToAdd.value.fname,
            tid: taskToAdd.value.tid
        }).toString()
    }).then((res) => {
        if (res.code !== 200 && res.code !== 201 && res.code !== 204) {
            Notice(res.message, 'error')
            return
        }
        Notice(res.message, 'success')
        tasksList.value.push(res.data)
        //console.log(res)
    })
}

const taskToAddPID = computed(() => taskToAdd.value.pid)
const taskToAddFname = computed(() => taskToAdd.value.fname)

let taskToAddFnameTimeoutHandle = setTimeout(() => {}, 0)
const isManagerMessage = ref<string>('')

const preCheckManager = () => {
    if (!Object.keys(pidNameKV.value).includes(taskToAdd.value.pid.toString())) {
        isManagerMessage.value = ''
        return
    }
    if (taskToAdd.value.fname.length === 0) {
        isManagerMessage.value = ''
        return
    }
    isManagerMessage.value = '检查权限中'
    Request(store.basePath + '/account/check/' + taskToAdd.value.pid + '/is_manager/' + taskToAdd.value.fname, {
        headers: {
            Authorization: store.authorization
        }
    }).then((res) => {
        if (res.code !== 200) {
            Notice(res.message, 'error')
            return
        }
        if (res.data?.is_manager && res.data?.role === '吧主') {
            isManagerMessage.value = '此账号是 ' + taskToAdd.value.fname + ' 吧吧主'
        } else {
            isManagerMessage.value = '此账号不是 ' + taskToAdd.value.fname + ' 吧吧主'
        }

        //console.log(res)
    })
}

watch([taskToAddPID, taskToAddFname], () => {
    clearTimeout(taskToAddFnameTimeoutHandle)
    taskToAddFnameTimeoutHandle = setTimeout(preCheckManager, 500)
})

onBeforeUnmount(() => {
    clearTimeout(taskToAddFnameTimeoutHandle)
    if (nowIntervalHandle) {
        clearInterval(nowIntervalHandle)
    }
})

const tasksSwitch = ref<boolean>(false)
const tasksSwitchLoading = ref<boolean>(false)

const updateTasksSwitch = () => {
    if (tasksSwitchLoading.value) {
        return
    }
    tasksSwitchLoading.value = true
    Request(store.basePath + '/plugins/kd_renew_manager/switch', {
        headers: {
            Authorization: store.authorization
        },
        method: 'POST'
    })
        .then((res) => {
            if (res.code !== 200) {
                Notice(res.message, 'error')
                return
            }
            tasksSwitch.value = res.data
            //console.log(res)
        })
        .catch((e) => {
            console.error(e)
            Notice('加载开关：' + e.toString(), 'error')
        })
        .finally(() => {
            tasksSwitchLoading.value = false
        })
}

const tasksSettings = reactive<{
    report_switch: boolean
    action_interval: number
}>({
    report_switch: false,
    action_interval: 1
})

const saveSettings = () => {
    Request(store.basePath + '/plugins/kd_renew_manager/settings', {
        headers: {
            Authorization: store.authorization,
            'Content-Type': 'application/x-www-form-urlencoded'
        },
        method: 'POST',
        body: new URLSearchParams({
            report_switch: tasksSettings.report_switch ? '1' : '0',
            action_interval: tasksSettings.action_interval.toString()
        }).toString()
    }).then((res) => {
        if (res.code !== 200) {
            Notice(res.message, 'error')
            return
        }
        tasksSettings.report_switch = res.data?.report_switch || false
        tasksSettings.action_interval = res.data?.action_interval || 1
        //console.log(res)
    })
}

const loadingTasks = ref<boolean>(false)

const getRenewTasksList = () => {
    loadingTasks.value = true
    Request(store.basePath + '/plugins/kd_renew_manager/list', {
        headers: {
            Authorization: store.authorization
        }
    })
        .then((res) => {
            if (res.code !== 200) {
                Notice(res.message, 'error')
                return
            }
            tasksList.value = res.data || []
            //console.log(res)
        })
        .catch((e) => {
            console.error(e)
            Notice(e.toString(), 'error')
        })
        .finally(() => {
            loadingTasks.value = false
        })
}

const logName = {
    sync: '同步有效期',
    cacnel_top: '执行续期任务', // TODO typo...delete in future
    cancel_top: '执行续期任务'
}

const parseLogs = (log_: string = '') => {
    if (!log_) {
        return []
    }
    return log_
        .split('<br />')
        .map((log) => {
            if (!log || log?.length < 12) {
                return null
            }
            return {
                date: log.slice(0, 10),
                ...Object.fromEntries(
                    log
                        .slice(12)
                        .split(', ')
                        .map((kv) => kv.split(': '))
                        .sort((a, b) => (a[0] > b[0] ? 1 : -1))
                )
            }
        })
        .filter((x) => x)
}

onMounted(() => {
    getRenewTasksList()

    Request(store.basePath + '/plugins/kd_renew_manager/switch', {
        headers: {
            Authorization: store.authorization
        }
    }).then((res) => {
        if (res.code !== 200) {
            Notice(res.message, 'error')
            return
        }
        tasksSwitch.value = res.data
        //console.log(res)
    })

    Request(store.basePath + '/plugins/kd_renew_manager/settings', {
        headers: {
            Authorization: store.authorization
        }
    }).then((res) => {
        if (res.code !== 200) {
            Notice(res.message, 'error')
            return
        }
        tasksSettings.report_switch = res.data?.report_switch || false
        tasksSettings.action_interval = res.data?.action_interval || 1
        //console.log(res)
    })
    nowIntervalHandle = setInterval(() => {
        now.value = Date.now() / 1000
    }, 500)
})
</script>

<template>
    <div class="px-3 py-2">
        <div class="rounded-2xl bg-gray-200 dark:bg-gray-800 p-5 mb-2">
            <ul class="col-span-2 md:col-span-1 list-disc list-inside marker:text-pink-500">
                <li>如果账号在检查期间进行了有效的吧务操作，系统将<span class="font-bold">不会</span>执行任何操作</li>
                <li>每天 <span class="text-pink-500 font-mono">2:00~2:30</span> 停止运行</li>
            </ul>
        </div>
    </div>

    <div class="px-3 py-2">
        <div class="mb-4 flex items-center justify-between gap-3">
            <h3 class="text-xl">任务列表</h3>
            <PluginToggle :checked="tasksSwitch" active-text="续期任务已开启" inactive-text="续期任务已停止" active-aria-label="停止续期任务" inactive-aria-label="开启续期任务" :disabled="tasksSwitchLoading" @click="updateTasksSwitch" />
        </div>

        <div class="my-5 grid grid-cols-6 gap-2 max-w-[48em]">
            <Modal class="col-span-6 sm:col-span-3 lg:col-span-1" title="添加考核任务">
                <template #default>
                    <button class="w-full rounded-2xl border-2 border-gray-300 hover:bg-gray-300 px-4 py-1 hover:text-black transition-colors" title="添加封禁账号">添加账号</button>
                </template>
                <template #container>
                    <div class="my-3">
                        <label for="pid-to-froum-manager">吧主账号</label>
                        <select id="pid-to-froum-manager" v-model="taskToAdd.pid" class="bg-gray-200 dark:bg-gray-900 dark:text-gray-100 form-select block w-full mt-1 rounded-xl">
                            <option v-for="(name, pid) in pidNameKV" :key="pid" :value="pid">{{ name }}</option>
                        </select>
                    </div>

                    <div class="my-3">
                        <label for="froum-name">贴吧名称</label>
                        <input id="froum-name" class="form-input bg-gray-200 dark:bg-gray-900 w-full rounded-xl mt-1" type="text" v-model="taskToAdd.fname" placeholder="输入贴吧名（不带末尾吧字）" />
                        <span class="text-sm my-1">{{ isManagerMessage }}</span>
                    </div>

                    <div class="my-3">
                        <label for="end-date">帖子 ID</label>
                        <p class="text-sm my-1">
                            通过对
                            <span v-if="!taskToAdd.tid" class="inline-block my-1 underline break-all" target="_blank">https://tieba.baidu.com/p/${tid}</span>
                            <NuxtLink v-else :to="'https://tieba.baidu.com/p/' + taskToAdd.tid" class="inline-block my-1 underline break-all" target="_blank">https://tieba.baidu.com/p/{{ taskToAdd.tid }}</NuxtLink>
                            进行吧务操作重置倒计时，请选择可靠可信的帖子
                        </p>

                        <input id="end-date" class="form-input bg-gray-200 dark:bg-gray-900 dark:[color-scheme:dark] w-full rounded-xl" type="text" v-model="taskToAdd.tid" placeholder="tid" />
                    </div>

                    <button class="px-3 py-1 rounded-lg my-2 bg-sky-500 hover:bg-sky-600 dark:hover:bg-sky-400 text-gray-100 transition-colors" @click="addTask">保存</button>
                </template>
            </Modal>
        </div>
        <div v-if="loadingTasks" class="w-full h-32 rounded-xl bg-gray-200 dark:bg-gray-800 animate-pulse"></div>
        <template v-else>
            <div class="relative my-3 overflow-hidden rounded-xl bg-gray-200 dark:bg-gray-800" v-for="task in tasksList" :key="task.pid.toString() + '_' + task.fname">
                <div class="absolute inset-x-0 top-0 h-1 overflow-hidden bg-gray-300 dark:bg-gray-700" aria-hidden="true">
                    <div :style="{ width: clamp(Math.ceil((1 - (task.end - now) / (task.end - task.date)) * 100), 0, 100) + '%' }" class="absolute inset-y-0 left-0 bg-sky-500"></div>
                    <div
                        :style="{ width: clamp(Math.ceil((1 - (task.end - task.date - tasksSettings.action_interval * 24 * 60 * 60) / (task.end - task.date)) * 100), 0, 100) + '%' }"
                        v-show="clamp(Math.ceil((1 - (task.end - task.date - tasksSettings.action_interval * 24 * 60 * 60) / (task.end - task.date)) * 100), 0, 100) <= 100"
                        class="absolute top-0 left-0 h-full border-r-4 border-pink-500"
                    ></div>
                </div>
                <div class="relative flex cursor-pointer items-center gap-2 px-3 pb-3 pt-4 transition-colors hover:bg-gray-300 dark:hover:bg-gray-700 sm:gap-3 sm:px-4" @click="toggleTaskExpanded(task.id)">
                    <button type="button" class="flex min-w-0 grow items-center gap-2 text-left sm:gap-3" :aria-expanded="isTaskExpanded(task.id)" :aria-controls="'renew-task-details-' + task.id">
                        <span class="min-w-0 grow truncate font-bold">{{ task.fname }}</span>
                        <span class="shrink-0 text-xs sm:text-sm">{{ getPubDate(new Date(task.date * 1000)) }}</span>
                        <div :class="{ 'shrink-0': true, 'text-green-500': task.status === '成功', 'text-pink-500': task.status !== '成功' }">
                            <uno-icon v-if="task.status === '成功'" class="i-bi:check-circle-fill" :title="task.status" :aria-label="task.status" />
                            <uno-icon v-else class="i-bi:exclamation-circle-fill" :title="task.status" :aria-label="task.status" />
                        </div>
                    </button>
                    <div class="flex shrink-0 cursor-auto items-center gap-1" @click.stop>
                        <Modal class="inline-flex" :title="'确认删除考核任务: ' + task.fname + '@' + pidNameKV[task.pid] + ' ？'" :aria-label="'确认删除考核任务: ' + task.fname + '@' + pidNameKV[task.pid] + ' ？'">
                            <template #default>
                                <button type="button" class="rounded-lg bg-pink-500 px-2 py-1 text-sm text-gray-100 transition-colors hover:bg-pink-600 dark:hover:bg-pink-400">删除</button>
                            </template>
                            <template #container>
                                <button class="w-full rounded-lg bg-pink-500 px-3 py-1 text-lg text-gray-100 transition-colors hover:bg-pink-600" @click="deleteTask(task.id)">确认删除</button>
                            </template>
                        </Modal>
                        <Modal class="inline-flex" :title="'@' + pidNameKV[task.pid] + ' 吧主考核任务记录'">
                            <template #default>
                                <button type="button" class="rounded-lg bg-stone-300 px-2 py-1 text-sm text-gray-900 transition-colors hover:bg-gray-400 dark:bg-slate-700 dark:text-gray-100 dark:hover:bg-gray-600" title="日志">日志</button>
                            </template>
                            <template #container>
                                <div class="mb-3 rounded-lg bg-gray-300 px-5 py-3 dark:bg-gray-800" v-for="(log_, i) in parseLogs(task.log)" :key="task.pid.toString() + '_' + task.fid + i">
                                    <h5 class="text-xl font-bold">{{ log_.date }}</h5>
                                    <div class="grid grid-cols-6">
                                        <span class="col-span-6 md:col-span-3" v-for="(logValue, logKey) in log_" v-show="logKey !== 'date'" :key="task.id + i + logKey">
                                            <SvgCheck v-if="logValue === 'done' || logValue === 'skip'" height="1em" width="1em" class="mr-1 inline-block -mt-0.5" />
                                            <SvgCross v-else height="1em" width="1em" class="mr-1 inline-block -mt-0.5" />
                                            <span>{{ logName[logKey] + (logValue === 'skip' ? '（跳过）' : '') }}</span>
                                        </span>
                                    </div>
                                </div>
                            </template>
                        </Modal>
                    </div>
                </div>
                <div v-show="isTaskExpanded(task.id)" :id="'renew-task-details-' + task.id" class="px-3 pb-4 sm:px-4">
                    <p class="mb-3 rounded-lg bg-gray-100/80 p-3 text-sm text-gray-600 dark:bg-gray-900/60 dark:text-gray-300"><span class="font-semibold text-gray-800 dark:text-gray-100">预计剩余：</span>{{ Eta(now, task.end) }}</p>
                    <dl class="grid grid-cols-1 gap-2 sm:grid-cols-2 lg:grid-cols-3">
                        <div class="min-w-0 rounded-lg bg-gray-100/80 p-3 dark:bg-gray-900/60">
                            <dt class="mb-1 text-xs text-gray-600 dark:text-gray-400">吧主账号</dt>
                            <dd class="truncate">
                                <NuxtLink class="block truncate underline-offset-1 hover:underline" :to="'https://tieba.baidu.com/mo/q/bawu/taskinfoview?tbioswk=1&fid=' + task.fid" target="blank">{{ pidNameKV[task.pid] }}</NuxtLink>
                            </dd>
                        </div>
                        <div class="min-w-0 rounded-lg bg-gray-100/80 p-3 dark:bg-gray-900/60">
                            <dt class="mb-1 text-xs text-gray-600 dark:text-gray-400">任务帖子</dt>
                            <dd class="truncate">
                                <NuxtLink class="font-mono hover:underline" :to="'https://tieba.baidu.com/p/' + task.tid" target="blank">{{ task.tid }}</NuxtLink>
                            </dd>
                        </div>
                        <div class="min-w-0 rounded-lg bg-gray-100/80 p-3 dark:bg-gray-900/60">
                            <dt class="mb-1 text-xs text-gray-600 dark:text-gray-400">预计下次检查</dt>
                            <dd class="font-mono">{{ getPubDate(new Date((task.date + tasksSettings.action_interval * 24 * 60 * 60) * 1000)) }}</dd>
                        </div>
                    </dl>
                </div>
            </div>
        </template>
    </div>
    <div class="fixed right-5 2xl:right-[calc(50vw_-_512px_-_2rem_-_1.5rem)] bottom-44" style="z-index: 10000">
        <Modal title="吧主考核续期设置" aria-label="吧主考核续期设置">
            <template #default>
                <button type="button" class="px-3 py-2 cursor-pointer transition-colors duration-150 select-none text-gray-100 bg-sky-500 hover:bg-sky-600 dark:hover:bg-sky-400 rounded-md" aria-label="续期管理设置" title="设置">
                    <uno-icon class="i-bi:gear-fill" />
                </button>
            </template>
            <template #container>
                <div class="space-y-4">
                    <div>
                        <label for="renew-report-switch" class="mb-1 block">添加到每日报告</label>
                        <select id="renew-report-switch" v-model="tasksSettings.report_switch" class="form-select w-full rounded-xl bg-gray-100 dark:bg-gray-900 dark:text-gray-100">
                            <option :value="true">添加</option>
                            <option :value="false">不添加</option>
                        </select>
                    </div>
                    <div>
                        <label for="renew-action-interval" class="mb-1 block">检查间隔（天）</label>
                        <p class="mb-2 text-sm">默认每天检查，适当调大间隔可以避免吧务后台操作记录刷屏</p>
                        <input
                            id="renew-action-interval"
                            type="number"
                            min="1"
                            max="29"
                            class="form-input w-full rounded-xl bg-gray-100 placeholder-slate-400 contrast-more:border-slate-400 contrast-more:placeholder-slate-500 dark:bg-gray-900 dark:text-gray-100 dark:[color-scheme:dark]"
                            v-model="tasksSettings.action_interval"
                        />
                    </div>
                    <button class="rounded-lg bg-sky-500 px-3 py-1 text-gray-100 transition-colors hover:bg-sky-600 dark:hover:bg-sky-400" @click="saveSettings">保存</button>
                </div>
            </template>
        </Modal>
    </div>
    <SyncModule :loading="loading" :callback="getRenewTasksList" />
</template>
