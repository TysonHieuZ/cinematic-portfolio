<script setup>
import { computed, nextTick, ref } from 'vue'
import { useAppStore } from '@/stores/appStore'

const store = useAppStore()
const isOpen = ref(false)
const input = ref('')
const messages = ref([])
const thread = ref(null)

const prompts = computed(() => store.isVi
  ? ['Thông tin về Tyson HieuZ', 'Vai trò IT hiện tại', 'Kỹ năng Fullstack', 'Làm sao liên hệ?']
  : ['About Tyson HieuZ', 'Current IT role', 'Fullstack skills', 'How to contact?'])

function answer(question) {
  const text = question.toLowerCase()
  if (text.includes('liên hệ') || text.includes('contact') || text.includes('email')) {
    return store.isVi
      ? 'Bạn có thể liên hệ qua huuhieuz2310@gmail.com hoặc hieuhuu.nguyen@thegrandhotram.com. Zalo: 0865 871 703.'
      : 'Reach Tyson HieuZ at huuhieuz2310@gmail.com or hieuhuu.nguyen@thegrandhotram.com. Zalo: 0865 871 703.'
  }
  if (text.includes('it') || text.includes('grand') || text.includes('tsọ') || text.includes('tso') || text.includes('vai trò')) {
    return store.isVi
      ? 'Tyson HieuZ đang làm IT – Technology Service Office tại The Grand Hồ Tràm từ 28/09/2026, kết hợp tư duy Fullstack với vận hành phần cứng, máy in, user support, troubleshooting và vendor coordination.'
      : 'Tyson HieuZ works in IT – Technology Service Office at The Grand Ho Tram since 28/09/2026, combining Fullstack thinking with hardware operations, printer support, troubleshooting and vendor coordination.'
  }
  if (text.includes('skill') || text.includes('kỹ năng') || text.includes('tech')) {
    return store.isVi
      ? 'Nền tảng chính: Vue 3, TypeScript, Composition API, React, JavaScript, HTML/CSS, Git và Android. Hiện đang mở rộng sang IT infrastructure, support operations và automation.'
      : 'Core stack: Vue 3, TypeScript, Composition API, React, JavaScript, HTML/CSS, C#, Git and Android. Tyson HieuZ is expanding across IT infrastructure, support operations and automation.'
  }
  if (text.includes('jobtest') || text.includes('intern') || text.includes('thực tập')) {
    return store.isVi
      ? 'Tyson HieuZ hoàn thành thực tập Frontend Developer tại JobTest Co. từ tháng 5 đến tháng 8/2026, làm nền tảng cho kỹ năng Vue 3, TypeScript và Composition API.'
      : 'Tyson HieuZ completed a Frontend Developer internship at JobTest Co. from May to August 2026, building a foundation in Vue 3, TypeScript and Composition API.'
  }
  return store.isVi
    ? 'Tôi là HZ–AI Assistant. Tôi có thể giới thiệu Tyson HieuZ về Fullstack, IT systems, kinh nghiệm thực tập, dự án hoặc thông tin liên hệ.'
    : 'I am HZ–AI Assistant. I can introduce Tyson HieuZ across Fullstack development, IT systems, internships, projects and contact information.'
}

async function send(text = input.value) {
  const question = text.trim()
  if (!question) return
  messages.value.push({ role: 'user', text: question })
  input.value = ''
  await nextTick()
  messages.value.push({ role: 'assistant', text: 'Analyzing profile data...' })
  await new Promise(resolve => setTimeout(resolve, 520))
  messages.value[messages.value.length - 1] = { role: 'assistant', text: answer(question) }
  await nextTick()
  if (thread.value) thread.value.scrollTop = thread.value.scrollHeight
}
</script>

<template>
  <div class="robot-assistant">
    <Transition name="assistant">
      <section v-if="isOpen" class="robot-assistant__panel" aria-label="HZ AI assistant">
        <header class="robot-assistant__header">
          <div class="robot-assistant__identity">
            <span class="robot-assistant__pulse" />
            <div>
              <strong>HZ–AI</strong>
              <small>PROFILE SYSTEM / ONLINE</small>
            </div>
          </div>
          <button type="button" aria-label="Close assistant" @click="isOpen = false">×</button>
        </header>

        <div ref="thread" class="robot-assistant__thread">
          <div v-if="messages.length === 0" class="robot-assistant__welcome">
            <span>{{ store.isVi ? 'YÊU CẦU NHẬP LỆNH' : 'AWAITING QUERY' }}</span>
            <p>{{ store.isVi ? 'Hỏi tôi về kinh nghiệm, kỹ năng hoặc liên hệ.' : 'Ask about experience, skills or contact.' }}</p>
            <div class="robot-assistant__prompts">
              <button v-for="prompt in prompts" :key="prompt" type="button" @click="send(prompt)">{{ prompt }}</button>
            </div>
          </div>
          <div v-for="(message, index) in messages" :key="index" :class="['robot-assistant__message', `robot-assistant__message--${message.role}`]">
            {{ message.text }}
          </div>
        </div>

        <form class="robot-assistant__form" @submit.prevent="send()">
          <input v-model="input" :placeholder="store.isVi ? 'Nhập truy vấn...' : 'Enter query...'" aria-label="Message HZ AI" />
          <button type="submit" aria-label="Send">↗</button>
        </form>
      </section>
    </Transition>

    <button class="robot-assistant__trigger" type="button" :aria-label="isOpen ? 'Close AI assistant' : 'Open AI assistant'" @click="isOpen = !isOpen">
      <span class="robot-assistant__trigger-core"><i /></span>
      <span class="robot-assistant__trigger-label">AI</span>
    </button>
  </div>
</template>

<style scoped>
.robot-assistant { position: fixed; right: 24px; bottom: 24px; z-index: 700; }
.robot-assistant__trigger {
  width:64px; height:64px; border:1px solid rgba(85,217,255,.38); border-radius:50%;
  background:rgba(5,8,13,.78); backdrop-filter:blur(16px); color:var(--color-accent);
  box-shadow:0 16px 44px rgba(0,0,0,.38), inset 0 0 22px rgba(85,217,255,.08);
  cursor:pointer; display:grid; place-items:center; position:relative;
}
.robot-assistant__trigger::before,.robot-assistant__trigger::after { content:''; position:absolute; inset:-7px; border:1px dashed rgba(85,217,255,.18); border-radius:50%; animation:aiOrbit 12s linear infinite; }
.robot-assistant__trigger::after { inset:7px; border-style:solid; border-color:rgba(85,217,255,.12); animation-direction:reverse; }
.robot-assistant__trigger-core { position:absolute; width:27px;height:27px;border:1px solid var(--color-accent);border-radius:50%; }
.robot-assistant__trigger-core i { position:absolute;left:50%;top:50%;width:5px;height:5px;border-radius:50%;background:var(--color-accent);transform:translate(-50%,-50%);box-shadow:0 0 12px var(--color-accent); }
.robot-assistant__trigger-label { position:absolute;right:-3px;bottom:-3px;font-family:var(--font-mono);font-size:.48rem;padding:2px 4px;background:#05080d;border:1px solid rgba(85,217,255,.28); }
@keyframes aiOrbit { to { transform:rotate(360deg); } }

.robot-assistant__panel {
  position:absolute;right:0;bottom:78px;width:min(370px,calc(100vw - 32px));height:min(520px,calc(100vh - 130px));
  display:grid;grid-template-rows:auto 1fr auto;border:1px solid rgba(85,217,255,.22);
  background:rgba(5,10,16,.94);backdrop-filter:blur(24px);box-shadow:0 24px 80px rgba(0,0,0,.55),0 0 40px rgba(85,217,255,.06);
  clip-path:polygon(0 0,calc(100% - 18px) 0,100% 18px,100% 100%,18px 100%,0 calc(100% - 18px));
}
.robot-assistant__header { height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 14px;border-bottom:1px solid rgba(85,217,255,.12); }
.robot-assistant__identity { display:flex;align-items:center;gap:10px; }
.robot-assistant__identity div { display:flex;flex-direction:column; }
.robot-assistant__identity strong { font-family:var(--font-display);font-size:.78rem;letter-spacing:.12em; }
.robot-assistant__identity small { font-family:var(--font-mono);font-size:.48rem;color:var(--color-text-muted);letter-spacing:.12em;margin-top:3px; }
.robot-assistant__pulse { width:8px;height:8px;border-radius:50%;background:#55ef86;box-shadow:0 0 12px #55ef86;animation:assistantPulse 1.8s ease-in-out infinite; }
@keyframes assistantPulse { 50% { opacity:.35; } }
.robot-assistant__header button { width:32px;height:32px;border:1px solid rgba(85,217,255,.12);color:var(--color-text-muted);cursor:pointer; }
.robot-assistant__thread { overflow-y:auto;padding:14px; }
.robot-assistant__welcome > span { font-family:var(--font-mono);font-size:.55rem;letter-spacing:.16em;color:var(--color-accent); }
.robot-assistant__welcome p { font-family:var(--font-body);font-size:.78rem;line-height:1.6;color:var(--color-text-secondary);margin:8px 0 12px; }
.robot-assistant__prompts { display:flex;flex-wrap:wrap;gap:6px; }
.robot-assistant__prompts button { border:1px solid rgba(85,217,255,.13);padding:7px 9px;font-family:var(--font-mono);font-size:.52rem;color:var(--color-text-secondary);cursor:pointer; }
.robot-assistant__message { max-width:88%;padding:9px 11px;margin:8px 0;font-family:var(--font-body);font-size:.72rem;line-height:1.55; }
.robot-assistant__message--assistant { border-left:1px solid var(--color-accent);background:rgba(85,217,255,.055);color:var(--color-text-primary); }
.robot-assistant__message--user { margin-left:auto;text-align:right;border-right:1px solid #a78bfa;background:rgba(167,139,250,.055);color:var(--color-text-secondary); }
.robot-assistant__form { height:58px;display:grid;grid-template-columns:1fr 44px;gap:8px;padding:8px;border-top:1px solid rgba(85,217,255,.12); }
.robot-assistant__form input { min-width:0;border:1px solid rgba(85,217,255,.12);background:rgba(255,255,255,.025);padding:0 10px;font-family:var(--font-mono);font-size:.68rem;color:var(--color-text-primary);outline:none; }
.robot-assistant__form input:focus { border-color:rgba(85,217,255,.42); }
.robot-assistant__form button { border:1px solid rgba(85,217,255,.28);color:var(--color-accent);cursor:pointer;font-size:1rem; }
.assistant-enter-active,.assistant-leave-active { transition:opacity .28s ease,transform .28s cubic-bezier(.22,.61,.36,1);transform-origin:right bottom; }
.assistant-enter-from,.assistant-leave-to { opacity:0;transform:translateY(16px) scale(.94); }
@media (max-width:640px) { .robot-assistant { right:12px;bottom:82px; } .robot-assistant__trigger { width:56px;height:56px; } }
@media (prefers-reduced-motion:reduce) { .robot-assistant__trigger::before,.robot-assistant__trigger::after,.robot-assistant__pulse { animation:none; } }
</style>
