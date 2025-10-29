<template>
  <div class="w-full flex-col items-center justify-center bg-white-900 ">
    <div id="EmployeeTable" class="w-full max-w-2xl bg-blue-200 rounded-xl shadow-lg p-8">
      
      <table class="w-full items-center border-bold border border-gray-300">
        <thead class="bg-gray-200">
          <tr>
            <th class="border  bg-purple-200 border-gray-300 px-4 py-2">Name</th>
            <th class="border bg-blue-500 border-gray-300 px-4 py-2">Email</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="employee in employees" :key="employee.id" class="hover:bg-gray-100">
            <td class="border border-gray-300 px-4 py-2">{{ employee.name }}</td>
            <td class="border border-gray-300 px-4 py-2">{{ employee.email }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  name: "EmployeeTable",
  props: {
    employees: Array
  }
}
</script>

<style>
</style>
