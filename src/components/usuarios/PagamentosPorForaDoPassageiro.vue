<template>
  <div class="q-mt-lg">
    <div class="text-subtitle1 text-weight-medium q-mb-sm">Pagamentos por fora</div>
    <div v-if="carregando" class="text-grey-7"><q-spinner size="18px" /> Carregando…</div>
    <q-banner v-else-if="erro" dense rounded class="bg-red-1 text-negative">{{ erro }}</q-banner>
    <template v-else>
      <div class="row q-col-gutter-sm q-mb-sm">
        <div class="col-6">
          <q-card flat bordered>
            <q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">Deve à plataforma</div>
              <div
                class="text-subtitle1 text-weight-bold"
                :class="aReceber > 0 ? 'text-negative' : ''"
              >
                {{ formatarMoeda(aReceber) }}
              </div>
            </q-card-section>
          </q-card>
        </div>
        <div class="col-6">
          <q-card flat bordered>
            <q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">Crédito no app</div>
              <div class="text-subtitle1 text-weight-bold">{{ formatarMoeda(credito) }}</div>
            </q-card-section>
          </q-card>
        </div>
      </div>
      <q-banner v-if="aReceber > 0" dense rounded class="bg-orange-1 q-mb-sm">
        Este passageiro só poderá pedir outra corrida depois de pagar o valor pendente.
      </q-banner>
      <q-list v-if="registros.length" bordered separator dense>
        <q-item v-for="registro in registros" :key="registro.id">
          <q-item-section>
            <q-item-label>
              {{ registro.codigo_corrida }} ·
              {{ registro.tipo === 'nao_paga' ? 'Corrida não paga' : 'Troco online recebido' }}
            </q-item-label>
            <q-item-label caption>
              {{ formatarDataHora(registro.registrado_em) }} · Motorista
              {{ registro.motorista?.nome ?? '—' }} · Corrida
              {{ formatarMoeda(registro.valor_corrida) }}
              <template v-if="registro.recebido_em_maos !== null">
                · Pago em mãos {{ formatarMoeda(registro.recebido_em_maos) }}
              </template>
            </q-item-label>
          </q-item-section>
          <q-item-section side>
            <q-item-label class="text-weight-bold">{{
              formatarMoeda(registro.valor)
            }}</q-item-label>
            <q-badge
              outline
              :color="
                registro.situacao === 'pendente'
                  ? 'negative'
                  : registro.situacao === 'quitado'
                    ? 'positive'
                    : 'grey-7'
              "
              :label="
                registro.situacao === 'pendente'
                  ? 'Pendente'
                  : registro.situacao === 'quitado'
                    ? 'Quitado'
                    : 'Concluído'
              "
            />
          </q-item-section>
        </q-item>
      </q-list>
      <div v-else class="text-grey-7">Nenhum registro de pagamento por fora.</div>
    </template>
  </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue'
import { api } from 'boot/axios'
import { formatarDataHora, formatarMoeda } from 'src/utils/formatacaoPagamentosPorFora'

const props = defineProps({ passageiroId: { type: [Number, String], required: true } })

const registros = ref([])
const resumo = ref({})
const carregando = ref(false)
const erro = ref('')
const aReceber = computed(() => Number(resumo.value.a_receber_dos_passageiros ?? 0))
const credito = computed(() => Number(resumo.value.saldo_credito ?? 0))

watch(
  () => props.passageiroId,
  async (id) => {
    carregando.value = true
    erro.value = ''
    try {
      const { data } = await api.get('/pagamentos-por-fora', {
        params: { passageiro_id: id, per_page: 50 },
      })
      registros.value = data.data
      resumo.value = data.resumo ?? {}
    } catch (falha) {
      erro.value = falha.response?.data?.message || 'Não foi possível carregar os pagamentos.'
    } finally {
      carregando.value = false
    }
  },
  { immediate: true },
)
</script>
