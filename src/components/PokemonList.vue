<script setup>
    const pokemones = [
        {id: 1, name: 'Pikachu', type: 'Electrico'},
        {id: 2, name: 'Charmander', type: 'Fuego'},
        {id: 3, name: 'Squirtle', type: 'Agua'},
        {id: 4, name: 'Bulbasaur', type: 'Planta'},
    ]
</script>

<template>
    <h1>Lista de pokemones</h1><br>
<table class="table">
  <thead>
    <tr>
      <th scope="col">N</th>
      <th scope="col">Nombre</th>
      <th scope="col">Tipo</th>
    </tr>
  </thead>
  <tbody class="table-group-divider">
    <tr v-for="(pokemon, index) in pokemones" :key="index">
      <td> {{ pokemon.id }}</td>
      <td> {{ pokemon.name }}</td>
      <td> {{ pokemon.type }}</td>
    </tr>
  </tbody>
</table>
</template>

<style scoped>

</style>