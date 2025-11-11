<template>
  <div>
    <h2>Cadastrar Item</h2>
    <form @submit.prevent="cadastrar">
      <p>
        <label id="descricaoLabel" for="descricao">Descrição: </label>
        <input type="text" id="descricao" v-model="novoItem.descricao" required />
      </p>
      <p>
        <label id="precoLabel" for="preco">Preço: </label>
        <input
          type="number"
          id="preco"
          v-model.number="novoItem.preco"
          step="0.01"
          min="0"
          required
        />
      </p>
      <p>
        <label id="descontoLabel" for="desconto">Percentual Desconto (%): </label>
        <input
          type="number"
          id="desconto"
          v-model.number="novoItem.percentualDesconto"
          min="0"
          max="100"
        />
      </p>
      <p>
        <label id="listaLabel" for="lista">Lista: </label>
        <select id="lista" v-model="novoItem.lista.id" required>
          <option value="">Selecione uma lista</option>
          <option v-for="lista in listas" :key="lista.id" :value="lista.id">
            {{ lista.descricao }}
          </option>
        </select>
      </p>
      <button type="submit">Cadastrar Item</button>
      <p v-if="mensagem" :class="{ erro: erro, sucesso: !erro }">{{ mensagem }}</p>
    </form>

    <h2>Pesquisar Item</h2>
    <form @submit.prevent="pesquisar">
      <p>
        <label id="listaPesquisaLabel" for="listaPesquisa">Descrição da Lista: </label>
        <input type="text" id="listaPesquisa" v-model="pesquisaLista" required />
      </p>
      <p>
        <label id="precoFinalLabel" for="precoFinal">Preço Final: </label>
        <input
          type="number"
          id="precoFinal"
          v-model.number="pesquisaPrecoFinal"
          step="0.01"
          min="0"
          required
        />
      </p>
      <button type="submit">Pesquisar</button>
      <button type="button" @click="limparPesquisa">Mostrar Todos</button>
    </form>

    <h2>{{ pesquisaAtiva ? 'Resultados da Pesquisa' : 'Itens Cadastrados' }}</h2>
    <table v-if="itens.length > 0">
      <thead>
        <tr>
          <th>Id</th>
          <th>Descrição</th>
          <th>Lista</th>
          <th>Preço Final</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in itens" :key="item.id">
          <td>{{ item.id }}</td>
          <td>{{ item.descricao }}</td>
          <td>{{ item.lista?.descricao }}</td>
          <td>R$ {{ calcularPrecoFinal(item.preco, item.percentualDesconto) }}</td>
        </tr>
      </tbody>
    </table>
    <p v-else>Nenhum registro foi encontrado para os critérios fornecidos</p>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'

interface Lista {
  id: number
  descricao: string
  dataHoraVerificacao?: string
  comentarioVerificacao?: string
}

interface Item {
  id?: number
  descricao: string
  preco: number
  percentualDesconto?: number
  lista: {
    id: number
  }
}

interface ItemResposta {
  id: number
  descricao: string
  preco: number
  percentualDesconto?: number
  lista: Lista
}

const novoItem = ref<Item>({
  descricao: '',
  preco: 0,
  percentualDesconto: undefined,
  lista: { id: 0 },
})

const itens = ref<ItemResposta[]>([])
const listas = ref<Lista[]>([])
const mensagem = ref<string>('')
const erro = ref<boolean>(false)
const pesquisaLista = ref<string>('')
const pesquisaPrecoFinal = ref<number>(0)
const pesquisaAtiva = ref<boolean>(false)

async function cadastrar() {
  try {
    erro.value = false
    mensagem.value = ''

    const itemParaEnviar = {
      descricao: novoItem.value.descricao,
      preco: novoItem.value.preco,
      percentualDesconto: novoItem.value.percentualDesconto || null,
      lista: {
        id: novoItem.value.lista.id,
      },
    }

    await axios.post('item', itemParaEnviar)
    mensagem.value = 'Item cadastrado com sucesso!'

    // Limpar formulário
    novoItem.value.descricao = ''
    novoItem.value.preco = 0
    novoItem.value.percentualDesconto = undefined
    novoItem.value.lista.id = 0

    // Atualizar lista de itens
    await buscarItens()
  } catch (e) {
    erro.value = true
    mensagem.value = 'Erro ao cadastrar item: ' + (e as Error).message
  }
}

async function buscarItens() {
  try {
    itens.value = (await axios.get('item')).data
  } catch (e) {
    console.error('Erro ao buscar itens:', e)
  }
}

async function buscarListas() {
  try {
    listas.value = (await axios.get('lista')).data
  } catch (e) {
    console.error('Erro ao buscar listas:', e)
  }
}

async function pesquisar() {
  try {
    erro.value = false
    mensagem.value = ''

    const response = await axios.get('item/buscar', {
      params: {
        lista: pesquisaLista.value,
        preco: pesquisaPrecoFinal.value,
      },
    })

    itens.value = response.data
    pesquisaAtiva.value = true

    if (itens.value.length === 0) {
      mensagem.value = 'Nenhum registro foi encontrado para os critérios fornecidos'
    } else {
      mensagem.value = `${itens.value.length} item(ns) encontrado(s)`
    }
  } catch (e) {
    erro.value = true
    mensagem.value = 'Erro ao pesquisar itens: ' + (e as Error).message
  }
}

function limparPesquisa() {
  pesquisaLista.value = ''
  pesquisaPrecoFinal.value = 0
  pesquisaAtiva.value = false
  mensagem.value = ''
  buscarItens()
}

function calcularPrecoFinal(preco: number | undefined, desconto: number | undefined): string {
  if (!preco) return '0.00'
  if (!desconto || desconto === 0) return preco.toFixed(2)
  const precoFinal = preco - (preco * desconto / 100)
  return precoFinal.toFixed(2)
}

onMounted(() => {
  buscarItens()
  buscarListas()
})
</script>

