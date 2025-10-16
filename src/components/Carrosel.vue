<template>
<div class="carousel w-full h-full ">
  <div id="slide1" class="carousel-item relative w-full h-[380px]">
    <img
      src="https://img.freepik.com/fotos-premium/produtos-de-maquiagem-de-luxo-diferentes-em-fundo-rosa-plano-leigo-vista-do-topo_106006-7523.jpg"
      class="w-full h-full object-cover rounded-lg" />
    <div class="absolute left-5 right-5 top-1/2 flex -translate-y-1/2 transform justify-between">
      <a href="#slide4" class="btn btn-circle">❮</a>
      <a href="#slide2" class="btn btn-circle">❯</a>
    </div>
  </div>
  <div id="slide2" class="carousel-item relative w-full h-[380px]">
    <img
      src="https://img.freepik.com/fotos-premium/produtos-de-maquiagem-de-luxo-diferentes-em-fundo-rosa-plano-leigo-vista-do-topo_106006-6326.jpg"
      class="w-full h-full object-cover rounded-lg" />
    <div class="absolute left-5 right-5 top-1/2 flex -translate-y-1/2 transform justify-between">
      <a href="#slide1" class="btn btn-circle">❮</a>
      <a href="#slide3" class="btn btn-circle">❯</a>
    </div>
  </div>
  <div id="slide3" class="carousel-item relative w-full h-[380px]">
    <img
      src="https://img.freepik.com/fotos-premium/cosmeticos-profissionais-de-maquiagem-em-fundo-rosa-flat-lay-com-espaco-de-copia_1040174-1745.jpg"
      class="w-full h-full object-cover rounded-lg" />
    <div class="absolute left-5 right-5 top-1/2 flex -translate-y-1/2 transform justify-between">
      <a href="#slide2" class="btn btn-circle">❮</a>
      <a href="#slide4" class="btn btn-circle">❯</a>
    </div>
  </div>
  <div id="slide4" class="carousel-item relative w-full h-[380px]">
    <img
      src="https://img.freepik.com/fotos-premium/espaco-de-copia-para-promover-tutoriais-de-maquiagem-ou-oficinas-de-beleza_230068-14018.jpg"
      class="w-full h-full object-cover rounded-lg" />
    <div class="absolute left-5 right-5 top-1/2 flex -translate-y-1/2 transform justify-between">
      <a href="#slide3" class="btn btn-circle">❮</a>
      <a href="#slide1" class="btn btn-circle">❯</a>
    </div>
  </div>
</div>
</template>

<script>
export default{
    nome:"Carrosel"
}
</script>