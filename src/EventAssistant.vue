<script setup>
import { formatChat } from './chatFormat'
import { computed, nextTick, onUnmounted, ref, watch } from 'vue'
import { api } from './api'
import AppIcon from './AppIcon.vue'

const props = defineProps({ name: { type: String, default: '' }, userId: { type: [String, Number], default: '' }, open: { type: Boolean, default: false } })
const emit = defineEmits(['open-event', 'reserve', 'go-tickets'])
const firstName = computed(() => props.name.split(' ')[0] || 'Hola')
const input = ref(''), sending = ref(false), conversation = ref([]), messageList = ref(null)
const storageKey = computed(() => props.userId ? `eventia.chat.v1:${props.userId}` : '')
const prompts = ['¿Qué eventos hay este fin de semana?', 'Eventos para 3 por hasta S/ 120', '¿Cuáles son mis próximas reservas?', 'Busco eventos gratuitos']
let nextMessageId = 0
let disposed = false
onUnmounted(() => { disposed = true })
function restoreConversation() {
  if (!storageKey.value) { conversation.value = []; nextMessageId = 0; return }
  try {
    const stored = JSON.parse(localStorage.getItem(storageKey.value) || '[]')
    conversation.value = Array.isArray(stored) ? stored.filter(message => ['user', 'assistant'].includes(message?.role) && typeof message.text === 'string').slice(-80) : []
    nextMessageId = conversation.value.reduce((max, message) => Math.max(max, Number(message.id) || 0), 0)
  } catch { conversation.value = []; nextMessageId = 0 }
}
function persistConversation(messages) {
  if (!storageKey.value) return
  try {
    if (!messages.length) { localStorage.removeItem(storageKey.value); return }
    const history = messages.slice(-80).map(({ id, role, text, error, sources, retrieval, accion }) => ({
      id, role, text: String(text).slice(0, 5000), ...(error ? { error: String(error).slice(0, 500) } : {}), ...(retrieval ? { retrieval: String(retrieval).slice(0, 200) } : {}),
      ...(Array.isArray(sources) ? { sources: sources.slice(0, 5).map(source => ({ eventoId: source.eventoId, evento: source.evento, fechaInicio: source.fechaInicio, precio: source.precio, score: source.score, cuposDisponibles: source.cuposDisponibles, sede: source.sede })) } : {}),
      ...(accion?.tipo ? { accion: { tipo: accion.tipo, cantidad: accion.cantidad, maximo: accion.maximo, opciones: (accion.opciones || []).slice(0, 3) } } : {}),
    }))
    localStorage.setItem(storageKey.value, JSON.stringify(history))
  } catch { /* La conversación sigue disponible en memoria si el almacenamiento del navegador está lleno o bloqueado. */ }
}
watch(storageKey, restoreConversation, { immediate: true })
watch(conversation, persistConversation, { deep: true })
watch(() => props.open, open => { if (open) scrollToLatest() })
async function scrollToLatest() { await nextTick(); messageList.value?.scrollTo({ top: messageList.value.scrollHeight, behavior: 'smooth' }) }
async function send(prompt = input.value, existingMessage = null) {
  const question = prompt.trim()
  if (!question || question.length > 1000 || sending.value) return
  sending.value = true; input.value = ''
  const userMessage = existingMessage || { id: ++nextMessageId, role: 'user', text: question }
  userMessage.error = ''
  if (!existingMessage) conversation.value.push(userMessage)
  await scrollToLatest()
  try {
    const history = conversation.value
      .filter(message => !message.error && ['user', 'assistant'].includes(message.role))
      .slice(-10)
      .filter(message => message.id !== userMessage.id)
      .map(message => ({
        role: message.role,
        content: message.text,
        eventIds: message.role === 'assistant' ? (message.sources || []).map(source => Number(source.eventoId)).filter(Number.isInteger) : [],
      }))
    const response = await api.chat(question, history)
    if (!disposed) conversation.value.push({ id: ++nextMessageId, role: 'assistant', text: response.answer || 'No encontré información suficiente para responder.', sources: response.sources || [], retrieval: response.retrieval || '', accion: response.accion || null })
  } catch (failure) {
    if (!disposed) userMessage.error = failure.status === 404
      ? 'El asistente aún no está habilitado en la API que estás usando. Puedes explorar la cartelera con los filtros de búsqueda.'
      : failure.status === 503
        ? 'El servicio de IA no está disponible en este momento. Vuelve a intentarlo en unos segundos.'
        : failure.message || 'No se pudo conectar con el asistente.'
  } finally { sending.value = false; if (!disposed) await scrollToLatest() }
}
// US-17: cada fuente muestra su puntaje de similitud y los cupos consultados en vivo
function sourceMeta(source) {
  const parts = []
  if (Number.isFinite(Number(source.score)) && source.score !== null && source.score !== undefined) parts.push(`Relevancia ${Math.round(Number(source.score) * 100)}%`)
  if (Number.isInteger(source.cuposDisponibles)) parts.push(source.cuposDisponibles === 0 ? 'Agotado' : `${source.cuposDisponibles} cupos`)
  return parts.join(' · ')
}
function clearConversation() { if (!sending.value) conversation.value = [] }

// Agente de reservas: la IA propone evento y cantidad; la compra la confirma el usuario en el formulario de reserva
const picks = ref({})
function bookingOptions(message) {
  const byId = new Map((message.sources || []).map(source => [Number(source.eventoId), source]))
  return (message.accion?.opciones || []).map(id => byId.get(Number(id))).filter(Boolean)
}
function pick(message) {
  const options = bookingOptions(message)
  const current = picks.value[message.id] || {}
  const event = options.find(o => o.eventoId === current.eventoId) || options[0]
  const max = Math.max(1, Math.min(message.accion?.maximo || 4, Number(event?.cuposDisponibles) || 1))
  return { event, max, cantidad: Math.min(current.cantidad || message.accion?.cantidad || 1, max) }
}
function choose(message, changes) { picks.value = { ...picks.value, [message.id]: { ...pick(message), eventoId: pick(message).event?.eventoId, ...changes } } }
const money = value => Number(value) === 0 ? 'Gratis' : 'S/ ' + Number(value).toFixed(2)
const shortDate = value => new Date(value).toLocaleString('es-PE', { timeZone: 'America/Lima', day: 'numeric', month: 'short', year: 'numeric', hour: 'numeric', minute: '2-digit' })
function reserve(message) { const { event, cantidad } = pick(message); if (event) emit('reserve', event.eventoId, cantidad) }
</script>

<template>
  <aside class="discovery-aside" aria-label="Ayuda para encontrar eventos">
    <section class="assistant-panel">
      <header class="assistant-header"><span class="assistant-avatar"><AppIcon name="bot" /></span><div><h2>Eventia Asistente</h2><p>Consulta eventos y prepara tu reserva</p></div><button v-if="conversation.length" class="chat-clear" :disabled="sending" @click="clearConversation">Limpiar</button><span class="assistant-indicator" title="Asistente de eventos"></span></header>
      <div ref="messageList" class="assistant-messages" role="log" aria-live="polite" aria-label="Conversación con el asistente">
        <div class="chat-message assistant"><span class="chat-avatar"><AppIcon name="sparkles" /></span><div class="chat-bubble">¡Hola, {{ firstName }}! ¿Qué te gustaría hacer? Cuéntame qué tipo de evento buscas, dónde y cuánto quieres gastar.</div></div>
        <div v-for="message in conversation" :key="message.id" class="chat-entry">
          <div class="chat-message" :class="message.role"><span v-if="message.role === 'assistant'" class="chat-avatar"><AppIcon name="sparkles" /></span><div class="chat-bubble"><p v-if="message.role !== 'assistant'">{{ message.text }}</p><div v-else class="chat-text"><template v-for="(block, b) in formatChat(message.text)" :key="b"><p v-if="block.type === 'p'"><template v-for="(part, i) in block.parts" :key="i"><strong v-if="part.bold">{{ part.text }}</strong><em v-else-if="part.italic">{{ part.text }}</em><template v-else>{{ part.text }}</template></template></p><component :is="block.type" v-else><li v-for="(item, j) in block.items" :key="j"><template v-for="(part, i) in item" :key="i"><strong v-if="part.bold">{{ part.text }}</strong><em v-else-if="part.italic">{{ part.text }}</em><template v-else>{{ part.text }}</template></template></li></component></template></div><div v-if="message.accion?.tipo === 'reservar' && bookingOptions(message).length" class="booking-card">
              <b class="booking-title">Elige un evento</b>
              <div class="booking-options" role="radiogroup" aria-label="Evento a reservar">
                <button v-for="option in bookingOptions(message)" :key="option.eventoId" type="button" role="radio" class="booking-option" :class="{ selected: pick(message).event?.eventoId === option.eventoId }" :aria-checked="pick(message).event?.eventoId === option.eventoId" @click="choose(message, { eventoId: option.eventoId })">
                  <span><strong>{{ option.evento }}</strong><small>{{ shortDate(option.fechaInicio) }} · {{ money(option.precio) }}</small><small>{{ option.sede }}</small><small>{{ option.cuposDisponibles }} cupos</small></span><i aria-hidden="true"></i>
                </button>
              </div>
              <div class="booking-qty"><div><b>Entradas</b><div class="booking-qty-buttons"><button v-for="n in pick(message).max" :key="n" type="button" :class="{ selected: pick(message).cantidad === n }" :aria-pressed="pick(message).cantidad === n" @click="choose(message, { cantidad: n })">{{ n }}</button></div></div><div class="booking-total"><small>Total</small><strong>{{ money(Number(pick(message).event?.precio || 0) * pick(message).cantidad) }}</strong></div></div>
              <button type="button" class="primary-button booking-continue" @click="reserve(message)">Continuar con la reserva →</button>
              <button type="button" class="text-button booking-detail" @click="$emit('open-event', pick(message).event.eventoId)">Ver detalle del evento</button>
              <small class="booking-note-text">Confirmarás los datos de cada asistente antes de reservar.</small>
            </div><button v-if="message.accion?.tipo === 'mis_reservas'" type="button" class="secondary-button booking-tickets" @click="$emit('go-tickets')">Ver Mis entradas →</button><div v-if="message.sources?.length" class="chat-sources"><small class="chat-context">Contexto RAG · {{ message.retrieval || 'eventos publicados recuperados' }}</small><button v-for="source in message.sources" :key="source.eventoId" @click="$emit('open-event', source.eventoId)"><div><strong>{{ source.evento }}</strong><span>{{ new Date(source.fechaInicio).toLocaleDateString('es-PE') }} · {{ Number(source.precio) === 0 ? 'Gratis' : 'S/ ' + Number(source.precio).toFixed(2) }}</span><span v-if="sourceMeta(source)">{{ sourceMeta(source) }}</span></div><AppIcon name="arrow" /></button></div></div></div>
          <div v-if="message.error" class="chat-failure" role="alert"><p>{{ message.error }}</p><button :disabled="sending" @click="send(message.text, message)">Reintentar</button></div>
        </div>
        <div v-if="sending" class="chat-message assistant"><span class="chat-avatar"><AppIcon name="sparkles" /></span><div class="chat-bubble chat-loading" role="status">Buscando eventos<span>…</span></div></div>
      </div>
      <div class="assistant-prompts"><button v-for="prompt in prompts" :key="prompt" :disabled="sending" @click="send(prompt)">{{ prompt }}</button></div>
      <form class="assistant-compose" @submit.prevent="send()"><input v-model="input" maxlength="1000" placeholder="Escribe tu consulta…" aria-label="Consulta al asistente" :disabled="sending"><button :disabled="sending || !input.trim()" aria-label="Enviar consulta"><AppIcon name="send" /></button></form>
    </section>
    <div class="booking-note"><AppIcon name="shield" /><div><h3>Tu entrada, siempre contigo</h3><p>Revisa tus compras y muestra tu QR desde el celular al llegar al evento.</p><div class="payment-methods"><span>Yape</span><span>Plin</span><span>Tarjeta</span></div></div></div>
  </aside>
</template>
