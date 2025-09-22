<script setup>
import { ref } from "vue";

const products = ref([
  {
    id: "p1",
    name: "珍珠奶茶",
    description: "香濃奶茶搭配QQ珍珠",
    price: 50,
    stock: 20,
  },
  {
    id: "p2",
    name: "冬瓜檸檬",
    description: "清新冬瓜配上新鮮檸檬",
    price: 45,
    stock: 18,
  },
  {
    id: "p3",
    name: "翡翠檸檬",
    description: "綠茶與檸檬的完美結合",
    price: 55,
    stock: 34,
  },
  {
    id: "p4",
    name: "四季春茶",
    description: "香醇四季春茶，回甘無比",
    price: 45,
    stock: 10,
  },
  {
    id: "p5",
    name: "阿薩姆奶茶",
    description: "阿薩姆紅茶搭配香醇鮮奶",
    price: 50,
    stock: 25,
  },
  {
    id: "p6",
    name: "檸檬冰茶",
    description: "檸檬與冰茶的清新組合",
    price: 45,
    stock: 20,
  },

  {
    id: "p7",
    name: "芒果綠茶",
    description: "芒果與綠茶的獨特風味",
    price: 55,
    stock: 18,
  },
  {
    id: "p8",
    name: "抹茶拿鐵",
    description: "抹茶與鮮奶的絕配",
    price: 60,
    stock: 20,
  },
]);

const currentIndex = ref(-1);
const currentEditedName = ref("");

const increaseStock = (product) => {
  product.stock = product.stock + 1;
};

const decreaseStock = (product) => {
  product.stock = product.stock - 1;
};

const editName = (product) => {
  currentEditedName.value = product.name;
  currentIndex.value = products.value.findIndex((p) => p.id === product.id);
};

const submitName = (product) => {
  product.name = currentEditedName.value;
  currentIndex.value = -1;
};
</script>

<template>
  <table>
    <thead>
      <tr>
        <th scope="col">品項</th>
        <th scope="col">描述</th>
        <th scope="col">價格</th>
        <th scope="col">庫存</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="product in products" :key="product.id">
        <td
          v-if="currentIndex !== products.indexOf(product)"
          @click="editName(product)"
        >
          {{ product.name }}
        </td>
        <td v-else-if="currentIndex === products.indexOf(product)">
          <input v-model="currentEditedName" />
          <button @click="submitName(product)">確定</button>
        </td>
        <td>
          <small>{{ product.description }}</small>
        </td>
        <td>{{ product.price }}</td>
        <td>
          <button @click="decreaseStock(product)">-</button>{{ product.stock
          }}<button @click="increaseStock(product)">+</button>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
