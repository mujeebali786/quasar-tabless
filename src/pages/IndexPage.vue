<template>
  <MyComponent
    :rows="Rows"
    :columns="Columns"
    :btns="btns"
    @view="Showdata"
    @delete="deletefunc"
    @edit="editfunc"
    title="Table"
  />

  <q-dialog
    v-model="showpopup"
    persistent
    transition-show="scale"
    transition-hide="scale"
  >
    <q-card class="" style="width: 300px">
      <q-card-section>
        <div class="text-h6 text-center text-black">Leave Request</div>
      </q-card-section>
      <q-card-section>
        <span class="text-center text-black">Table Desert:</span>
        <div class="float-right">{{ selectrow.name }}</div>
      </q-card-section>
      <q-card-section class="q-py-sm">
        <span class="text-center text-black">Table Calories:</span>
        <div class="float-right">{{ selectrow.calories }}</div>
      </q-card-section>
      <q-card-section class="q-pb-sm">
        <span class="text-center text-black">Table Fats:</span>
        <div class="float-right">{{ selectrow.fat }}</div>
      </q-card-section>
      <q-card-section>
        <span class="text-center text-black">Table Carbs:</span>
        <div class="float-right">{{ selectrow.carbs }}</div>
      </q-card-section>
      <q-card-actions class="float-right q-py-md q-px-md">
        <q-btn class="bg-blue text-white" label="close" v-close-popup />
      </q-card-actions>
    </q-card>
  </q-dialog>

  <q-dialog
    v-model="deletedialog"
    persistent
    transition-show="scale"
    transition-hide="scale"
    >
    <q-card class="" style="width: 300px">
      <q-card-section>
        <div class="text-h6 text-center text-black q-py-none">
          Do you want to delete
        </div>
      </q-card-section>
      <q-card-actions class="float-right q-py-md q-px-md">
        <q-btn
          class="bg-blue text-white"
          @click="Delete()"
          label="Yes"
          v-close-popup
        />
        <q-btn class="bg-blue text-white" label="No" v-close-popup />
      </q-card-actions>
    </q-card>
  </q-dialog>

  <q-dialog
    v-model="editpopup"
    persistent
    transition-show="scale"
    transition-hide="scale"
  >
    <q-card class="" style="width: 300px">
      <q-card-section>
        <div class="text-h6 text-center text-black q-py-none">
          Leave Request
        </div>
      </q-card-section>
      <q-card-section class="q-py-none">
        <div class="q-pb-sm text-black">Table Desert:</div>
        <div><input v-model="inputval" type="text" /></div>
        <div class="q-py-sm text-black">Table Calories:</div>
        <div><input v-model="inputval1" type="number" /></div>
        <div class="q-py-sm text-black">Table Fat:</div>
        <div><input v-model="inputval2" type="number" /></div>
        <div class="q-py-sm text-black">Table Carbs:</div>
        <div><input v-model="inputval3" type="number" /></div>
      </q-card-section>
      <q-card-actions class="float-right q-py-md q-px-md">
        <q-btn
          class="bg-blue text-white"
          @click="updatedata()"
          label="update"
          v-close-popup
        />
      </q-card-actions>
    </q-card>
  </q-dialog>

  <q-dialog
    v-model="deletepopup"
    persistent
    transition-show="scale"
    transition-hide="scale"
  >
    <q-card class="" style="width: 300px">
      <q-card-section>
        <div class="text-h6 text-center text-black q-py-none">
         Are you want to delete
        </div>
      </q-card-section>
      <q-card-actions class="float-right q-py-md q-px-md">
        <q-btn
          class="bg-blue text-white"
          @click="Delete()"
          label="Yes"
          v-close-popup
        />
        <q-btn class="bg-blue text-white" label="No" v-close-popup />
      </q-card-actions>
    </q-card>
  </q-dialog>
  
</template>

<script setup>
import { ref } from "vue";
import MyComponent from "src/components/MyComponent.vue";
import { useQuasar } from "quasar";
const $q = useQuasar();

let showpopup = ref(false);
let deletedialog = ref(false);
let inputval = ref("");
let inputval1 = ref("");
let inputval2 = ref("");
let inputval3 = ref("");
let editpopup = ref(false);
let deletepopup = ref(false);
let selectrow = ref("");
let Rows = ref([]);
let StorIndex = ref("");

function Showdata(prop) {
  console.log(prop,'prop');
  showpopup.value = true;
  selectrow.value = $q.screen.lt.md ? prop : prop.row;
}

function deletefunc(prop,index) {
  if ($q.screen.lt.md) {
    deletepopup.value = true;
    StorIndex.value = index;
    console.log("fhgfhjgfh", StorIndex.value); 
  } else {
    deletedialog.value = true;
    // Rows.value.splice(prop.rowIndex, 1);
    // console.log(prop.rowIndex);
    StorIndex.value = prop.rowIndex;
  }
}
// function deletefunction(){
//   console.log(StorIndex.value,'index');
//   Rows.value.splice(StorIndex.value, 1);
// }
function Delete() {
  console.log("ltmd", StorIndex.value)
  Rows.value.splice(StorIndex.value, 1);
}

function editfunc(prop) {
  editpopup.value = true;
  selectrow.value = $q.screen.lt.md ? prop : prop.row;
  inputval.value = selectrow.value.name;
  inputval1.value = selectrow.value.calories;
  inputval2.value = selectrow.value.fat;
  inputval3.value = selectrow.value.carbs;
}

function updatedata() {
  selectrow.value.name = inputval.value;
  selectrow.value.calories = inputval1.value;
  selectrow.value.fat = inputval2.value;
  selectrow.value.carbs = inputval3.value;
}

const btns = [
  {
    label: "view",
    event: "view",
    icon: "visibility",
  },
  {
    label: "delete",
    event: "delete",
    icon: "delete",
  },
  {
    label: "edit",
    event: "edit",
    icon: "edit",
  },
];

const Columns = [
  {
    name: "desc",
    required: true,
    label: "Dessert",
    align: "left",
    field: (row) => row.name,
    format: (val) => `${val}`,
    sortable: true,
  },
  {
    name: "calories",
    align: "center",
    label: "Calories",
    field: "calories",
    sortable: true,
  },
  { name: "fat", label: "Fat (g)", field: "fat", sortable: true },
  { name: "carbs", label: "Carbs (g)", field: "carbs", sortable: true },
  { name: "action", label: "Action", field: "action", align: "center" },
];
Rows.value = [
  {
    name: "Frozen ",
    calories: 1.9,
    fat: 6.0,
    carbs: 24,
  },
  {
    name: "Ice cream",
    calories: 23.7,
    fat: 9.0,
    carbs: 37,
  },
  {
    name: "Eclair",
    calories: 262,
    fat: 16.0,
    carbs: 23,
  },
  {
    name: "Cupcake",
    calories: 0.5,
    fat: 3.7,
    carbs: 67,
  },
  {
    name: "Gingerbread",
    calories: 356,
    fat: 16.0,
    carbs: 49,
  },
  {
    name: "Jelly bean",
    calories: 375,
    fat: 0.0,
    carbs: 94,
  },
  {
    name: "Lollipop",
    calories: 392,
    fat: 0.2,
    carbs: 98,
  },
  {
    name: "Honeycomb",
    calories: 408,
    fat: 3.2,
    carbs: 87,
  },
  {
    name: "Donut",
    calories: 452,
    fat: 25.0,
    carbs: 51,
  },
  {
    name: "KitKat",
    calories: 518,
    fat: 26.0,
    carbs: 65,
  },
];
</script>

<style scoped>
</style>
