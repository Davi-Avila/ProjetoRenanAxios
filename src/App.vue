<script setup lang="ts">
import { onMounted, ref } from 'vue';
import type Produto from './models/Produto';
import http from './http';


const lista = ref([] as Produto[])

async function loadlista() {
  const response = await http.get('/produtos')
  lista.value = response.data
}

const produto = ref<Produto>({
  id: 0,
  nome: '',
  preco: 0
})

async function salvarProduto() {

  const response = await http.post('/produtos', produto.value)

}

onMounted(loadlista)

</script>

<template>
  <h2>Área de cadastro</h2>
  <div class="container">
    <div class="row">
      <div class="col">
        <form @submit.prevent="salvarProduto">
          <div class="mb-3">
            <label for="nome" class="form-label">Nome</label>
            <input v-model="produto.nome" type="text" class="form-control" id="nome">
          </div>
          <div class="mb-3">
            <label for="preco" class="form-label">Preço</label>
            <input v-model.number="produto.preco" type="number" class="form-control" id="preco">
          </div>
          <button type="submit" class="btn btn-primary">Enviar</button>
        </form>
      </div>
    </div>
  </div>

  <div class="container">
    <div class="row">
      <div class="column">
        <table class="table">
          <thead>
            <tr>
              <th>Id</th>
              <th>Nome</th>
              <th>Preço</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="p in lista">
              <td>{{ p.id }}</td>
              <td>{{ p.nome }}</td>
              <td>{{ p.preco }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>

</template>

<style scoped></style>
