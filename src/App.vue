<script setup>
    import Header from "./components/Header.vue"
    import Card from "./components/Card.vue"
    import Footer from "./components/Footer.vue"
</script>

<template>

  <div class="cardcontainer">

  </div>
  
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
