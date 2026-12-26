<template>
  <q-page class="q-pa-md">
    <q-card flat bordered class="cabecalho q-mb-lg">
      <q-card-section class="row items-center q-gutter-md">
        <q-avatar rounded size="52px" color="blue-1" text-color="primary" icon="style" />
        <div class="col">
          <div class="text-caption text-grey-7">Configurações</div>
          <h1 class="text-h5 text-weight-bold q-ma-none">Cartões de chamada</h1>
          <div class="text-grey-7 q-mt-xs">
            Escolha qual cartão toca para o motorista em cada categoria de corrida.
          </div>
        </div>
      </q-card-section>
    </q-card>

    <div class="row q-col-gutter-md q-mb-lg">
      <div v-for="modelo in modelos" :key="modelo.valor" class="col-12 col-sm-4">
        <q-card flat bordered class="cartao full-height">
          <q-card-section>
            <div class="text-subtitle1 text-weight-bold">{{ modelo.nome }}</div>
            <div class="text-caption text-grey-7 q-mb-sm">{{ modelo.descricao }}</div>

            <div class="previa" aria-hidden="true">
              <div v-if="modelo.valor === 'classico'" class="row no-wrap">
                <div class="previa-painel column justify-center text-center">
                  <div class="text-caption">DINHEIRO</div>
                  <div class="previa-valor">15,21</div>
                  <div class="text-caption">R$3,62/km</div>
                </div>
                <div class="col q-pa-sm">
                  <div class="text-caption q-mb-sm">★ 4,86 · 39 corridas</div>
                  <div class="text-caption">● 3 min · Rua Santa Luzia</div>
                  <div class="text-caption q-mb-sm">▼ 8 min · Porto Velho Shopping</div>
                  <div class="previa-botao">Aceitar</div>
                </div>
              </div>
              <div v-else class="q-pa-sm">
                <div class="text-caption">
                  × {{ modelo.valor === 'negocia' ? 'Não afeta a TA' : '' }}
                </div>
                <div class="previa-valor">R$15,21</div>
                <div class="text-caption q-mb-sm">R$3,62/km</div>
                <div class="text-caption">● 3 min · Rua Santa Luzia</div>
                <div class="text-caption q-mb-sm">▼ 8 min · Porto Velho Shopping</div>
                <div class="previa-botao">
                  {{ modelo.valor === 'negocia' ? 'Aceitar por R$15,21' : 'Aceitar' }}
                </div>
                <div v-if="modelo.valor === 'negocia'" class="row q-col-gutter-xs q-mt-xs">
                  <div v-for="v in ['R$16,50', 'R$18,00', 'R$19,50']" :key="v" class="col-4">
                    <div class="previa-sugestao">{{ v }}</div>
                  </div>
                </div>
              </div>
            </div>
          </q-card-section>
        </q-card>
      </div>
    </div>

    <div v-if="carregando" class="text-center q-pa-xl" role="status">
      <q-spinner color="primary" size="36px" />
      <div class="q-mt-sm">Carregando categorias...</div>
    </div>
    <q-banner v-else-if="erro" rounded class="bg-red-1 text-negative">
      {{ erro }}
      <template #action><q-btn flat label="Tentar novamente" @click="carregar" /></template>
    </q-banner>

    <q-card v-else flat bordered class="cartao">
      <q-card-section>
        <div class="text-h6 text-weight-bold">Cartão por categoria</div>
        <div class="text-grey-7">
          A mudança vale para as próximas chamadas. Categorias negociadas usam sempre o cartão 3.
        </div>
      </q-card-section>
      <q-list separator>
        <q-item v-if="!produtos.length">
          <q-item-section class="text-grey-7">Nenhuma categoria cadastrada.</q-item-section>
        </q-item>
        <q-item v-for="produto in produtos" :key="produto.id" class="q-py-md wrap">
          <q-item-section>
            <q-item-label class="text-weight-medium">{{ produto.nome }}</q-item-label>
            <q-item-label caption>{{ produto.ativo ? 'Ativa' : 'Desativada' }}</q-item-label>
          </q-item-section>
          <q-item-section side>
            <q-chip v-if="produto.estrategia_precificacao === 'negociada'" color="green-1">
              Cartão 3 · Negocia
            </q-chip>
            <q-btn-toggle
              v-else
              :model-value="produto.cartao_chamada"
              :options="opcoesDe(produto)"
              :disable="salvando !== null"
              :aria-label="`Cartão de chamada de ${produto.nome}`"
              no-caps
              unelevated
              toggle-color="primary"
              toggle-text-color="white"
              class="seletor-cartao"
              color="grey-3"
              text-color="grey-9"
              @update:model-value="(valor) => salvar(produto, valor)"
            />
          </q-item-section>
        </q-item>
      </q-list>
    </q-card>
  </q-page>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useQuasar } from 'quasar'
import { api } from 'boot/axios'

const $q = useQuasar()
const carregando = ref(false)
const salvando = ref(null)
const erro = ref('')
const produtos = ref([])

const modelos = [
  {
    valor: 'classico',
    nome: 'Cartão 1 · Duas colunas',
    descricao: 'Corridas não negociadas. Painel azul com o valor e o itinerário ao lado.',
  },
  {
    valor: 'simples',
    nome: 'Cartão 2 · Coluna única',
    descricao:
      'Corridas não negociadas. Visual do Negocia, só com o botão Aceitar (sem contraproposta). O toque no cartão também aceita.',
  },
  {
    valor: 'negocia',
    nome: 'Cartão 3 · Negocia',
    descricao: 'Corridas negociadas. O motorista aceita ou propõe outro valor.',
  },
]

// o cartão marcado leva um visto, para não depender só da cor
function opcoesDe(produto) {
  return [
    { label: 'Cartão 1', value: 'classico' },
    { label: 'Cartão 2', value: 'simples' },
  ].map((o) => ({ ...o, icon: produto.cartao_chamada === o.value ? 'check_circle' : undefined }))
}

async function carregar() {
  carregando.value = true
  erro.value = ''
  try {
    const { data } = await api.get('/produtos-corridas')
    produtos.value = data.data
  } catch (e) {
    erro.value = e.response?.data?.message || 'Não foi possível carregar as categorias.'
  } finally {
    carregando.value = false
  }
}

async function salvar(produto, valor) {
  salvando.value = produto.id
  try {
    const { data } = await api.put(`/produtos-corridas/${produto.id}`, { cartao_chamada: valor })
    produto.cartao_chamada = data.cartao_chamada
    $q.notify({ type: 'positive', message: `Cartão de ${produto.nome} atualizado.` })
  } catch (e) {
    $q.notify({
      type: 'negative',
      message: e.response?.data?.message || 'Não foi possível salvar.',
    })
  } finally {
    salvando.value = null
  }
}

onMounted(carregar)
</script>

<style scoped>
.cabecalho,
.cartao {
  border-radius: 14px;
}
.previa {
  background: #1f1f1f;
  color: #fff;
  border-radius: 12px;
  overflow: hidden;
}
.previa-painel {
  width: 37%;
  background: #2563eb;
  padding: 12px 6px;
}
.previa-valor {
  font-size: 22px;
  font-weight: 700;
}
.previa-botao {
  background: #2563eb;
  border-radius: 8px;
  text-align: center;
  padding: 7px;
  font-weight: 700;
}
.previa-sugestao {
  background: #3a3a3a;
  border-radius: 8px;
  text-align: center;
  padding: 5px 0;
  font-size: 11px;
}
.seletor-cartao :deep(.q-btn) {
  border: 1px solid #bdbdbd;
}
.seletor-cartao :deep(.q-btn.bg-primary) {
  font-weight: 700;
}
</style>
