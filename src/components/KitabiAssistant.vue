<template>
  <div class="assistant">
    <button
      class="assistant-toggle"
      type="button"
      :aria-expanded="isOpen"
      aria-controls="assistant-panel"
      @click="isOpen = !isOpen"
    >
      <span aria-hidden="true">✦</span>
      {{ isOpen ? "Close helper" : "Ask Kitabi" }}
    </button>

    <section v-if="isOpen" id="assistant-panel" class="assistant-panel" aria-label="Kitabi chat assistant">
      <header class="assistant-header">
        <div>
          <strong>Kitabi community helper</strong>
          <small>Ask about places and local services</small>
        </div>
        <button type="button" aria-label="Close assistant" @click="isOpen = false">×</button>
      </header>

      <div ref="messages" class="messages" aria-live="polite">
        <p v-for="(message, index) in conversation" :key="index" class="message" :class="message.role">
          {{ message.text }}
        </p>
        <p v-if="error" class="assistant-error" role="status">{{ error }}</p>
      </div>

      <form class="assistant-form" @submit.prevent="sendMessage">
        <label class="sr-only" for="assistant-question">Ask about Kitabi</label>
        <input
          id="assistant-question"
          v-model.trim="question"
          maxlength="240"
          autocomplete="off"
          placeholder="Ask about Kitabi..."
        />
        <button type="button" :disabled="!voiceAvailable" :aria-label="listening ? 'Stop voice input' : 'Use voice input'" @click="toggleListening">
          {{ listening ? "■" : "🎙" }}
        </button>
        <button type="submit" :disabled="!question">Send</button>
      </form>

      <button
        v-if="lastAnswer && speechAvailable"
        class="speak-answer"
        type="button"
        @click="speakAnswer"
      >
        Read the last answer aloud
      </button>
      <small class="assistant-note">Information helper only. Confirm current details with the relevant local office.</small>
    </section>
  </div>
</template>

<script>
const directory = [
  { name: "Schools in Kitabi", category: "education", keywords: "school schools education learning" },
  { name: "Hospitals and health facilities", category: "health", keywords: "hospital hospitals health clinic medical" },
  { name: "Kitabi Market", category: "market", keywords: "market markets shopping trade" },
  { name: "Kitabi Tea Company Limited (Kitabi City)", category: "business", keywords: "tea company tea factory kitabi city" },
  { name: "Kitabi SACCO", category: "finance", keywords: "sacco savings cooperative finance" },
  { name: "Kitabi SP (Kitabi Petroleum Station)", category: "fuel", keywords: "petroleum station fuel gas petrol kitabi sp" },
  { name: "Kitabi Church", category: "worship", keywords: "church churches worship" },
  { name: "Kitabi RP (Kitabi University)", category: "education", keywords: "university rp higher education" },
  { name: "Majyambere Hotel", category: "hotel", keywords: "hotel accommodation majyambere" },
  { name: "Umwami Place Hotel", category: "hotel", keywords: "hotel accommodation umwami" },
  { name: "Kitabi Sector Office", category: "administration", keywords: "sector office administration government" }
];

export default {
  name: "KitabiAssistant",
  inject: {
    language: { default: () => "en" }
  },
  data() {
    return {
      isOpen: false,
      question: "",
      listening: false,
      error: "",
      lastAnswer: "",
      recognition: null,
      conversation: [
        { role: "assistant", text: "Hello! I can help you find schools, health facilities, businesses, hotels, the church, or the sector office listed on this site." }
      ]
    };
  },
  computed: {
    voiceAvailable() {
      return typeof window !== "undefined" && Boolean(window.SpeechRecognition || window.webkitSpeechRecognition);
    },
    speechAvailable() {
      return typeof window !== "undefined" && Boolean(window.speechSynthesis && window.SpeechSynthesisUtterance);
    }
  },
  beforeUnmount() {
    if (this.recognition) this.recognition.stop();
    if (this.speechAvailable) window.speechSynthesis.cancel();
  },
  methods: {
    answerFor(question) {
      const text = question.toLowerCase();
      const matches = directory.filter((place) =>
        place.keywords.split(" ").some((keyword) => text.includes(keyword))
      );

      if (matches.length) {
        return `I found these related places: ${matches.map((place) => place.name).join("; ")}. This directory does not yet include verified addresses or phone numbers.`;
      }

      if (/where|location|address|directions|find/.test(text)) {
        return "I can show the Kitabi places listed in this directory, but verified addresses and directions have not been added yet. Please confirm the location locally.";
      }
      if (/hello|hi|muraho|amakuru/.test(text)) {
        return "Hello! Ask me about a school, hospital, market, business, hotel, church, or the Kitabi Sector Office.";
      }
      return "I can answer basic questions about the places listed here. Try asking about schools, hospitals, Kitabi Market, Kitabi Tea Company, Kitabi SACCO, Kitabi SP, hotels, church, or the sector office.";
    },
    sendMessage() {
      if (!this.question) return;
      const question = this.question;
      this.conversation.push({ role: "user", text: question });
      this.lastAnswer = this.answerFor(question);
      this.conversation.push({ role: "assistant", text: this.lastAnswer });
      this.question = "";
      this.error = "";
      this.$nextTick(() => {
        if (this.$refs.messages) this.$refs.messages.scrollTop = this.$refs.messages.scrollHeight;
      });
    },
    toggleListening() {
      if (this.listening && this.recognition) {
        this.recognition.stop();
        return;
      }
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SpeechRecognition) return;

      this.error = "";
      this.recognition = new SpeechRecognition();
      this.recognition.lang = { rw: "rw-RW", fr: "fr-FR", sw: "sw-KE" }[this.language()] || "en-US";
      this.recognition.onstart = () => { this.listening = true; };
      this.recognition.onend = () => { this.listening = false; };
      this.recognition.onerror = () => {
        this.error = "Voice input was unavailable. Check microphone permission and try typing instead.";
      };
      this.recognition.onresult = (event) => {
        this.question = event.results[0][0].transcript;
        this.sendMessage();
      };
      this.recognition.start();
    },
    speakAnswer() {
      if (!this.lastAnswer || !this.speechAvailable) return;
      window.speechSynthesis.cancel();
      const utterance = new window.SpeechSynthesisUtterance(this.lastAnswer);
      utterance.lang = { rw: "rw-RW", fr: "fr-FR", sw: "sw-KE" }[this.language()] || "en-US";
      window.speechSynthesis.speak(utterance);
    }
  }
};
</script>

<style scoped>
.assistant { position: fixed; right: 20px; bottom: 20px; z-index: 120; font-family: Inter, "Segoe UI", Arial, sans-serif; }
.assistant-toggle, .assistant-form button { border: 0; border-radius: 9px; background: #248b45; color: #fff; font-weight: 700; cursor: pointer; }
.assistant-toggle { padding: 12px 17px; box-shadow: 0 5px 20px #0005; }
.assistant-panel { display: flex; flex-direction: column; width: min(360px, calc(100vw - 28px)); height: min(470px, calc(100vh - 100px)); margin-bottom: 10px; overflow: hidden; border: 1px solid #31523c; border-radius: 13px; background: var(--panel, #071b10); color: var(--text, #f4fff6); box-shadow: 0 12px 38px #0007; }
.assistant-header { display: flex; justify-content: space-between; align-items: center; padding: 14px; border-bottom: 1px solid #ffffff1a; }
.assistant-header div { display: flex; flex-direction: column; gap: 4px; }
.assistant-header small, .assistant-note { color: var(--muted, #a9c5b0); font-size: 11px; }
.assistant-header button { border: 0; background: transparent; color: inherit; font-size: 23px; cursor: pointer; }
.messages { flex: 1; overflow-y: auto; padding: 12px; }
.message { width: fit-content; max-width: 90%; margin: 0 0 10px; padding: 10px 12px; border-radius: 10px; background: #ffffff10; font-size: 13px; line-height: 1.5; }
.message.user { margin-left: auto; background: #248b45; color: white; }
.assistant-form { display: flex; gap: 6px; padding: 10px; border-top: 1px solid #ffffff1a; }
.assistant-form input { flex: 1; min-width: 0; padding: 9px; border: 1px solid #ffffff2c; border-radius: 8px; background: transparent; color: inherit; }
.assistant-form button { min-width: 39px; padding: 8px; }
.assistant-form button:disabled { opacity: .5; cursor: not-allowed; }
.speak-answer { margin: 0 10px 8px; padding: 8px; border: 1px solid #ffffff2c; border-radius: 8px; background: transparent; color: inherit; cursor: pointer; }
.assistant-note { padding: 0 12px 12px; line-height: 1.5; }
.assistant-error { color: #ff9a9a; font-size: 12px; }
.sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0; }
@media (max-width: 500px) { .assistant { right: 12px; bottom: 12px; } }
</style>
