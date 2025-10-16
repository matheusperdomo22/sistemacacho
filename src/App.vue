<template>
  <Header />
  <Carrosel />
 
  <div class="grid grid-cols-3">
    <Card v-for="task in Lista" :task="task" />
  </div>
  <Rodape />
  
</template>

<script>
import Header from './components/Header.vue'
import Card from './components/CartaoProduto.vue'
import Carrosel from './components/Carrosel.vue'
import Lista from './assets/Lista.json'
import Rodape from './components/Rodape.vue'
 export default{
  nome:"App",
  components:{Header, Card, Carrosel, Rodape},
  data() {
    return {
      Lista,
    };
  },
};
</script>