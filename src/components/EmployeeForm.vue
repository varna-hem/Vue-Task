<template>

    <div id="EmployeeForm">
      <form>
        <label for="name">Name</label>
        <input type="text" id="name" name="name">
        <label for="email">Email</label>
        <input type="email" id="email" name="email">
        <button type="submit">Add Employee</button>
      </form>
    </div>
    
</template>

<script>
export default {
  name: "EmployeeForm"
}   
</script>

<style scoped>

</style>
