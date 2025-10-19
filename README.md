# Bitrix24 REST API Integration Guide (JavaScript)

This guide explains how to interact with the **Bitrix24 REST API** using JavaScript, including both **standard Bitrix24 REST methods** and custom extensions under the `socrat.*` namespace.

It is intended for **frontend developers** who have not previously worked with Bitrix24 REST.

---

## 🔗 Base Webhook

All REST calls go through the following webhook endpoint:

```
https://b.aisokrat.com/rest/1/rvgcdh205wu8pknl/
```

You can call any Bitrix24 REST method by appending its name to this base URL:

```
POST https://b.aisokrat.com/rest/1/rvgcdh205wu8pknl/{method}.json
```

Example:

```
POST https://b.aisokrat.com/rest/1/rvgcdh205wu8pknl/profile.json
```

---

## ⚙️ 1. Basic Principles

### 1.1 Authorization
Two ways to access the Bitrix24 REST API:
1. **Webhook (recommended for quick use)** — simple, predefined permissions.
2. **OAuth** — used for full-fledged applications.

> **Security Note:**  
> Do **not** expose the webhook URL or `localCode` in public front-end code.  
> Ideally, calls should go through a backend proxy that injects credentials securely.

---

### 1.2 Request Format

- **HTTP Method:** `POST` or `GET`  
- **Content-Type:** `application/json` or `application/x-www-form-urlencoded`
- **Response Format:**
  ```json
  {
    "result": {...},
    "next": 50,                  // pagination (optional)
    "total": 200,                // total count (optional)
    "error": "ERROR_CODE",       // present if failed
    "error_description": "..."   // details
  }
  ```

---

### 1.3 Rate Limits & Pagination
- Approx. **2 requests per second per webhook**.
- Use the `batch` method for bulk requests (up to **50 calls** per batch).
- Many list-type methods support a `start` parameter and return `next` in the response for pagination.

---

## 🧩 2. Minimal JavaScript REST Client

### 2.1 Basic Call Function

```js
const BASE = 'https://b.aisokrat.com/rest/1/rvgcdh205wu8pknl/';

async function bxCall(method, params = {}) {
  const url = `${BASE}${method}.json`;

  const resp = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(params),
  });

  const data = await resp.json().catch(() => ({}));

  if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
  if (data.error) throw new Error(`${data.error}: ${data.error_description}`);

  return data.result;
}
```

---

### 2.2 Pagination Helper

```js
async function bxList(method, params = {}, limit = 50) {
  let start = 0;
  const all = [];

  while (true) {
    const page = await bxCall(method, { ...params, start });
    const result = Array.isArray(page) ? page : page.items || [];
    all.push(...result);
    if (!page.next) break;
    start = page.next;
  }

  return all;
}
```

---

### 2.3 Batch Requests

```js
async function bxBatch(commands, haltOnError = false) {
  const form = new URLSearchParams();
  form.set('halt', haltOnError ? '1' : '0');
  form.set('cmd', JSON.stringify(commands));

  const resp = await fetch(`${BASE}batch.json`, {
    method: 'POST',
    body: form
  });

  const data = await resp.json();
  if (data.error) throw new Error(data.error_description);
  return data.result;
}
```

---

## 📚 3. Common Standard Methods

### Get current user profile
```js
const profile = await bxCall('profile');
console.log(profile);
```

### Get CRM contacts list
```js
const contacts = await bxList('crm.contact.list', {
  order: { 'DATE_CREATE': 'DESC' },
  filter: { '>ID': 0 },
  select: ['ID', 'NAME', 'LAST_NAME', 'PHONE', 'EMAIL'],
});
console.log(contacts);
```

### Create a CRM lead
```js
const lead = await bxCall('crm.lead.add', {
  fields: { TITLE: 'Website Request', NAME: 'Anna', PHONE: [{ VALUE: '+7...' }] },
  params: { REGISTER_SONET_EVENT: 'Y' },
});
console.log('New lead ID:', lead);
```

---

## 🧠 4. Custom Methods (`socrat.*`)

All custom methods require `localCode` for authentication.  
They extend Bitrix24 REST with AI-assistant and audio processing features.

---

### `socrat.createAndRunThread`
**Creates and immediately runs a new thread.**

**Parameters:**
- `localCode` — API key  
- `text` — thread initial message  

**Returns:** `{ threadID, runID, ... }`

```js
const result = await bxCall('socrat.createAndRunThread', {
  localCode,
  text: 'Hello AI!'
});
```

---

### `socrat.thread.message.add`
**Adds a message to an existing thread.**

**Parameters:**  
- `localCode`  
- `threadID`  
- `text`  

```js
await bxCall('socrat.thread.message.add', {
  localCode,
  threadID,
  text: 'Additional context message.'
});
```

---

### `socrat.thread.run.create`
**Starts a new run (execution) for a given thread.**

**Parameters:**  
- `localCode`  
- `threadID`

```js
const run = await bxCall('socrat.thread.run.create', { localCode, threadID });
```

---

### `socrat.thread.run.get`
**Gets information about a specific run.**

**Parameters:**  
- `localCode`  
- `threadID`  
- `runID`

```js
const runInfo = await bxCall('socrat.thread.run.get', { localCode, threadID, runID });
```

---

### `socrat.thread.run.list`
**Lists all runs for a thread.**

```js
const runs = await bxCall('socrat.thread.run.list', { localCode, threadID });
```

---

### `socrat.thread.messages.get`
**Retrieves all messages of a thread.**

```js
const messages = await bxCall('socrat.thread.messages.get', { localCode, threadID });
```

---

### `socrat.file.upload`
**Uploads a file (base64 encoded).**

**Parameters:**  
- `localCode`  
- `fileName`  
- `fileContent` — Base64 string  

```js
async function fileToBase64(file) {
  const buffer = await file.arrayBuffer();
  let binary = '';
  const bytes = new Uint8Array(buffer);
  bytes.forEach(b => binary += String.fromCharCode(b));
  return btoa(binary);
}

async function uploadFile(localCode, file) {
  const fileContent = await fileToBase64(file);
  return bxCall('socrat.file.upload', {
    localCode,
    fileName: file.name,
    fileContent
  });
}
```

---

### `socrat.audio.transcribe`
**Transcribes an uploaded audio file.**

**Parameters:**  
- `localCode`  
- `file` (file name returned from upload)

```js
const transcription = await bxCall('socrat.audio.transcribe', {
  localCode,
  file: 'voice001.mp3'
});
console.log(transcription.text);
```

---

### `socrat.token.get`
**Issues a temporary access token for a user.**

**Parameters:**  
- `localCode`  
- `userId`  
- (optional) `max` — custom expiration  

```js
const token = await bxCall('socrat.token.get', { localCode, userId });
console.log(token);
```

---

### `socrat.assistant.add`
**Creates a new assistant.**

**Parameters:**  
- `name`  
- `prompt`  
- (optional) `model`

```js
const assistant = await bxCall('socrat.assistant.add', {
  name: 'My AI Assistant',
  prompt: 'You are a helpful assistant',
  model: 'gpt-4'
});
console.log(assistant);
```

---

## 🪄 5. Full Example: Thread Workflow

```js
async function runThreadScenario(localCode, userText) {
  // 1) Create and start thread
  const { threadID, runID } = await bxCall('socrat.createAndRunThread', { localCode, text: userText });

  // 2) Add a message
  await bxCall('socrat.thread.message.add', { localCode, threadID, text: 'More details from user' });

  // 3) Optionally start a new run
  const run = await bxCall('socrat.thread.run.create', { localCode, threadID });

  // 4) Poll until run completes
  while (true) {
    const info = await bxCall('socrat.thread.run.get', { localCode, threadID, runID: run.runID });
    if (info.status === 'completed' || info.status === 'failed') break;
    await new Promise(r => setTimeout(r, 1000));
  }

  // 5) Fetch all messages
  return await bxCall('socrat.thread.messages.get', { localCode, threadID });
}
```

---

## ⚡ 6. Handling Errors & Limits

- Always check for `error` / `error_description` in responses.
- Use exponential retry/backoff on `QUERY_LIMIT_EXCEEDED` or `TOO_MANY_REQUESTS`.
- Consider batching (`batch`) for high-volume operations.
- Log `method`, `params`, and `error_code` for debugging.

---

## 🧱 7. CORS & Security Notes

- Bitrix24 webhooks generally support CORS.  
  If blocked by browser, use a small proxy (e.g., Nginx or Node.js endpoint).
- Never expose your **webhook URL** or **localCode** in public repositories.
- Create separate webhooks with minimal permissions for each integration.
- All network calls should handle exceptions gracefully.

---

## ✅ 8. Production Checklist

- [ ] Secure webhook & `localCode` (not in public JS).  
- [ ] Handle pagination (`start`, `next`).  
- [ ] Implement rate-limit retry.  
- [ ] Use `batch` for bulk operations.  
- [ ] Validate all API responses for `error`.  
- [ ] Log critical errors and responses.  
- [ ] Ensure proper file encoding for uploads.  
- [ ] Add CORS proxy if required.

---

## 📎 References

- [Bitrix24 REST API Reference](https://training.bitrix24.com/rest_help/)
- [Batch API Documentation](https://training.bitrix24.com/rest_help/general/batch.php)
- [Bitrix24 Developer Portal](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=99)

---

**Author:**  
_Matasov Oleg Yuryevich (2MBX / Matasov.PRO IT Experts Center)_  
**Project Base URL:** [`https://b.aisokrat.com`](https://b.aisokrat.com)
