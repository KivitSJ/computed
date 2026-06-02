<script setup>
import { ref, computed } from 'vue'
const people = ref([
  { name: 'Jan', age: 12 },
  { name: 'Piet', age: 15 },
  { name: 'Hendrik', age: 9 },
  { name: 'Eva', age: 20 },
  { name: 'Talitha', age: 30 },
  { name: 'Iris', age: 18 },
])
const newName = ref()
const newAge = ref()
const adults = computed(() => {
  return people.value.filter((person) => person.age >= 18)
})
const totalPeople = computed(() => {
  return people.value.length
})
const numberOfChildren = computed(() => {
  return people.value.filter((person) => person.age < 18).length
})

const addPerson = () => {
  if (!newName.value || !newAge.value) {
    console.log(newName, newAge)
    alert('You must enter a name and age')
    return
  }
  people.value.push({ name: newName.value, age: newAge.value })
  newName.value = ''
  newAge.value = ''
  return
}
</script>

<template>
  <table>
    <thead>
      <tr>
        <th>People</th>
        <th></th>
      </tr>
      <tr>
        <th>Name</th>
        <th>Age</th>
      </tr>
    </thead>
    <tr v-for="person in people" :key="person.name">
      <td>{{ person.name }}</td>
      <td>{{ person.age }}</td>
    </tr>
  </table>
  <table>
    <thead>
      <tr>
        <th>Adults</th>
        <th></th>
      </tr>
      <tr>
        <th>Name</th>
        <th>Age</th>
      </tr>
    </thead>
    <tr v-for="adult in adults" :key="adult.name">
      <td>{{ adult.name }}</td>
      <td>{{ adult.age }}</td>
    </tr>
  </table>
  Name: <input v-model="newName" /> Age: <input v-model.number="newAge" />
  <button @click="addPerson">Add Person</button>
  <br />
  <p>Total people: {{ totalPeople }}</p>
  <p>Total children: {{ numberOfChildren }}</p>
</template>

<style scoped>
table {
  margin: 1rem;
}

th,
td {
  text-align: left;
}
</style>
