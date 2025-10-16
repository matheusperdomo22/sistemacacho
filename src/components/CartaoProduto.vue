<template>
<div class="card card-border bg-base-100 shadow-md m-4 p-0"  >
  <figure>
    <img :src="task.imagem" alt="Produto" class="rounded-2xl"/>

  </figure>
  <div class="card-body">
    <h2 class="card-title">{{ task.nome }}</h2>
    <p>
        {{ task.subtitulo }}
      </p>
      <p>
       Categoria: {{ task.categoria }}
      </p>
      <p>
       U$ {{ task.preco }}
      </p>
      <div class="card-actions justify-end">
      <button class="btn btn-primary">Comprar</button>
    </div>
  </div>
</div>
</template>





<script>
export default {
  name: "Card",
  props: {
    task: {
      id: Number,
      titulo: String,
      subtitulo: String,
      prioridade: String,
      status: Boolean,
    },
  },
};
</script>
