<template>
  <div class="ai-assistant">
    <button
      v-if="!open"
      class="ai-launcher"
      type="button"
      :aria-label="buttonLabel"
      :title="buttonLabel"
      @click="open = true"
    >
      <span aria-hidden="true">✦</span>
    </button>

    <section v-else class="ai-panel" aria-label="Kitabi AI Assistant">
      <header class="ai-header">
        <div>
          <span class="ai-status"></span>
          <strong>Kitabi Assistant</strong>
        </div>
        <button type="button" class="ai-close" aria-label="Close assistant" @click="close">×</button>
      </header>

      <div ref="messages" class="ai-messages" aria-live="polite">
        <div
          v-for="(message, index) in messages"
          :key="index"
          class="ai-message"
          :class="message.role"
        >
          {{ message.text }}
        </div>
        <div v-if="loading" class="ai-message assistant typing">Thinking...</div>
      </div>

      <footer class="ai-composer">
        <button
          type="button"
          class="ai-mic"
          :class="{ listening }"
          :aria-label="listening ? 'Stop voice input' : 'Start voice input'"
          :title="listening ? 'Stop voice input' : 'Start voice input'"
          @click="toggleVoice"
        >
          {{ listening ? "■" : "🎙" }}
        </button>
        <input
          v-model="draft"
          type="text"
          aria-label="Ask the assistant"
          :placeholder="listening ? 'Listening...' : 'Ask about Kitabi...'"
          @keyup.enter="send"
        />
        <button type="button" class="ai-send" :disabled="loading || !draft.trim()" @click="send">
          Send
        </button>
      </footer>
    </section>
  </div>
</template>

<script>
export default {
  name: "AiAssistant",

  inject: {
    language: { default: "en" }
  },

  data() {
    return {
      open: false,
      listening: false,
      loading: false,
      draft: "",
      recognition: null,
      messages: [
        {
          role: "assistant",
          text: "Muraho! I can help you find Kitabi Sector pages, services, news, research, and contact information."
        }
      ]
    };
  },

  computed: {
    buttonLabel() {
      return this.listening ? "Stop voice assistant" : "Open AI assistant";
    }
  },

  beforeUnmount() {
    this.stopVoice();
  },

  methods: {
    close() {
      this.open = false;
      this.stopVoice();
      window.speechSynthesis?.cancel();
    },

    async send() {
      const text = this.draft.trim();
      if (!text || this.loading) return;

      this.messages.push({ role: "user", text });
      this.draft = "";
      this.loading = true;
      this.scrollMessages();

      let reply;
      const endpoint = process.env.VUE_APP_AI_ENDPOINT;

      try {
        if (endpoint) {
          const response = await fetch(endpoint, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              message: text,
              language: typeof this.language === "function" ? this.language() : this.language
            })
          });

          if (!response.ok) throw new Error(`Assistant request failed (${response.status})`);
          const data = await response.json();
          reply = data.reply || data.message;
        }
      } catch (error) {
        reply = null;
      }

      reply = reply || this.localAnswer(text);
      this.messages.push({ role: "assistant", text: reply });
      this.loading = false;
      this.scrollMessages();
      this.speak(reply);
    },

    localAnswer(text) {
      const q = text.toLowerCase();

      if (/(service|seriv|serivisi|bikorwa|service)/.test(q)) {
        return "Open Services to browse administration, community support, agriculture, education, public notices, and inquiry guidance.";
      }
      if (/(about|about kitabi|ibyo|amakuru|muganga)/.test(q)) {
        return "About Kitabi explains the sector's location, mission, vision, values, and community development priorities.";
      }
      if (/(admin|leadership|administration|ubuyobozi)/.test(q)) {
        return "Open Administration for the leadership page and the local administrative structure. Official names and roles should be verified.";
      }
      if (/(news|media|photo|video|amakuru|itangazo)/.test(q)) {
        return "Open News for the Media Center, including photos, videos, stories, and community updates.";
      }
      if (/(research|study|publication|ubushakashatsi)/.test(q)) {
        return "Open Research to explore available research records and publications.";
      }
      if (/(contact|phone|email|message|twandikire)/.test(q)) {
        return "Open Contact to send an inquiry or find the available communication channels.";
      }
      if (/(dashboard|data|statistics|ibarurishamibare)/.test(q)) {
        return "Open Dashboard for the community overview. Current dashboard figures are illustrative until verified data is connected.";
      }
      if (/(location|where|aho|ahe|nyamagabe|kitabi)/.test(q)) {
        return "Kitabi Sector is in Nyamagabe District, Southern Province, Rwanda.";
      }

      return "I can help with Kitabi pages, services, administration, research, news, dashboard information, or contact details. Please ask a specific question.";
    },

    toggleVoice() {
      if (this.listening) {
        this.stopVoice();
        return;
      }
      this.startVoice();
    },

    startVoice() {
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SpeechRecognition) {
        this.messages.push({
          role: "assistant",
          text: "Voice input is not supported by this browser. Please type your question instead."
        });
        this.scrollMessages();
        return;
      }

      this.recognition = new SpeechRecognition();
      const language = typeof this.language === "function" ? this.language() : this.language;
      const languageCode = { en: "en-RW", rw: "rw-RW", fr: "fr-RW", sw: "sw-RW" }[language] || "en-RW";
      this.recognition.lang = languageCode;
      this.recognition.continuous = false;
      this.recognition.interimResults = false;

      this.recognition.onstart = () => { this.listening = true; };
      this.recognition.onresult = (event) => {
        this.draft = event.results[0][0].transcript;
        this.listening = false;
        this.send();
      };
      this.recognition.onerror = () => { this.listening = false; };
      this.recognition.onend = () => { this.listening = false; };

      this.recognition.start();
    },

    stopVoice() {
      if (this.recognition) {
        this.recognition.stop();
        this.recognition = null;
      }
      this.listening = false;
    },

    speak(text) {
      if (!window.speechSynthesis) return;
      window.speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      const language = typeof this.language === "function" ? this.language() : this.language;
      utterance.lang = { en: "en-RW", rw: "rw-RW", fr: "fr-RW", sw: "sw-RW" }[language] || "en-RW";
      window.speechSynthesis.speak(utterance);
    },

    scrollMessages() {
      this.$nextTick(() => {
        const element = this.$refs.messages;
        if (element) element.scrollTop = element.scrollHeight;
      });
    }
  }
};
</script>

<style scoped>
.ai-assistant { position: fixed; right: 22px; bottom: 22px; z-index: 1000; }
.ai-launcher {
  width: 54px; height: 54px; border: 0; border-radius: 50%;
  background: #16885a; color: #fff; font-size: 23px; cursor: pointer;
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.28);
}
.ai-panel {
  width: min(390px, calc(100vw - 28px)); height: min(520px, calc(100vh - 44px));
  display: flex; flex-direction: column; overflow: hidden;
  border: 1px solid var(--line); border-radius: 16px;
  background: var(--panel); box-shadow: 0 20px 60px rgba(0, 0, 0, 0.42);
}
.ai-header {
  display: flex; align-items: center; justify-content: space-between;
  min-height: 58px; padding: 10px 14px; border-bottom: 1px solid var(--line);
}
.ai-header div { display: flex; align-items: center; gap: 8px; }
.ai-status { width: 8px; height: 8px; border-radius: 50%; background: #53d78a; }
.ai-close { border: 0; background: transparent; color: var(--muted); font-size: 22px; cursor: pointer; }
.ai-messages { flex: 1; overflow-y: auto; padding: 14px; }
.ai-message {
  max-width: 82%; margin-bottom: 10px; padding: 10px 12px;
  border-radius: 12px; font-size: 13px; line-height: 1.45;
  background: var(--soft); color: var(--text);
}
.ai-message.user { margin-left: auto; background: #16885a; color: #fff; border-bottom-right-radius: 4px; }
.ai-message.assistant { border-bottom-left-radius: 4px; }
.typing { color: var(--muted); }
.ai-composer {
  display: grid; grid-template-columns: 38px 1fr auto; gap: 8px;
  padding: 10px; border-top: 1px solid var(--line);
}
.ai-composer input {
  min-width: 0; height: 38px; border: 1px solid var(--line); border-radius: 8px;
  padding: 0 10px; background: var(--soft); color: var(--text); outline: none;
}
.ai-mic, .ai-send {
  height: 38px; border: 0; border-radius: 8px; cursor: pointer;
}
.ai-mic { background: var(--soft); color: var(--text); }
.ai-mic.listening { background: #bd3545; color: #fff; }
.ai-send { padding: 0 12px; background: #16885a; color: #fff; }
.ai-send:disabled { opacity: 0.45; cursor: not-allowed; }
</style>
