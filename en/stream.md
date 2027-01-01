# `stream.js` Module Documentation

*[Bahasa Indonesia](../stream)*

`stream.js` (since 0.0.44) reads a server response bit by bit while it arrives: AI model answers that appear word by word, logs, or progress of a long job. No dependencies.

Three formats are recognized from `Content-Type`: Server-Sent Events (`text/event-stream`), JSON lines (`application/x-ndjson`), and plain text.

Why not the browser's own `EventSource`? It can only GET, without headers, so it can't send a conversation (POST) or `Authorization`. For a simple GET subscription `EventSource` is still the right choice because it reconnects by itself; `stream.js` does not reconnect.

> **Don't put an AI provider's API key in the browser.** Anyone can read it from the page's code. Make an endpoint on your server that keeps the key, checks the login, and passes the stream on.

## Showing an AI Answer

```html
<form id="ask">
  <label for="question">Question</label>
  <textarea id="question" name="question" required></textarea>
  <button type="submit">Send</button>
  <button type="button" id="stop" class="secondary">Stop</button>
</form>
<div id="answer" aria-live="polite"></div>
```

```javascript
import { handleForm } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/form.js";
import { onClick } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";
import { markdownToHTML } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/markdown.js";
import { streamText } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/stream.js";
import { toastError } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/toast.js";

let controller = new AbortController();

handleForm("ask", async ({ question }) => {
    controller.abort();   // the previous answer, if still running
    controller = new AbortController();
    const { status, error } = await streamText("answer", "https://api.example.com/ask", { question }, {
        render: markdownToHTML,
        signal: controller.signal
    });
    if (error === "abort") return;
    if (status !== 200 || error) toastError("The answer is incomplete. Try again.");
});

onClick("stop", () => controller.abort());
```

`aria-live="polite"` in the HTML makes screen readers read the answer once when it is done, not word by word (`streamText` sets `aria-busy` while streaming).

## `streamText(id, target_url, datajson, options)`

Sends `datajson` (POST; `null` = GET) and writes the answer into element `id`. Returns a Promise of `{ status, data, headers, error, text }` that never rejects; `text` holds everything received, also when it stopped halfway.

| Option | Description |
|---|---|
| `render` | Function text → HTML, e.g. `markdownToHTML`. Without `render` the answer is written as plain text. The result is inserted as HTML and model output can't be trusted, so only use a safe renderer |
| `pick` | Function `(json, item) => text` for formats `pickText` doesn't know |
| `onText` | Called with `(fullText, piece)` for every new piece, e.g. to scroll |
| `method`, `headers`, `timeout`, `signal` | Same as `readStream` |

Formats recognized without `pick`: OpenAI (Chat Completions and Responses) and compatible servers, Anthropic, Gemini, and Ollama. Events that aren't JSON are written as they are.

## `readStream(target_url, datajson, onEvent, options)`

The layer below `streamText`, for data that isn't answer text. `onEvent({ event, data, id, json })` is called for every event: `data` is the original text, `json` the result of `JSON.parse` or `null`.

```javascript
import { readStream } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/stream.js";

const bar = document.getElementById("progress");   // <progress max="100">
const { status, error } = await readStream("https://api.example.com/import", { file: "grades.csv" }, ({ event, json }) => {
    if (event === "progress") bar.value = json.percent;
});
```

| Option | Default | Description |
|---|---|---|
| `method` | `POST`, or `GET` without `datajson` | |
| `headers` | – | Extra headers, e.g. `{ Authorization: "Bearer " + token }` |
| `timeout` | `60000` | Milliseconds **without any data** before it is cancelled; restarts with every piece of data |
| `signal` | – | `AbortSignal` to stop it |

### Results and failures

A stream can break after the server answered 200, so check both: **complete = `status` 2xx and `error` `null`**.

| `error` | Meaning |
|---|---|
| `null` | The stream ended. If `status` isn't 2xx, `data` holds the server's error body |
| `"network"`, `"offline"` | The connection failed; `status` is 0 if the server never answered, otherwise its real status |
| `"timeout"` | No data for `timeout` |
| `"abort"` | Stopped through `signal` |
| `"callback"` | Your `onEvent`, `render` or `pick` threw an error (logged in the console) |
| `"stream"` | `streamText` only: the server sent an error event mid-stream (e.g. model overloaded); `data` holds that event |
| `"element"` | `streamText` only: element `id` doesn't exist; no request was sent |

## `pickText(json)` and `createEventParser(onEvent)`

`pickText` takes the piece of answer text from one JSON event (`""` when the event carries no answer text, including model reasoning). `createEventParser` is a Server-Sent Events parser following the WHATWG standard; `push(text)` accepts chunks cut anywhere. Both are exported for your own use.

## Server

The server answers with `Content-Type: text/event-stream` and flushes every event:

```
data: {"choices":[{"delta":{"content":"Hello"}}]}

data: [DONE]

```

Proxies such as nginx hold the response until it is complete; turn that off with the header `X-Accel-Buffering: no`. If the API is on another domain, enable CORS for the headers you send.

Example: [croot.js.org/examples/api/stream/](https://croot.js.org/examples/api/stream/).
