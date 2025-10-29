<template>
  <div class="container mx-auto p-4">
    <h2 class="text-2xl font-bold text-center mb-4">Employee List</h2>
    <EmployeeTable :employees="employees" />
  </div>
</template>

<script>
import EmployeeTable from "./components/EmployeeTable.vue";

export default {
  name: "App",
  components: {
    EmployeeTable,
  },
  data() {
    return{
      employees: [
        {
          id:1,
          name: "Hemvarna",
          email: "hemvarna@gmail.com"
        },
        {
          id:2,
          name: "Subiksha",
          email: "subi@gmail.com"
        }
      ]
        
    }
  }
};
</script>

<style>

</style>
