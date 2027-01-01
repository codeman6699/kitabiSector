# frontend

## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

## AI assistant

The app includes a floating text and voice assistant. Voice input and spoken replies use the browser's Web Speech APIs.

To connect a real AI model, set `VUE_APP_AI_ENDPOINT` to a server endpoint that accepts `POST` JSON:

```json
{ "message": "How do I contact the sector office?", "language": "en" }
```

The endpoint should return `{ "reply": "..." }`. If the endpoint is unset or unavailable, the assistant uses a built-in local Kitabi information fallback and no API key is exposed in the browser.
