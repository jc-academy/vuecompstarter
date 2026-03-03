<script setup>
  //Importimi i komponenteve
</script>

<template>
  <!--Vendosja e Header-->
  <div class="cardcontainer">
    <!--Vendos Cards sipas deshires-->
  </div>
  <!--Vendosja e Footer-->
</template>

<style>
  *{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  .cardcontainer{
    width: 100%;
    display: grid;
    padding: 10px 0;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    grid-gap: 10px;
    justify-content: center;
  }
</style>

