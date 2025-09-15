<!-- TableData.vue -->
<template>
    <DataTable ref="table" :options="mergedOptions" :ajax="ajaxData" class="display" :columns="columns" width="100%">
        <thead>
        <tr>
            <slot name="table-headers"></slot>
        </tr>
        </thead>
        <template v-for="index in max" #[`column-${index}`]="props" :key="index">
            <slot :name="`column-${index}`" v-bind="props">
                {{ props.rowData[index] }}
            </slot>
        </template>
    </DataTable>
</template>

<style>
@import 'datatables.net-dt/css/dataTables.dataTables.css';
</style>

<script setup lang="ts">
import { computed, ref, reactive, onMounted } from 'vue';
import DataTable from 'datatables.net-vue3';
import DataTablesCore from 'datatables.net-dt';
DataTable.use(DataTablesCore);
import axios from 'axios';
import pdfMake from 'pdfmake/build/pdfmake';
import * as pdfFonts from "./vfs_fonts";
pdfMake.vfs = pdfFonts.default;

import 'datatables.net-buttons-dt';
import 'datatables.net-buttons/js/buttons.colVis.mjs';
import 'datatables.net-buttons/js/buttons.html5.mjs';
import 'datatables.net-buttons/js/buttons.print.mjs';
import 'datatables.net-fixedcolumns-dt';
import 'datatables.net-fixedheader-dt';
import 'datatables.net-responsive-dt';
import 'datatables.net-select-dt';

// ✅ Proper fix for JSZip
import JSZip from 'jszip';
window.JSZip = JSZip;

const table = ref();
const current_key = ref(null)
const props = defineProps({
    ajaxUrl: { type: String, required: false, default: null },
    parameters: { type: Object, required: false, default: () => ({}) },
    data: { type: Array, required: false, default: () => [] },
    options: {
        type: Object,
        default: () => ({
            processing: true,
            serverSide: true,
            searching: true,
            pageLength: 10,
            responsive: false,
            scrollX: true,
            pagingType: 'full_numbers',
            searchDelay: 500,
        }),
    },
    max: { type: Number, required: true },
    columns: { type: Array, required: false, default: () => [] },
});

const emit = defineEmits(['data-loaded']);
const cache = reactive({});

const getCacheKey = (data: any) => {
    if (!data || typeof data !== 'object') {
        return `invalid_${Date.now()}`;
    }
    const { start = 0, length = 10, order = [{}], 'search[value]': searchValue = '' } = data;
    const sortBy = order[0]?.column ?? 0;
    const sortDir = order[0]?.dir || 'asc';
    const normalizedSearch = typeof searchValue === 'string' && searchValue.trim() !== '' ? searchValue.trim().toLowerCase() : 'nosearch';

    // Only include relevant fields for the cache key
    const allowedKeys = ['CurriculumID', 'Prerequisite', 'Corequisite'];
    const filteredParams: Record<string, any> = {};
    for (const key of allowedKeys) {
        if (props.parameters[key] !== undefined) {
            filteredParams[key] = props.parameters[key];
        }
    }
    const paramStr = JSON.stringify(filteredParams, Object.keys(filteredParams).sort());

    const key = `${start}_${length}_${sortBy}_${sortDir}_${normalizedSearch}_${paramStr}`;
    // console.log('getCacheKey:', { start, length, sortBy, sortDir, normalizedSearch, paramStr, key, data });
    current_key.value = key;
    return key;
};

const ajaxData = computed(() => {
    if (props.ajaxUrl) {
        return (data: any, callback: (response: any) => void, settings: any) => {
            // Sync search[value] with DataTables search input
            const currentSearch = table.value?.dt ? table.value.dt.search() : '';
            data['search[value]'] = currentSearch || '';
            data['search[regex]'] = 'false';

            const cacheKey = getCacheKey(data);
            // console.log('AJAX cacheKey', cacheKey, 'data', data, 'props.parameters', props.parameters, 'cache exists:', !!cache[cacheKey], 'cache:', cache);

            // Serve from cache if available
            if (cache[cacheKey] && data['search[value]'] === cache[cacheKey].searchValue) {
                callback({
                    draw: data.draw || 1,
                    recordsTotal: cache[cacheKey].total,
                    recordsFiltered: cache[cacheKey].filtered,
                    data: cache[cacheKey].data,
                });
                emit('data-loaded', data);
                // emit('data-loaded', cache[cacheKey]);
                return;
            }

            // Prepare columnsParams for server fetch
            const columnsParams: Record<string, any> = {};
            if (data.columns) {
                data.columns.forEach((col: any, i: number) => {
                    columnsParams[`columns[${i}][data]`] = col.data ?? i;
                    columnsParams[`columns[${i}][name]`] = col.name || '';
                    columnsParams[`columns[${i}][searchable]`] = col.searchable ? 'true' : 'false';
                    columnsParams[`columns[${i}][orderable]`] = col.orderable ? 'true' : 'false';
                    columnsParams[`columns[${i}][search][value]`] = col.search?.value || '';
                    columnsParams[`columns[${i}][search][regex]`] = col.search?.regex || 'false';
                });
            }

            // If not cached, fetch from server
            axios
                .get(props.ajaxUrl, {
                    params: {
                        draw: data.draw || 1,
                        start: data.start || 0,
                        length: data.length || 10,
                        'search[value]': data['search[value]'] ? data['search[value]'].trim() : '',
                        'search[regex]': data['search[regex]'] || 'false',
                        'order[0][column]': data.order && data.order[0]?.column !== undefined ? data.order[0].column : 0,
                        'order[0][dir]': data.order && data.order[0]?.dir ? data.order[0].dir : 'asc',
                        ...columnsParams,
                        _: Date.now(),
                        ...props.parameters,
                    },
                })
                .then((response) => {
                    const parsedData = response.data;
                    if (!parsedData.recordsTotal || !parsedData.recordsFiltered || !Array.isArray(parsedData.data)) {
                        callback({ draw: data.draw || 1, recordsTotal: 0, recordsFiltered: 0, data: [] });
                        return;
                    }

                    cache[cacheKey] = {
                        total: parsedData.recordsTotal,
                        filtered: parsedData.recordsFiltered,
                        data: parsedData.data,
                        searchValue: data['search[value]'],
                    };
                    // emit('data-loaded', cache[cacheKey]);
                    emit('data-loaded', response.data);
                    callback({
                        draw: data.draw || 1,
                        recordsTotal: parsedData.recordsTotal,
                        recordsFiltered: parsedData.recordsFiltered,
                        data: parsedData.data,
                    });
                })
                .catch((error) => {
                    callback({ draw: data.draw || 1, recordsTotal: 0, recordsFiltered: 0, data: [] });
                });
        };
    }
    return null;
});

const mergedOptions = computed(() => {
    const defaultOptions = {
        ...props.options,
        data: props.data,
        deferRender: true,
    };
    if (!props.ajaxUrl) {
        return { ...defaultOptions, serverSide: false, processing: false };
    }
    return defaultOptions;
});

onMounted(() => {
    if (table.value?.dt) {
        table.value.dt.on('preXhr.dt', (e, settings, data) => {
            // console.log('Pre-XHR data:', JSON.stringify(data, null, 2));
        });
        table.value.dt.on('error.dt', (e, settings, techNote, message) => {
            // console.error('DataTables error:', message, techNote);
        });
        table.value.dt.on('search.dt', (e, settings) => {
            // console.log('Search event triggered:', settings.oPreviousSearch, 'Current search:', table.value.dt.search());
        });
        table.value.dt.on('preDraw.dt', (e, settings) => {
            // console.log('Pre-draw triggered:', settings.oPreviousSearch);
        });
    }
});

defineExpose({
    clear: () => {
        Object.keys(cache).forEach((key) => delete cache[key]);
        if (table.value?.dt && props.ajaxUrl) {
            table.value.dt.ajax.reload();
        }
    },
    reload: () => {
        if (table.value?.dt) {
            if (props.ajaxUrl) {
                table.value.dt.ajax.reload();
            } else {
                table.value.dt.clear().rows.add(props.data).draw();
            }
        } else {
            console.error("Table reference not found or not initialized.");
        }
    },
    clearCache: () => {
        Object.keys(cache).forEach((key) => delete cache[key]);
        if (table.value?.dt && props.ajaxUrl) {
            table.value.dt.ajax.reload();
        }
    },
    append: (newData, sortKeys = [], specificSort = {}, key = null) => {
        const cacheKey = key || current_key.value;
        // console.log('APPEND cacheKey', cacheKey, 'current_key.value', current_key.value, 'props.parameters', props.parameters);
        if (!cacheKey || !cache[cacheKey]) {
            // Auto-initialize the cache entry if it doesn't exist
            cache[cacheKey] = {
                total: 0,
                filtered: 0,
                data: [],
                searchValue: '',
            };
            // Optionally, you can log for debugging
            // console.warn('No cache entry for current key, initializing:', cacheKey);
        }
        const toAppend = Array.isArray(newData) ? newData : [newData];
        cache[cacheKey].data = cache[cacheKey].data.concat(toAppend);

        // Structure check for safety
        if (!('total' in cache[cacheKey]) || !('filtered' in cache[cacheKey]) || !('data' in cache[cacheKey]) || !('searchValue' in cache[cacheKey])) {
            // console.error('Cache structure corrupted for key:', cacheKey, cache[cacheKey]);
        }

        // Sort if sortKeys are provided
        if (Array.isArray(sortKeys) && sortKeys.length > 0) {
            cache[cacheKey].data.sort((a, b) => {
                for (const k of sortKeys) {
                    if (specificSort[k]) {
                        // Use the index in the specificSort array
                        const orderArr = specificSort[k];
                        const aIdx = orderArr.indexOf(a[k]);
                        const bIdx = orderArr.indexOf(b[k]);
                        if (aIdx !== bIdx) return aIdx - bIdx;
                    } else {
                        // Default JS comparison
                        if (a[k] < b[k]) return -1;
                        if (a[k] > b[k]) return 1;
                    }
                }
                return 0;
            });
        }

        // Optionally update totals
        cache[cacheKey].total += toAppend.length;
        cache[cacheKey].filtered += toAppend.length;
        emit('data-loaded', cache);
        if (table.value?.dt) {
            table.value.dt.ajax.reload(null, false);
        }
    },
    delete: (field, value) => {
        let anyRemoved = false;
        Object.keys(cache).forEach(cacheKey => {
            if (!cache[cacheKey] || !Array.isArray(cache[cacheKey].data)) return;
            const beforeLength = cache[cacheKey].data.length;
            cache[cacheKey].data = cache[cacheKey].data.filter(item => item[field] !== value);
            const afterLength = cache[cacheKey].data.length;
            const removed = beforeLength - afterLength;
            if (removed > 0) {
                cache[cacheKey].total -= removed;
                cache[cacheKey].filtered -= removed;
                anyRemoved = true;
            }
        });
        if (anyRemoved) {
            emit('data-loaded', cache);
            if (table.value?.dt) {
                table.value.dt.draw(false);
            }
        }
    },
    update: (field, value, newRow) => {
        let anyUpdated = false;
        Object.keys(cache).forEach(cacheKey => {
            if (!cache[cacheKey] || !Array.isArray(cache[cacheKey].data)) return;
            cache[cacheKey].data.forEach((item, idx, arr) => {
                if (item[field] === value) {
                    arr[idx] = { ...newRow };
                    anyUpdated = true;
                }
            });
        });
        if (anyUpdated) {
            emit('data-loaded', cache);
            if (table.value?.dt) {
                table.value.dt.ajax.reload(null, false);
            }
        }
    },
    updateByIndex: (field, value, newRow) => {
        // Flag to check if any data was updated.
        let anyUpdated = false;

        // Iterate through all cached data sources.
        Object.keys(cache).forEach(cacheKey => {
            // Ensure the data exists and is an array before proceeding.
            if (!cache[cacheKey] || !Array.isArray(cache[cacheKey].data)) {
                return;
            }

            // Use a standard for loop to allow for early break if a match is found.
            for (let i = 0; i < cache[cacheKey].data.length; i++) {
                const item = cache[cacheKey].data[i];

                // Check if the item has the specified field and if its value matches the provided value.
                if (item && item[field] === value) {
                    // If a match is found, replace the item with the new row data.
                    // Using a spread operator creates a new object, which can be useful for reactivity.
                    cache[cacheKey].data[i] = { ...newRow };
                    anyUpdated = true;
                    // Since we found a match and updated it, we can break the loop for efficiency.
                    break;
                }
            }
        });

        // If an update occurred, emit the 'data-loaded' event and reload the DataTable.
        if (anyUpdated) {
            emit('data-loaded', cache);
            // Safely check if 'table.value' and its 'dt' property exist before reloading.
            if (table.value?.dt) {
                table.value.dt.ajax.reload(null, false);
            }
        }
    }
});
</script>

<style>
@import url('datatables.net-dt');
@import url('datatables.net-fixedcolumns-dt');
@import url('datatables.net-fixedheader-dt');
@import url('datatables.net-responsive-dt');
</style>
