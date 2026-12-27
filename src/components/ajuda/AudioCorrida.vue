<template>
  <section class="audio-corrida col column no-wrap" role="tabpanel" aria-label="Áudio da corrida">
    <div v-if="!corridaId" class="col flex flex-center q-pa-lg text-grey-7">
      <div class="text-center">
        <q-icon name="mic_off" size="48px" color="blue-2" />
        <p class="q-mt-sm">Este ticket não possui uma corrida vinculada.</p>
      </div>
    </div>
    <template v-else>
      <div class="row items-center justify-between q-pa-md q-gutter-sm">
        <div class="col">
          <div class="text-subtitle1 text-weight-medium">Áudio da corrida</div>
          <div class="text-caption text-grey-7">
            Gravado pelo app do motorista a partir do início da corrida · Somente escuta
          </div>
          <div v-if="audios.length" class="text-caption text-grey-7 q-mt-xs">
            {{ audios.length }} {{ audios.length === 1 ? 'trecho' : 'trechos' }} ·
            {{ duracao(duracaoTotal) }} no total
          </div>
        </div>
        <q-btn
          flat
          round
          dense
          icon="refresh"
          aria-label="Atualizar áudios da corrida"
          :loading="carregando"
          @click="listar"
        />
      </div>
      <q-separator />

      <q-banner v-if="erro" dense rounded class="bg-red-1 text-negative q-ma-md" role="alert">
        {{ erro }}
        <template #action><q-btn flat label="Tentar novamente" @click="listar" /></template>
      </q-banner>

      <div v-if="carregando && !audios.length" class="col flex flex-center">
        <q-spinner color="primary" size="32px" />
      </div>
      <div
        v-else-if="!audios.length && !erro"
        class="col flex flex-center q-pa-lg text-grey-7 text-center"
      >
        <div>
          <q-icon name="mic_none" size="48px" color="blue-2" />
          <p class="q-mt-sm">Nenhum áudio foi gravado nesta corrida.</p>
          <p class="text-caption">
            O motorista pode ter negado o acesso ao microfone ou a corrida não chegou a começar.
          </p>
        </div>
      </div>
      <div v-else-if="audios.length" class="col conteudo q-pa-md">
        <q-card flat bordered class="q-pa-md q-mb-md">
          <div class="text-caption text-grey-7 q-mb-sm">
            {{
              atual === null ? 'Escolha um trecho para ouvir' : `Trecho ${audios[atual].sequencia}`
            }}
          </div>
          <div v-if="carregandoArquivo" class="flex flex-center q-pa-sm">
            <q-spinner color="primary" size="28px" />
          </div>
          <audio
            v-show="url && !carregandoArquivo"
            ref="player"
            class="player"
            controls
            preload="metadata"
            :src="url"
            @ended="proximo"
          ></audio>
          <div v-if="erroArquivo" class="text-negative text-caption q-mt-sm" role="alert">
            {{ erroArquivo }}
          </div>
        </q-card>

        <q-list bordered separator class="rounded-borders">
          <q-item
            v-for="(audio, indice) in audios"
            :key="audio.id"
            clickable
            :active="atual === indice"
            active-class="bg-blue-1 text-primary"
            @click="tocar(indice)"
          >
            <q-item-section avatar>
              <q-icon :name="atual === indice ? 'graphic_eq' : 'play_circle'" />
            </q-item-section>
            <q-item-section>
              <q-item-label>Trecho {{ audio.sequencia }}</q-item-label>
              <q-item-label caption>
                {{ horario(audio.gravado_em) }} · {{ duracao(audio.duracao_segundos) }} ·
                {{ tamanho(audio.tamanho_bytes) }}
              </q-item-label>
            </q-item-section>
            <q-item-section side>
              <q-btn
                flat
                round
                dense
                icon="download"
                :aria-label="`Baixar o trecho ${audio.sequencia}`"
                @click.stop="baixar(audio)"
              />
            </q-item-section>
          </q-item>
        </q-list>
      </div>
    </template>
  </section>
</template>

<script setup>
import { ref, watch, onBeforeUnmount, nextTick } from 'vue'
import { api } from 'boot/axios'
import { horarioTicket } from 'src/utils/tickets'

const props = defineProps({
  ticketId: { type: Number, default: null },
  corridaId: { type: Number, default: null },
})
const emit = defineEmits(['acesso-perdido'])

const audios = ref([])
const duracaoTotal = ref(0)
const carregando = ref(false)
const erro = ref('')
const atual = ref(null)
const url = ref('')
const carregandoArquivo = ref(false)
const erroArquivo = ref('')
const player = ref(null)
let versao = 0
let controller

function duracao(segundos) {
  if (segundos == null) return '—'
  const total = Math.max(0, Math.round(segundos))
  const horas = Math.floor(total / 3600)
  const minutos = Math.floor((total % 3600) / 60)
  const resto = String(total % 60).padStart(2, '0')
  return horas ? `${horas}:${String(minutos).padStart(2, '0')}:${resto}` : `${minutos}:${resto}`
}
function tamanho(bytes) {
  if (bytes == null) return ''
  return bytes >= 1048576 ? `${(bytes / 1048576).toFixed(1)} MB` : `${Math.ceil(bytes / 1024)} KB`
}
const horario = (valor) => (valor ? horarioTicket(valor) : '—')

function limparArquivo() {
  controller?.abort()
  if (url.value) URL.revokeObjectURL(url.value)
  url.value = ''
}

async function listar() {
  if (!props.ticketId || !props.corridaId) return
  const epoca = ++versao
  carregando.value = true
  erro.value = ''
  try {
    const { data } = await api.get(`/ajuda/tickets/${props.ticketId}/corrida/audios`)
    if (epoca !== versao) return
    audios.value = data.data
    duracaoTotal.value = data.duracao_total_segundos
  } catch (error) {
    if (epoca !== versao) return
    if ([403, 404].includes(error.response?.status)) {
      emit('acesso-perdido')
      return
    }
    erro.value = 'Não foi possível carregar os áudios desta corrida.'
  } finally {
    if (epoca === versao) carregando.value = false
  }
}

// o arquivo só vem do servidor quando o trecho é escolhido
async function tocar(indice) {
  const audio = audios.value[indice]
  if (!audio) return
  limparArquivo()
  atual.value = indice
  erroArquivo.value = ''
  carregandoArquivo.value = true
  controller = new AbortController()
  try {
    const { data } = await api.get(audio.url, { responseType: 'blob', signal: controller.signal })
    if (atual.value !== indice) return
    url.value = URL.createObjectURL(data)
    await nextTick()
    // o navegador pode barrar o início automático: o controle continua à mão
    player.value?.play().catch(() => {})
  } catch (error) {
    if (error.code !== 'ERR_CANCELED') erroArquivo.value = 'Não foi possível abrir este trecho.'
  } finally {
    if (atual.value === indice) carregandoArquivo.value = false
  }
}

function proximo() {
  if (atual.value !== null && atual.value + 1 < audios.value.length) void tocar(atual.value + 1)
}

async function baixar(audio) {
  try {
    const { data } = await api.get(audio.url, { responseType: 'blob' })
    const link = document.createElement('a')
    const objeto = URL.createObjectURL(data)
    link.href = objeto
    link.download = `corrida-${props.corridaId}-trecho-${audio.sequencia}.m4a`
    link.click()
    URL.revokeObjectURL(objeto)
  } catch {
    erroArquivo.value = 'Não foi possível baixar este trecho.'
  }
}

watch(
  () => [props.ticketId, props.corridaId],
  () => {
    limparArquivo()
    audios.value = []
    atual.value = null
    void listar()
  },
  { immediate: true },
)
onBeforeUnmount(() => {
  versao++
  limparArquivo()
})
</script>

<style scoped>
.audio-corrida {
  min-height: 0;
  min-width: 0;
}
.conteudo {
  overflow-y: auto;
  min-height: 0;
}
.player {
  width: 100%;
}
</style>
