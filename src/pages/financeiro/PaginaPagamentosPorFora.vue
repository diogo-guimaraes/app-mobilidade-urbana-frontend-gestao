<template>
  <q-page class="q-pa-md">
    <div class="row items-center justify-between q-gutter-sm q-mb-md">
      <div class="row items-center no-wrap">
        <q-avatar color="blue-1" text-color="primary" icon="request_quote" class="q-mr-md" />
        <div>
          <h1 class="text-h5 text-weight-medium q-ma-none">Pagamentos por fora</h1>
          <div class="text-caption text-grey-7">
            Corridas em dinheiro em que o passageiro não pagou tudo (a plataforma pagou o motorista
            e cobra do passageiro) e troco online enviado pelo motorista.
          </div>
        </div>
      </div>
      <q-btn
        flat
        round
        dense
        icon="refresh"
        aria-label="Atualizar"
        :loading="carregando"
        @click="carregar"
      />
    </div>

    <div class="row q-col-gutter-md q-mb-md">
      <div v-for="cartao in cartoes" :key="cartao.rotulo" class="col-12 col-sm-6 col-md-3">
        <q-card flat bordered>
          <q-card-section>
            <div class="text-caption text-grey-7">{{ cartao.rotulo }}</div>
            <div class="text-h6 text-weight-bold" :class="cartao.classe">{{ cartao.valor }}</div>
            <div v-if="cartao.detalhe" class="text-caption text-grey-7">{{ cartao.detalhe }}</div>
          </q-card-section>
        </q-card>
      </div>
    </div>

    <q-card v-if="acordos.length" flat bordered class="q-mb-md">
      <q-card-section class="q-pb-none">
        <div class="text-subtitle1 text-weight-medium">
          Acordos para analisar
          <q-badge color="orange" class="q-ml-sm">{{ acordos.length }}</q-badge>
        </div>
        <div class="text-caption text-grey-7">
          O passageiro discordou, ou ignorou o pedido de confirmação do motorista. Aprovando, a
          diferença vira dívida do passageiro e a plataforma paga o motorista.
        </div>
      </q-card-section>
      <q-list separator>
        <q-item v-for="acordo in acordos" :key="acordo.id" class="q-py-md">
          <q-item-section>
            <q-item-label class="text-weight-medium">
              Corrida {{ acordo.codigo_corrida }} · diferença
              {{ formatarMoeda(acordo.valor_diferenca) }}
            </q-item-label>
            <q-item-label caption>
              Corrida {{ formatarMoeda(acordo.valor_corrida) }} · motorista informou
              {{ formatarMoeda(acordo.valor_recebido) }} pago em mãos
            </q-item-label>
            <q-item-label caption>
              Motorista {{ acordo.motorista?.nome ?? '—' }} · Passageiro
              {{ acordo.passageiro?.nome ?? '—' }}
            </q-item-label>
            <q-item-label caption>
              <q-badge
                outline
                :color="acordo.status === 'contestado' ? 'negative' : 'orange'"
                :label="
                  acordo.status === 'contestado'
                    ? 'Passageiro discorda'
                    : 'Passageiro não respondeu'
                "
              />
            </q-item-label>
            <q-item-label v-if="acordo.motivo_sem_confirmacao" caption class="q-mt-xs">
              Motivo do motorista: {{ acordo.motivo_sem_confirmacao }}
            </q-item-label>
          </q-item-section>
          <q-item-section side>
            <div class="row q-gutter-sm">
              <q-btn
                no-caps
                outline
                color="negative"
                label="Recusar"
                :disable="decidindo"
                @click="abrirDecisao(acordo, 'recusar')"
              />
              <q-btn
                no-caps
                color="primary"
                label="Aprovar"
                :disable="decidindo"
                @click="abrirDecisao(acordo, 'aprovar')"
              />
            </div>
          </q-item-section>
        </q-item>
      </q-list>
    </q-card>

    <q-dialog v-model="decisao.aberta">
      <q-card style="width: 460px; max-width: 95vw">
        <q-card-section>
          <div class="text-h6">
            {{ decisao.acao === 'aprovar' ? 'Aprovar acordo' : 'Recusar acordo' }}
          </div>
          <div class="text-caption text-grey-7 q-mt-xs">
            {{
              decisao.acao === 'aprovar'
                ? 'O passageiro passa a dever a diferença e a plataforma paga o motorista.'
                : 'Nada é cobrado do passageiro e o motorista fica com o que recebeu em mãos.'
            }}
          </div>
        </q-card-section>
        <q-card-section class="q-pt-none">
          <q-input
            v-model="decisao.observacao"
            type="textarea"
            outlined
            autogrow
            maxlength="500"
            label="Observação (opcional)"
          />
        </q-card-section>
        <q-card-actions align="right">
          <q-btn flat no-caps label="Cancelar" v-close-popup :disable="decidindo" />
          <q-btn
            no-caps
            :color="decisao.acao === 'aprovar' ? 'primary' : 'negative'"
            :label="decisao.acao === 'aprovar' ? 'Aprovar' : 'Recusar'"
            :loading="decidindo"
            @click="decidir"
          />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <q-card flat bordered>
      <q-card-section class="row q-col-gutter-sm">
        <q-input
          v-model="filtros.search"
          class="col-12 col-md-4"
          outlined
          dense
          clearable
          debounce="350"
          placeholder="Código da corrida, passageiro ou motorista"
        >
          <template #prepend><q-icon name="search" /></template>
        </q-input>
        <q-select
          v-model="filtros.tipo"
          class="col-6 col-md-2"
          :options="tipos"
          label="Tipo"
          emit-value
          map-options
          outlined
          dense
          clearable
        />
        <q-select
          v-model="filtros.situacao"
          class="col-6 col-md-2"
          :options="situacoes"
          label="Situação"
          emit-value
          map-options
          outlined
          dense
          clearable
        />
        <q-input
          v-model="filtros.data_inicio"
          class="col-6 col-md-2"
          type="date"
          label="De"
          stack-label
          outlined
          dense
          clearable
        />
        <q-input
          v-model="filtros.data_fim"
          class="col-6 col-md-2"
          type="date"
          label="Até"
          stack-label
          outlined
          dense
          clearable
          :min="filtros.data_inicio || undefined"
        />
      </q-card-section>
      <q-separator />
      <q-banner v-if="erro" dense class="bg-red-1 text-negative" role="alert">{{ erro }}</q-banner>
      <q-table
        flat
        :rows="registros"
        :columns="colunas"
        row-key="id"
        :loading="carregando"
        v-model:pagination="paginacao"
        :rows-per-page-options="[10, 20, 50]"
        no-data-label="Nenhum registro encontrado"
        @request="aoPaginar"
      >
        <template #body-cell-tipo="props">
          <q-td :props="props">
            <q-badge
              :color="props.row.tipo === 'nao_paga' ? 'orange-2' : 'blue-2'"
              text-color="grey-10"
              :label="props.row.tipo === 'nao_paga' ? 'Não paga' : 'Troco online'"
            />
          </q-td>
        </template>
        <template #body-cell-situacao="props">
          <q-td :props="props">
            <q-badge
              outline
              :color="corDaSituacao(props.row.situacao)"
              :label="rotuloDaSituacao(props.row.situacao)"
            />
          </q-td>
        </template>
      </q-table>
    </q-card>
  </q-page>
</template>

<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { api } from 'boot/axios'
import { useQuasar } from 'quasar'
import { formatarMoeda, formatarDataHora } from 'src/utils/formatacaoPagamentosPorFora'

const $q = useQuasar()
const acordos = ref([])
const decidindo = ref(false)
const decisao = reactive({ aberta: false, acao: 'aprovar', acordo: null, observacao: '' })
const registros = ref([])
const resumo = ref({})
const carregando = ref(false)
const erro = ref('')
const filtros = reactive({
  search: '',
  tipo: null,
  situacao: null,
  data_inicio: null,
  data_fim: null,
})
const paginacao = ref({ page: 1, rowsPerPage: 20, rowsNumber: 0 })

const tipos = [
  { label: 'Não paga', value: 'nao_paga' },
  { label: 'Troco online', value: 'troco_online' },
]
const situacoes = [
  { label: 'Pendente (passageiro deve)', value: 'pendente' },
  { label: 'Quitado pelo passageiro', value: 'quitado' },
]

const colunas = [
  {
    name: 'registrado_em',
    label: 'Registrado em',
    field: 'registrado_em',
    align: 'left',
    format: formatarDataHora,
  },
  { name: 'codigo', label: 'Corrida', field: 'codigo_corrida', align: 'left' },
  { name: 'tipo', label: 'Tipo', field: 'tipo', align: 'left' },
  {
    name: 'passageiro',
    label: 'Passageiro',
    field: (linha) => linha.passageiro?.nome ?? '—',
    align: 'left',
  },
  {
    name: 'motorista',
    label: 'Motorista',
    field: (linha) => linha.motorista?.nome ?? '—',
    align: 'left',
  },
  {
    name: 'valor_corrida',
    label: 'Valor da corrida',
    field: 'valor_corrida',
    align: 'right',
    format: formatarMoeda,
  },
  {
    name: 'recebido_em_maos',
    label: 'Recebido em mãos',
    field: 'recebido_em_maos',
    align: 'right',
    format: (valor) => (valor === null ? '—' : formatarMoeda(valor)),
  },
  {
    name: 'valor',
    label: 'Adiantado / troco',
    field: 'valor',
    align: 'right',
    format: formatarMoeda,
  },
  { name: 'situacao', label: 'Situação', field: 'situacao', align: 'center' },
]

const cartoes = computed(() => [
  {
    rotulo: 'A receber dos passageiros',
    valor: formatarMoeda(resumo.value.a_receber_dos_passageiros ?? 0),
    detalhe: `${resumo.value.pendencias ?? 0} pendência(s) em aberto`,
    classe: 'text-negative',
  },
  {
    rotulo: 'Adiantado pela plataforma',
    valor: formatarMoeda(resumo.value.adiantado_total ?? 0),
    detalhe: 'Pago aos motoristas na hora',
  },
  {
    rotulo: 'Já recebido dos passageiros',
    valor: formatarMoeda(resumo.value.recebido_dos_passageiros ?? 0),
    classe: 'text-positive',
  },
  {
    rotulo: 'Troco online enviado',
    valor: formatarMoeda(resumo.value.troco_online_total ?? 0),
    detalhe: 'Do saldo dos motoristas para os passageiros',
  },
])

const corDaSituacao = (situacao) =>
  ({ pendente: 'negative', quitado: 'positive', concluido: 'grey-7' })[situacao] ?? 'grey-7'
const rotuloDaSituacao = (situacao) =>
  ({ pendente: 'Pendente', quitado: 'Quitado', concluido: 'Concluído' })[situacao] ?? situacao

async function carregarAcordos() {
  try {
    const { data } = await api.get('/acordos-pagamento', { params: { situacao: 'analise' } })
    acordos.value = data.data
  } catch {
    // a lista principal mostra o erro; aqui só deixa de mostrar o bloco
    acordos.value = []
  }
}

function abrirDecisao(acordo, acao) {
  Object.assign(decisao, { aberta: true, acao, acordo, observacao: '' })
}

async function decidir() {
  decidindo.value = true
  try {
    await api.post(`/acordos-pagamento/${decisao.acordo.id}/${decisao.acao}`, {
      observacao: decisao.observacao || undefined,
    })
    decisao.aberta = false
    $q.notify({
      type: 'positive',
      message: decisao.acao === 'aprovar' ? 'Acordo aprovado.' : 'Acordo recusado.',
    })
    await Promise.all([carregarAcordos(), carregar()])
  } catch (falha) {
    $q.notify({
      type: 'negative',
      message: falha.response?.data?.message || 'Não foi possível registrar a decisão.',
    })
  } finally {
    decidindo.value = false
  }
}

async function carregar() {
  void carregarAcordos()
  carregando.value = true
  erro.value = ''
  try {
    const { data } = await api.get('/pagamentos-por-fora', {
      params: {
        search: filtros.search || undefined,
        tipo: filtros.tipo || undefined,
        situacao: filtros.situacao || undefined,
        data_inicio: filtros.data_inicio || undefined,
        data_fim: filtros.data_fim || undefined,
        page: paginacao.value.page,
        per_page: paginacao.value.rowsPerPage,
      },
    })
    registros.value = data.data
    resumo.value = data.resumo ?? {}
    paginacao.value = { ...paginacao.value, rowsNumber: data.total }
  } catch (falha) {
    erro.value = falha.response?.data?.message || 'Não foi possível carregar os registros.'
  } finally {
    carregando.value = false
  }
}

function aoPaginar({ pagination }) {
  paginacao.value = { ...paginacao.value, ...pagination }
  carregar()
}

// mudou o filtro: volta para a primeira página
watch(filtros, () => {
  paginacao.value = { ...paginacao.value, page: 1 }
  carregar()
})
onMounted(carregar)
</script>
