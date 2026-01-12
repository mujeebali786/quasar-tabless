<template>
  <div class="q-pa-md">
    <q-table :grid="$q.screen.lt.md" flat bordered :title="title" :columns="columns" :rows="rows"
      :card-class="$q.screen.lt.md ? 'bg-purple' : ''" row-key="name" :filter="filter" @row-click="rowclicked"
      :separator="separator">
      <template v-slot:top-right>
        <div class="flex items-center">
        <q-input dense debounce="300" v-model="filter" placeholder="Search">
          <template v-slot:append>
            <q-icon name="search" />
          </template>
        </q-input>
        </div>
      </template>
      <template v-slot:body-cell-action="prop">
        <q-td>
          <q-tr class="flex no-scroll justify-center">
            <q-td v-for="item in btns">
              <q-btn round flat @click="$emit(item.event, prop)" :icon="item.icon" :label="item.label" />
            </q-td>
          </q-tr>
        </q-td>
      </template>
    </q-table>
  </div>
  <q-dialog v-model="RowPopup" persistent transition-show="scale" transition-hide="scale">
    <q-card class="" style="width: 200px">
      <q-tr class="flex justify-center">
        <q-td v-for="item in btns">
          <q-btn round flat @click="$emit(item.event, selectedRow, StoredIndex)" :icon="item.icon" />
        </q-td>
        <q-btn class="bg-blue q-my-md text-white text-caption" label="cancel" v-close-popup />
      </q-tr>
    </q-card>
  </q-dialog>

</template>

<script setup>

import { ref } from 'vue'
import { useQuasar } from 'quasar';
// import { defineEmits } from 'vue';

// Declare emitted events
const emit =  defineEmits(['view', 'delete', 'edit']);
const $q = useQuasar();
let RowPopup = ref(false);
let filter = ref('');
let separator = ref('vertical');
let selectedRow = ref({});
let StoredIndex = ref('')

const prop = defineProps({
  columns: { 
    type: Array,
    requred: true
  },
  rows: { type: Array , required: true},
  btns: { type: Array },
  title: { type: String }
});

function rowclicked(event, row, index) {
  console.log(event,'event');
  
  if ($q.screen.lt.md) {
    RowPopup.value = true;
    selectedRow.value = row;
    StoredIndex.value = index;
    console.log("gsjgfsjf", StoredIndex.value)
    console.log("selectedRow.value", selectedRow.value)

  }
};

</script>


<style scoped>
.q-table th,
.q-table td {
  padding: 0px 16px !important;
  background-color: inherit;
}
</style>