<template>
  <div>
    <h2 class="mb-4">{{ $t('plugin_backup_restore.title') }}</h2>
    <v-skeleton-loader v-if="loading" :loading="true" type="card" />
    <div v-else style="margin-bottom: 80px">

      <v-alert v-if="!backupInfo.config_found" type="warning" class="mb-4">
        <div class="font-weight-medium">{{ $t('plugin_backup_restore.backup_not_found') }}</div>
        <div class="text-body-2 mt-1">{{ $t('plugin_backup_restore.backup_not_found_hint') }}</div>
      </v-alert>

      <v-alert v-if="backupRunning" type="info" class="mb-4" :text="$t('plugin_backup_restore.backup_running')" />

      <template v-if="backupInfo.config_found">

        <!-- Appdata Restore -->
        <v-card class="mb-4 pa-0">
          <v-card-title class="d-flex align-center">
            <v-icon class="mr-2">mdi-folder-multiple</v-icon>
            <span>{{ $t('plugin_backup_restore.appdata_restore') }}</span>
          </v-card-title>
          <v-card-text>
            <v-row>
              <v-col cols="12" md="6">
                <v-text-field
                  :model-value="backupInfo.appdata_source"
                  :label="$t('plugin_backup_restore.source')"
                  :hint="$t('plugin_backup_restore.source_hint')"
                  persistent-hint
                  readonly
                  disabled
                ></v-text-field>
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field
                  :model-value="backupInfo.appdata_destination"
                  :label="$t('plugin_backup_restore.backup_location')"
                  :append-inner-icon="backupInfo.appdata_destination_exists ? '' : 'mdi-alert'"
                  :color="backupInfo.appdata_destination_exists ? '' : 'error'"
                  :hint="backupInfo.appdata_destination_exists ? '' : $t('plugin_backup_restore.location_not_accessible')"
                  persistent-hint
                  readonly
                  disabled
                ></v-text-field>
              </v-col>
            </v-row>

            <v-row class="align-center" no-gutters>
              <v-col cols="12" md="5">
                <v-select
                  v-model="selectedDate"
                  :items="availableDates"
                  item-value="value"
                  item-title="title"
                  :label="$t('plugin_backup_restore.backup_date')"
                  class="mt-2"
                  @update:model-value="onDateChange"
                ></v-select>
              </v-col>
              <v-col cols="auto" class="ml-2">
                <v-btn variant="tonal" color="primary" :loading="datesLoading" @click="fetchDates()">
                  <v-icon start>mdi-refresh</v-icon>
                  {{ $t('plugin_backup_restore.refresh') }}
                </v-btn>
              </v-col>
            </v-row>

            <div v-if="availableDates.length === 0" class="text-medium-emphasis text-body-2">
              {{ $t('plugin_backup_restore.no_dates') }}
            </div>

            <template v-if="selectedDate">
              <v-divider class="my-4"></v-divider>
              <span class="text-subtitle-1 font-weight-medium">{{ $t('plugin_backup_restore.archives') }}</span>
              <div class="mt-2">
                <v-checkbox
                  v-model="allArchivesSelected"
                  :label="$t('plugin_backup_restore.all')"
                  hide-details
                  class="mt-0 mb-2"
                ></v-checkbox>
                <v-chip-group v-if="appdataArchives.length > 0" v-model="selectedArchives" column multiple>
                  <v-chip
                    v-for="archive in appdataArchives"
                    :key="archive.name"
                    :value="archive.name"
                    filter
                    variant="outlined"
                  >
                    <v-icon start :icon="archive.name.endsWith('.gz') ? 'mdi-file-archive' : 'mdi-file'" />
                    {{ archive.name }} ({{ formatSize(archive.size) }})
                  </v-chip>
                </v-chip-group>
                <div v-else-if="!archivesLoading" class="text-grey text-body-2 mt-1">
                  {{ $t('plugin_backup_restore.no_archives') }}
                </div>
              </div>
            </template>

            <template v-if="appdataState && appdataRestoring">
              <v-divider class="my-4"></v-divider>
              <v-progress-linear
                :model-value="(appdataState.done / (appdataState.total || 1)) * 100"
                :indeterminate="appdataState.total <= 1"
                color="primary"
                rounded
                class="mb-1"
              ></v-progress-linear>
              <div class="text-caption text-medium-emphasis">
                {{ $t('plugin_backup_restore.restore_progress', { current: appdataState.current, total: appdataState.total, name: appdataState.current_archive }) }}
              </div>
              <v-sheet ref="appdataLogBox" color="surface-variant" class="pa-2 mt-2 rounded" style="max-height: 160px; overflow-y: auto">
                <pre class="text-caption mb-0" style="white-space: pre-wrap; word-break: break-all">{{ appdataLog }}</pre>
              </v-sheet>
            </template>
            <v-alert
              v-if="appdataState && !appdataRestoring && !appdataDismissed && appdataState.status !== 'running'"
              :type="appdataState.status === 'success' ? 'success' : appdataState.status === 'partial' ? 'warning' : 'error'"
              closable
              class="mt-3"
              @click:close="appdataDismissed = true"
            >
              <div>{{ appdataState.status === 'success'
                ? $t('plugin_backup_restore.restore_done', { count: appdataState.done, total: appdataState.total })
                : appdataState.status === 'partial'
                  ? $t('plugin_backup_restore.restore_partial', { count: appdataState.done, total: appdataState.total })
                  : $t('plugin_backup_restore.restore_failed') }}</div>
              <ul v-if="appdataState.errors && appdataState.errors.length" class="text-body-2 mt-1 pl-4">
                <li v-for="(msg, i) in appdataState.errors" :key="i">{{ msg }}</li>
              </ul>
            </v-alert>

            <v-divider class="my-4"></v-divider>
            <div class="d-flex align-center">
              <v-btn
                color="primary"
                rounded
                :disabled="selectedArchives.length === 0 || backupRunning"
                :loading="appdataRestoring"
                @click="openRestoreDialog('appdata')"
              >
                <v-icon start>mdi-restore</v-icon>
                {{ $t('plugin_backup_restore.restore_selected') }}
              </v-btn>
              <span v-if="appdataRestoring" class="ml-4 text-medium-emphasis">{{ $t('plugin_backup_restore.restoring') }}</span>
            </div>
          </v-card-text>
        </v-card>

        <!-- Libvirt Restore -->
        <v-card class="mb-4 pa-0">
          <v-card-title class="d-flex align-center">
            <v-icon class="mr-2">mdi-desktop-classic</v-icon>
            <span>{{ $t('plugin_backup_restore.libvirt_restore') }}</span>
          </v-card-title>
          <v-card-text>
            <v-text-field
              :model-value="backupInfo.libvirt_source"
              :label="$t('plugin_backup_restore.libvirt_source')"
              :append-inner-icon="backupInfo.libvirt_source ? '' : 'mdi-alert'"
              :color="backupInfo.libvirt_source ? '' : 'error'"
              :hint="$t('plugin_backup_restore.libvirt_source_hint')"
              persistent-hint
              readonly
              disabled
              class="mb-4"
            ></v-text-field>
            <v-text-field
              :model-value="backupInfo.libvirt_destination"
              :label="$t('plugin_backup_restore.backup_location')"
              :append-inner-icon="backupInfo.libvirt_destination_exists ? '' : 'mdi-alert'"
              :color="backupInfo.libvirt_destination_exists ? '' : 'error'"
              :hint="backupInfo.libvirt_destination_exists ? '' : $t('plugin_backup_restore.location_not_accessible')"
              persistent-hint
              readonly
              disabled
            ></v-text-field>

            <div class="mt-2">
              <v-btn size="small" variant="tonal" color="primary" :loading="libvirtArchivesLoading" @click="fetchLibvirtArchives()">
                <v-icon start>mdi-refresh</v-icon>
                {{ $t('plugin_backup_restore.refresh') }}
              </v-btn>
              <div class="mt-2">
                <v-radio-group v-if="libvirtArchives.length > 0" v-model="selectedLibvirt" class="mt-2">
                  <v-radio
                    v-for="archive in libvirtArchives"
                    :key="archive.name"
                    :value="archive.name"
                    :label="`${archive.name} (${formatSize(archive.size)})`"
                    color="primary"
                  />
                </v-radio-group>
                <div v-else-if="!libvirtArchivesLoading" class="text-grey text-body-2 mt-1">
                  {{ $t('plugin_backup_restore.no_libvirt_archives') }}
                </div>
              </div>
            </div>

            <template v-if="libvirtState && libvirtRestoring">
              <v-divider class="my-4"></v-divider>
              <v-progress-linear
                :model-value="(libvirtState.done / (libvirtState.total || 1)) * 100"
                :indeterminate="libvirtState.total <= 1"
                color="primary"
                rounded
                class="mb-1"
              ></v-progress-linear>
              <div class="text-caption text-medium-emphasis">
                {{ $t('plugin_backup_restore.restore_progress', { current: libvirtState.current, total: libvirtState.total, name: libvirtState.current_archive }) }}
              </div>
              <v-sheet ref="libvirtLogBox" color="surface-variant" class="pa-2 mt-2 rounded" style="max-height: 160px; overflow-y: auto">
                <pre class="text-caption mb-0" style="white-space: pre-wrap; word-break: break-all">{{ libvirtLog }}</pre>
              </v-sheet>
            </template>
            <v-alert
              v-if="libvirtState && !libvirtRestoring && !libvirtDismissed && libvirtState.status !== 'running'"
              :type="libvirtState.status === 'success' ? 'success' : libvirtState.status === 'partial' ? 'warning' : 'error'"
              closable
              class="mt-3"
              @click:close="libvirtDismissed = true"
            >
              <div>{{ libvirtState.status === 'success'
                ? $t('plugin_backup_restore.restore_done', { count: libvirtState.done, total: libvirtState.total })
                : libvirtState.status === 'partial'
                  ? $t('plugin_backup_restore.restore_partial', { count: libvirtState.done, total: libvirtState.total })
                  : $t('plugin_backup_restore.restore_failed') }}</div>
              <ul v-if="libvirtState.errors && libvirtState.errors.length" class="text-body-2 mt-1 pl-4">
                <li v-for="(msg, i) in libvirtState.errors" :key="i">{{ msg }}</li>
              </ul>
            </v-alert>

            <v-divider class="my-4"></v-divider>
            <div class="d-flex align-center">
              <v-btn
                color="primary"
                rounded
                :disabled="!selectedLibvirt || !backupInfo.libvirt_source || backupRunning"
                :loading="libvirtRestoring"
                @click="openRestoreDialog('libvirt')"
              >
                <v-icon start>mdi-restore</v-icon>
                {{ $t('plugin_backup_restore.restore_libvirt') }}
              </v-btn>
              <span v-if="libvirtRestoring" class="ml-4 text-medium-emphasis">{{ $t('plugin_backup_restore.restoring') }}</span>
            </div>
          </v-card-text>
        </v-card>

      </template>
    </div>

    <!-- Restore confirmation dialog -->
    <v-dialog v-model="restoreDialog" max-width="700" persistent>
      <v-card>
        <v-card-title class="d-flex align-center">
          <v-icon color="warning" class="mr-2">mdi-alert</v-icon>
          <span>{{ $t('plugin_backup_restore.restore_dialog_title') }}</span>
        </v-card-title>
        <v-card-text>
          <v-alert type="error" class="mb-4" :text="$t('plugin_backup_restore.restore_warning')" />

          <div class="text-subtitle-1 font-weight-medium mb-1">{{ $t('plugin_backup_restore.restore_items') }}</div>
          <div v-if="dialogMode === 'appdata'">
            <div style="max-height: 240px; overflow-y: auto">
              <div v-for="item in dialogItems" :key="item.archive" class="text-body-2">
                {{ $t('plugin_backup_restore.replace_target', { archive: item.archive, target: item.target }) }}
              </div>
            </div>
            <div class="mt-3" :class="dialogContainers.length > 0 ? 'text-warning font-weight-medium' : 'text-medium-emphasis text-body-2'">
              {{ dialogContainers.length > 0
                ? $t('plugin_backup_restore.containers_warning', { names: dialogContainers.join(', ') })
                : $t('plugin_backup_restore.containers_hint') }}
            </div>
          </div>
          <div v-else>
            <div class="text-warning font-weight-medium">{{ $t('plugin_backup_restore.libvirt_warning') }}</div>
            <div class="text-body-2 mt-1">{{ $t('plugin_backup_restore.libvirt_archive', { name: selectedLibvirt }) }}</div>
            <div class="text-body-2 mt-1">{{ $t('plugin_backup_restore.libvirt_config_target', { path: backupInfo.libvirt_source }) }}</div>
            <div class="text-medium-emphasis text-body-2 mt-1">{{ $t('plugin_backup_restore.libvirt_disks_hint') }}</div>
          </div>

          <div class="text-medium-emphasis text-body-2 mt-3">
            <template v-if="dialogMode === 'appdata'">
              {{ $t('plugin_backup_restore.archive_count', { count: dialogItems.length }) }}
              ·
            </template>
            {{ $t('plugin_backup_restore.total_size', { size: formatSize(dialogTotalSize) }) }}
            <template v-if="dialogFreeSpace >= 0">
              · {{ $t('plugin_backup_restore.free_space', { size: formatSize(dialogFreeSpace) }) }}
            </template>
          </div>

          <v-checkbox v-model="dialogKeepOld" class="mt-3">
            <template v-slot:label>
              <div>
                <div>{{ $t('plugin_backup_restore.keep_old') }}</div>
                <div class="text-caption text-medium-emphasis">{{ $t('plugin_backup_restore.keep_old_hint') }}</div>
              </div>
            </template>
          </v-checkbox>
        </v-card-text>
        <v-divider />
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" color="onPrimary" @click="restoreDialog = false">{{ $t('plugin_backup_restore.cancel') }}</v-btn>
          <v-btn color="primary" @click="confirmRestore">{{ $t('plugin_backup_restore.confirm_restore') }}</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, nextTick, onMounted, onUnmounted } from 'vue';

const COMMAND = 'mos_backup_restore';

const loading = ref(true);
const appdataRestoring = ref(false);
const libvirtRestoring = ref(false);
const backupRunning = ref(false);

const backupInfo = reactive({
  config_found: false,
  appdata_destination: '',
  appdata_destination_exists: false,
  appdata_source: '',
  libvirt_destination: '',
  libvirt_source: '',
  libvirt_destination_exists: false,
});

const availableDates = ref([]);
const datesLoading = ref(false);
const selectedDate = ref(null);
const appdataArchives = ref([]);
const archivesLoading = ref(false);
const selectedArchives = ref([]);
const libvirtArchives = ref([]);
const libvirtArchivesLoading = ref(false);
const selectedLibvirt = ref('');
const dirContainers = ref({});
const appdataState = ref(null);
const libvirtState = ref(null);
const appdataDismissed = ref(false);
const libvirtDismissed = ref(false);
const appdataLog = ref('');
const libvirtLog = ref('');
const appdataLogBox = ref(null);
const libvirtLogBox = ref(null);

const restoreDialog = ref(false);
const dialogMode = ref('appdata');
const dialogKeepOld = ref(true);
const dialogFreeSpace = ref(-1);

let statusInterval = null;
let appdataPollTimer = null;
let libvirtPollTimer = null;
let appdataPollTimeout = null;
let libvirtPollTimeout = null;

const getAuthHeaders = () => ({
  Authorization: 'Bearer ' + localStorage.getItem('authToken'),
});

const formatSize = (bytes) => {
  const size = Number(bytes) || 0;
  if (size < 1024) return `${size} B`;
  const units = ['KiB', 'MiB', 'GiB', 'TiB'];
  let value = size;
  let unitIndex = -1;
  while (value >= 1024 && unitIndex < units.length - 1) {
    value /= 1024;
    unitIndex++;
  }
  return `${value.toFixed(1)} ${units[unitIndex]}`;
};

const archiveTopDir = (name) => {
  return name.replace(/\.tar(\.gz)?$/, '');
};

const allArchivesSelected = computed({
  get: () => appdataArchives.value.length > 0 && selectedArchives.value.length === appdataArchives.value.length,
  set: (val) => {
    selectedArchives.value = val ? appdataArchives.value.map(a => a.name) : [];
  },
});

const dialogItems = computed(() => {
  if (dialogMode.value === 'appdata') {
    return selectedArchives.value.map(name => ({
      archive: name,
      target: `${backupInfo.appdata_source}/${archiveTopDir(name)}`,
    }));
  }
  return selectedLibvirt.value ? [{ archive: selectedLibvirt.value }] : [];
});

const dialogTotalSize = computed(() => {
  const list = dialogMode.value === 'appdata' ? appdataArchives.value : libvirtArchives.value;
  const selected = dialogMode.value === 'appdata' ? selectedArchives.value : [selectedLibvirt.value];
  return list.filter(a => selected.includes(a.name)).reduce((sum, a) => sum + (Number(a.size) || 0), 0);
});

const dialogContainers = computed(() => {
  const names = new Set();
  for (const item of dialogItems.value) {
    for (const name of dirContainers.value[archiveTopDir(item.archive)] || []) {
      names.add(name);
    }
  }
  return [...names];
});

const stopPolling = (mode) => {
  const runningRef = mode === 'appdata' ? appdataRestoring : libvirtRestoring;
  if (mode === 'appdata') {
    if (appdataPollTimer) {
      clearInterval(appdataPollTimer);
      appdataPollTimer = null;
    }
    if (appdataPollTimeout) {
      clearTimeout(appdataPollTimeout);
      appdataPollTimeout = null;
    }
  } else {
    if (libvirtPollTimer) {
      clearInterval(libvirtPollTimer);
      libvirtPollTimer = null;
    }
    if (libvirtPollTimeout) {
      clearTimeout(libvirtPollTimeout);
      libvirtPollTimeout = null;
    }
  }
  runningRef.value = false;
};

// Mutual exclusion: one running restore per type
watch(appdataRestoring, (val) => {
  if (!val) stopPolling('appdata');
});
watch(libvirtRestoring, (val) => {
  if (!val) stopPolling('libvirt');
});

// Run a command from /usr/bin/plugins through the query API
const runCommand = async (args, timeout, parseJson = false) => {
  const res = await fetch('/api/v1/mos/plugins/query', {
    method: 'POST',
    headers: {
      ...getAuthHeaders(),
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ command: COMMAND, args, timeout, parse_json: parseJson }),
  });
  return res.json();
};

const fetchBackupInfo = async () => {
  try {
    const data = await runCommand(['--backup-info'], 5, true);
    if (data.success && data.output && typeof data.output === 'object') {
      Object.assign(backupInfo, data.output);
    }
  } catch (e) {
    console.error('Failed to fetch backup info:', e);
  }
};

const fetchStatus = async () => {
  try {
    const data = await runCommand(['--status'], 5, true);
    if (data.success && data.output && typeof data.output === 'object') {
      appdataRestoring.value = data.output.appdata === true;
      libvirtRestoring.value = data.output.libvirt === true;
      backupRunning.value = data.output.backup_running === true;
    }
  } catch (e) {
  }
};

const fetchDates = async () => {
  datesLoading.value = true;
  try {
    const data = await runCommand(['--list-dates', backupInfo.appdata_destination], 10, true);
    if (data.success && Array.isArray(data.output)) {
      availableDates.value = data.output.map(d => ({ title: d, value: d }));
      if (!availableDates.value.some(d => d.value === selectedDate.value)) {
        selectedDate.value = availableDates.value.length > 0 ? availableDates.value[0].value : null;
        appdataArchives.value = [];
        selectedArchives.value = [];
        if (selectedDate.value) await fetchAppdataArchives();
      }
    } else {
      availableDates.value = [];
    }
  } catch (e) {
    console.error('Failed to fetch dates:', e);
    availableDates.value = [];
  } finally {
    datesLoading.value = false;
  }
};

const fetchAppdataArchives = async () => {
  archivesLoading.value = true;
  selectedArchives.value = [];
  try {
    const data = await runCommand(['--list-appdata-archives', backupInfo.appdata_destination, selectedDate.value], 15, true);
    if (data.success && Array.isArray(data.output)) {
      appdataArchives.value = data.output;
    } else {
      appdataArchives.value = [];
    }
  } catch (e) {
    console.error('Failed to fetch archives:', e);
    appdataArchives.value = [];
  } finally {
    archivesLoading.value = false;
  }
};

const onDateChange = async () => {
  if (selectedDate.value) await fetchAppdataArchives();
};

const fetchLibvirtArchives = async () => {
  libvirtArchivesLoading.value = true;
  selectedLibvirt.value = '';
  try {
    const data = await runCommand(['--list-libvirt-archives', backupInfo.libvirt_destination], 15, true);
    if (data.success && Array.isArray(data.output)) {
      libvirtArchives.value = data.output;
    } else {
      libvirtArchives.value = [];
    }
  } catch (e) {
    console.error('Failed to fetch libvirt archives:', e);
    libvirtArchives.value = [];
  } finally {
    libvirtArchivesLoading.value = false;
  }
};

// Map appdata directories to running containers with bind mounts on them
const fetchDirContainers = async () => {
  try {
    const data = await runCommand(['--dir-containers'], 30, true);
    if (data.success && data.output && typeof data.output === 'object') {
      dirContainers.value = data.output;
    }
  } catch (e) {
    console.error('Failed to fetch container mapping:', e);
  }
};

// Fetch restore progress states written by the background jobs
const fetchProgress = async () => {
  try {
    const data = await runCommand(['--progress'], 5, true);
    if (data.success && data.output && typeof data.output === 'object') {
      appdataState.value = data.output.appdata || null;
      libvirtState.value = data.output.libvirt || null;
    }
  } catch (e) {
  }
};

const tick = async () => {
  await Promise.all([fetchStatus(), fetchProgress()]);
  if (appdataRestoring.value) await updateLog('appdata');
  if (libvirtRestoring.value) await updateLog('libvirt');
};

const updateLog = async (mode) => {
  try {
    const data = await runCommand(['--log', mode], 5, false);
    const text = typeof data.output === 'string' ? data.output : '';
    if (mode === 'appdata') {
      if (text !== appdataLog.value) {
        appdataLog.value = text;
        await nextTick();
        if (appdataLogBox.value) appdataLogBox.value.scrollTop = appdataLogBox.value.scrollHeight;
      }
    } else {
      if (text !== libvirtLog.value) {
        libvirtLog.value = text;
        await nextTick();
        if (libvirtLogBox.value) libvirtLogBox.value.scrollTop = libvirtLogBox.value.scrollHeight;
      }
    }
  } catch (e) {
  }
};

const openRestoreDialog = async (mode) => {
  dialogMode.value = mode;
  dialogKeepOld.value = true;
  dialogFreeSpace.value = -1;
  if (mode === 'appdata' && backupInfo.appdata_source) {
    try {
      const data = await runCommand(['--free-space', backupInfo.appdata_source], 5, false);
      const free = parseInt(data.output);
      dialogFreeSpace.value = Number.isFinite(free) ? free : -1;
    } catch (e) {
      // Free space check is informational only
    }
  }
  restoreDialog.value = true;
};

const startPolling = (mode) => {
  const runningRef = mode === 'appdata' ? appdataRestoring : libvirtRestoring;

  const timer = setInterval(async () => {
    await tick();
    if (!runningRef.value) {
      stopPolling(mode);
    }
  }, 2000);

  // Timeout after one hour
  const timeout = setTimeout(() => stopPolling(mode), 3600000);

  if (mode === 'appdata') {
    appdataPollTimer = timer;
    appdataPollTimeout = timeout;
  } else {
    libvirtPollTimer = timer;
    libvirtPollTimeout = timeout;
  }
};

const confirmRestore = async () => {
  restoreDialog.value = false;
  const mode = dialogMode.value;
  const keepOld = dialogKeepOld.value ? 'true' : 'false';

  if (mode === 'appdata') {
    appdataRestoring.value = true;
    appdataDismissed.value = false;
    appdataLog.value = '';
    appdataState.value = { status: 'running', done: 0, current: 0, total: selectedArchives.value.length, current_archive: '', errors: [], started: '', finished: '' };
    const args = ['--restore-appdata', '--destination', backupInfo.appdata_destination, '--date', selectedDate.value, '--keep-old', keepOld];
    for (const name of selectedArchives.value) {
      args.push('--archive', name);
    }
    startPolling('appdata');
    try {
      const data = await runCommand(args, 30, false);
      if (data && data.output && data.output.error) {
        appdataRestoring.value = false;
        appdataState.value = null;
        alert(data.output.error);
      }
    } catch (e) {
      appdataRestoring.value = false;
      appdataState.value = null;
      console.error('Failed to start restore:', e);
    }
  } else {
    libvirtRestoring.value = true;
    libvirtDismissed.value = false;
    libvirtLog.value = '';
    libvirtState.value = { status: 'running', done: 0, current: 0, total: 1, current_archive: '', errors: [], started: '', finished: '' };
    const args = ['--restore-libvirt', '--destination', backupInfo.libvirt_destination, '--keep-old', keepOld, '--archive', selectedLibvirt.value];
    startPolling('libvirt');
    try {
      const data = await runCommand(args, 30, false);
      if (data && data.output && data.output.error) {
        libvirtRestoring.value = false;
        libvirtState.value = null;
        alert(data.output.error);
      }
    } catch (e) {
      libvirtRestoring.value = false;
      libvirtState.value = null;
      console.error('Failed to start restore:', e);
    }
  }
};

onMounted(async () => {
  try {
    await fetchBackupInfo();
    await tick();

    if (backupInfo.config_found) {
      await Promise.all([fetchDirContainers(), fetchDates(), fetchLibvirtArchives()]);
      statusInterval = setInterval(tick, 5000);
    }
  } catch (e) {
    console.error('Failed to initialize:', e);
  } finally {
    loading.value = false;
  }
});

onUnmounted(() => {
  if (statusInterval) {
    clearInterval(statusInterval);
    statusInterval = null;
  }
  if (appdataPollTimer) {
    clearInterval(appdataPollTimer);
    appdataPollTimer = null;
  }
  if (libvirtPollTimer) {
    clearInterval(libvirtPollTimer);
    libvirtPollTimer = null;
  }
  if (appdataPollTimeout) {
    clearTimeout(appdataPollTimeout);
    appdataPollTimeout = null;
  }
  if (libvirtPollTimeout) {
    clearTimeout(libvirtPollTimeout);
    libvirtPollTimeout = null;
  }
});
</script>
