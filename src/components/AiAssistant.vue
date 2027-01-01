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
        <div class="ai-header-actions">
          <button type="button" class="ai-reset" @click="resetChat">Reset</button>
          <button type="button" class="ai-close" aria-label="Close assistant" @click="close">×</button>
        </div>
      </header>

      <div ref="messages" class="ai-messages" aria-live="polite">
        <div
          v-for="(message, index) in messages"
          :key="index"
          class="ai-message-row"
          :class="message.role"
        >
          <div class="ai-message" :class="message.role">{{ message.text }}</div>
          <button
            type="button"
            class="ai-delete"
            :aria-label="`Delete ${message.role} message`"
            :disabled="loading"
            @click="deleteMessage(index)"
          >
            Delete
          </button>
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
      conversationId: 0,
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

    resetChat() {
      this.conversationId += 1;
      this.messages = [
        {
          role: "assistant",
          text: "Muraho! I can help you find Kitabi Sector pages, services, news, research, and contact information."
        }
      ];
      this.draft = "";
      this.loading = false;
      this.stopVoice();
      window.speechSynthesis?.cancel();
      this.scrollMessages();
    },

    deleteMessage(index) {
      this.messages.splice(index, 1);
    },

    async send() {
      const text = this.draft.trim();
      if (!text || this.loading) return;

      const conversationId = this.conversationId;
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
          reply = typeof data.reply === "string" ? data.reply.trim() : "";
          if (!reply) throw new Error("The assistant endpoint returned no reply.");
        } else {
          reply = this.localAnswer(text);
        }
      } catch (error) {
        reply = "I couldn't get an answer right now. Please try again later.";
      }

      if (conversationId !== this.conversationId) return;

      this.messages.push({ role: "assistant", text: reply });
      this.loading = false;
      this.scrollMessages();
      this.speak(reply);
    },

    localAnswer(text) {
      const q = text.toLowerCase().replace(/[’']/g, "");
      const topics = [
        {
          pattern: /\b(service|services|serivisi|ubufasha)\b/,
          answer: "Services: open Services to browse administration, community support, agriculture, education, public notices, and inquiry guidance."
        },
        {
          pattern: /\b(about kitabi|about the sector|mission|vision|values|purpose|history|ibijyanye)\b/,
          answer: "About Kitabi: open About to learn about the sector's mission, vision, values, community, and development priorities."
        },
        {
          pattern: /\b(admin|administration|leadership|leader|leaders|governance|ubuyobozi)\b/,
          answer: "Administration: open Administration for the local structure and leadership information. Confirm official names and roles with the sector office."
        },
        {
          pattern: /\b(news|media|photo|photos|video|videos|story|stories|announcement|announcements|notice|notices|itangazo|amatangazo)\b/,
          answer: "News and media: open News to explore available photos, videos, stories, and community updates."
        },
        {
          pattern: /\b(research|study|studies|publication|publications|ubushakashatsi)\b/,
          answer: "Research: open Research to explore the research records and publications available in the portfolio."
        },
        {
          pattern: /\b(contact|phone|telephone|email|message|inquiry|inquiries|twandikire)\b/,
          answer: "Contact: open Contact to send an inquiry or check the communication options shown there."
        },
        {
          pattern: /\b(dashboard|data|statistic|statistics|population|budget|ibarurishamibare)\b/,
          answer: "Dashboard: open Dashboard for the portfolio overview. Figures are illustrative or awaiting verified data, so confirm them before relying on them."
        },
        {
          pattern: /\b(location|address|where|district|province|country|sector|cell|village|aho|nyamagabe|rwanda)\b/,
          answer: "Location: Kitabi Sector is in Nyamagabe District, Southern Province, Rwanda."
        }
      ];
      const answers = topics
        .filter((topic) => topic.pattern.test(q))
        .map((topic) => topic.answer);

      if (answers.length) return answers.join("\n\n");
      return "I can answer questions about Kitabi's location, services, administration, news, research, dashboard, and contact information. Ask about one or more of those topics. For other questions, connect an AI endpoint using VUE_APP_AI_ENDPOINT.";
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
.ai-header-actions { display: flex; align-items: center; gap: 8px; }
.ai-reset {
  border: 0; background: transparent; color: var(--muted);
  font: inherit; font-size: 12px; cursor: pointer;
}
.ai-reset:hover, .ai-delete:hover { color: var(--green); }
.ai-status { width: 8px; height: 8px; border-radius: 50%; background: #53d78a; }
.ai-close { border: 0; background: transparent; color: var(--muted); font-size: 22px; cursor: pointer; }
.ai-messages { flex: 1; overflow-y: auto; padding: 14px; }
.ai-message-row { display: flex; align-items: flex-start; gap: 6px; margin-bottom: 10px; }
.ai-message-row.user { justify-content: flex-end; }
.ai-message {
  max-width: 82%; margin-bottom: 0; padding: 10px 12px;
  border-radius: 12px; font-size: 13px; line-height: 1.45;
  background: var(--soft); color: var(--text);
}
.ai-message.user { margin-left: auto; background: #16885a; color: #fff; border-bottom-right-radius: 4px; }
.ai-message.assistant { border-bottom-left-radius: 4px; }
.ai-delete {
  flex-shrink: 0; padding: 4px 0; border: 0; background: transparent;
  color: var(--muted); font: inherit; font-size: 10px; cursor: pointer;
}
.ai-delete:disabled { opacity: 0.45; cursor: not-allowed; }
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
