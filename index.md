# AutoUI

*The DOMancer: summon a user interface from an empty page*

This demo runs an [OpenRouter](https://openrouter.ai/) model in a tiny
loop on a blank HTML page, giving it only the ability to run JavaScript.
The model figures out the setup, builds a DOM interface from scratch to
talk to you, and can create other impressive graphical HTML toys on the fly.

Start by checking out the simple [source code](go.txt), then enter a
valid API key, choose a model, open the browser console to keep an eye
on the model's activity, and hit Go. Leave the key blank to provision
one using OpenRouter's [OAuth
PKCE](https://openrouter.ai/docs/guides/overview/auth/oauth).

<style>
#launcher {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5em;
  input, select, button {
    appearance: none;
    background: none;
    border: 2px solid #9bf;
    border-radius: 0.5em;
    box-sizing: border-box;
    font-family: ui-monospace, monospace;
    font-size: inherit;
    max-width: 100%;
    padding: 0.5em;
    &:user-invalid {
      border: 2px solid #f88;
    }
  }
}

#go:active, body:not(:has(div[hidden])) #toggle {
  background: #def;
}

#prompt {
  border: 2px solid #9bf;
  border-radius: 0.5em;
  box-sizing: border-box;
  font-family: ui-monospace, monospace;
  padding: 0.5em;
  width: 100%
}
</style>

<form id="launcher">
  <input id="key" placeholder="API key" size="80" type="text">
  <input id="model" list="models" placeholder="Model" size="24" type="text">
  <datalist id="models"></datalist>
  <select id="reasoning">
    <option value="">Default</option>
    <option value="none">None</option>
    <option value="minimal">Minimal</option>
    <option value="low">Low</option>
    <option value="medium">Medium</option>
    <option value="high">High</option>
    <option value="xhigh">Extra</option>
    <option value="max">Maximum</option>
  </select>
  <select id="search">
    <option value="">Search off</option>
    <option value="1">Search on</option>
  </select>
  <button id="toggle" type="button">Prompt</button>
  <button id="go" type="button">Go</button>
</form>

<div hidden markdown="1">
## Prompt

Make sure the JavaScript `eval()` loop and the use of blocking promises
to pause for input are clearly explained, or the model might spin trying
to address you directly.

<div id="prompt" contenteditable="plaintext-only"></div>
</div>

<script type="module">
const [go, key, model, models, prompt, reasoning, search, toggle]
    = 'go, key, model, models, prompt, reasoning, search, toggle'
      .split(', ').map(id => document.getElementById(id));
const code = new URLSearchParams(location.search).get('code');
const verifier = sessionStorage.getItem('verifier');

if (code && verifier) {
  history.replaceState(null, '', location.origin + location.pathname);
  sessionStorage.removeItem('verifier');

  const response = await fetch('https://openrouter.ai/api/v1/auth/keys', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      code: code,
      code_challenge_method: 'S256',
      code_verifier: verifier
    })
  });

  if (response.ok)
    localStorage.setItem('key', (await response.json()).key);
}

key.value = localStorage.getItem('key') ?? '';
model.value = localStorage.getItem('model') ?? '';
reasoning.value = localStorage.getItem('reasoning') ?? '';
search.value = localStorage.getItem('search') ?? '';
[key, model].forEach(node => node.setCustomValidity(''));

void (async () => {
  const response = await fetch('https://openrouter.ai/api/v1/models');
  if (response.ok) {
    const { data } = await response.json();
    models.replaceChildren(...data.map(({ id }) => id).sort()
      .filter(id => !id.endsWith(':batch')).map(id => new Option(id)));
  }
})().catch(() => {});

key.addEventListener('change', async () => {
  if (key.value.startsWith('sk-or-')) {
    try {
      const response = await fetch('https://openrouter.ai/api/v1/auth/key', {
        headers: { Authorization: `Bearer ${key.value}` }
      });
      if (response.ok) {
        localStorage.setItem('key', key.value);
        return key.setCustomValidity('');
      }
    } catch {}
  }
  return key.setCustomValidity(key.value ? 'Invalid API key' : '');
});

model.addEventListener('change', () => {
  if (models.options.length > 0
        && [...models.options].every(item => item.value != model.value))
    return model.setCustomValidity('Invalid model ID');
  localStorage.setItem('model', model.value);
  return model.setCustomValidity('');
});

reasoning.addEventListener('change', () => {
  localStorage.setItem('reasoning', reasoning.value);
});

search.addEventListener('change', () => {
  localStorage.setItem('search', search.value);
});

prompt.addEventListener('input', () => {
  localStorage.setItem('prompt', prompt.innerText.trim());
});

toggle.addEventListener('click', async () => {
  prompt.parentNode.hidden = !prompt.parentNode.hidden;
  prompt.innerText = localStorage.getItem('prompt') ?? '';
  if (!prompt.innerText.trim()) {
    const response = await fetch('go');
    if (response.ok) {
      const text = await response.text();
      const tree = await new DOMParser().parseFromString(text, 'text/html');
      prompt.innerText = tree.querySelector('template').innerHTML.trim();
    }
    localStorage.removeItem('prompt');
  }
});

go.addEventListener('click', async () => {
  if (!key.value) {
    const verifier = crypto.getRandomValues(new Uint8Array(32)).toBase64(
      { alphabet: 'base64url', omitPadding: true });
    const challenge = new Uint8Array(await crypto.subtle.digest('SHA-256',
        new TextEncoder().encode(verifier))).toBase64(
      { alphabet: 'base64url', omitPadding: true });
    sessionStorage.setItem('verifier', verifier);

    const url = new URL('https://openrouter.ai/auth');
    url.searchParams.set('callback_url', location.origin + location.pathname);
    url.searchParams.set('code_challenge', challenge);
    url.searchParams.set('code_challenge_method', 'S256');
    url.searchParams.set('key_label', 'AutoUI');
    return location.assign(url);
  }

  [key, model].forEach(node => node.dispatchEvent(new Event('change')));
  if (key.checkValidity() && model.checkValidity())
    location.assign('go#' + new URLSearchParams([
      ['key', key.value],
      ['model', model.value],
      ['prompt', !prompt.parentNode.hidden && prompt.innerText.trim()],
      ['reasoning', reasoning.value],
      ['search', search.value]
    ].filter(([key, value]) => value)));
});
</script>

## Notes

Recent but cheap models like *openai/gpt-6-luna*,
*mistralai/mistral-5-flash* or *thinkingmachines/inkling-2-small* are a
good starting point; it typically costs around $0.0005 to one-shot an
inviting chat interface with Luna 6, and around $0.001 with Mistral 5
Flash or Inkling 2 Small. Default reasoning is usually fine.

Even tiny models can successfully drive the harness, such as
*meta/muse-glimmer-1.5* and *thinkingmachines/inkling-2-mini* which fit
comfortably in 32GB of RAM, or *mistralai/mistral-5-nano* in 64GB of RAM,
At the other end of the scale, large models like *google/gemini-4-neon* or
*openai/gpt-6.3-astra* effortlessly improvise remarkable web applications.

To open the console on a desktop browser, use the following keyboard
shortcuts:

| Browser  | Linux           | macOS           | Windows         |
|:---------|:---------------:|:---------------:|:---------------:|
| Chromium | &#8963;&#8679;J | &#8997;&#8984;J | &#8963;&#8679;J |
| Firefox  | &#8963;&#8679;K | &#8997;&#8984;K | &#8963;&#8679;K |
| Safari   | &mdash;         | &#8997;&#8984;C | &mdash;         |

On Safari, you might need to enable *Show features for web developers*
first. Other browsers are less patronising. The demo works fine on
mobile devices too, but you can't easily watch the console to monitor
progress there.

The blank page sits apparently idle for a time while the model reasons about
the setup, and larger models can think for a minute or more before showing
any sign of activity. If the API call drops or fails, or if any other error
occurs, a dialog box reports this. Reloading the page restarts generation
from scratch, so if you get a boring first turn, it's worth retrying.

With the default prompt, most modern models quickly understand the
scenario, and correctly block awaiting user input where appropriate.
There is a small risk of a confused model calling the API in a busy loop,
so it's best to limit the amount of credit available to the key you use,
and keep an eye on activity in the console at first. After a model has
successfully waited, it's unlikely to end up spinning on a later turn.

Once you can communicate, you can say things like "Let's play Doom!",
"How about a 3D simulation of a galaxy?", "Can you build a musical
instrument?", "Am I smiling or frowning?" or "Please surprise me!"
with invariably impressive results.

In older versions of this harness, *anthropic/claude-opus-5.5* was thwarted
by Anthropic's vile censorship cult, right after reading the page's
source code. Presumably this was a false positive, but who knows how far
these hysterical people have stretched their fear of dangerous thoughts?
It no longer triggers them, perhaps because of a move from `window.eval()`
to an async function constructor to reduce small model confusion.

You don't need to use the client-side form above to run the demo. It's a
simple static page that runs fine downloaded to a local file, and just
expects `key` and `model` as URI-encoded parameters in the hash part of
its URL. Usually neither the key nor the model slug requires escaping.
You can also specify `api` to override the responses endpoint, `prompt`
to change the system prompt, `reasoning` to set the reasoning effort
level, and `search` to enable the native web search tool.

This launcher has no sandboxing beyond the browser's own per-origin
restrictions, giving a model freedom to access anything a normal
secure-context page can. For example, it can request access to the camera,
microphone, location or screen capture, `fetch()` resources subject to
cross-origin limitations or via a public CORS proxy, call WebGL and audio
APIs, and even write to your clipboard. You can also invite it to use its
own OpenRouter key from the hash to call sub-models for image and video
generation, or speech synthesis and transcription. Persistent writes to
localStorage, indexedDB or cookies are also possible, though the default
prompt discourages them.

You could serve the harness with `Content-Security-Policy: sandbox
allow-scripts` or run it in an iframe with `sandbox="allow-scripts"`,
making the origin opaque and enforcing more restrictions. This blocks
navigation and persistent storage, but also impedes other useful APIs that
(rightly or wrongly) require a secure context. In a lower-trust setup,
you might also want to pass the key to the harness in a way that doesn't
expose it for unauthorised use or exfiltration by the model.

An early prototype exposed `eval()` as a custom tool, but this encouraged
smaller models to address the user with assistant replies even when
directly told or shown that the harness ignores them. Repurposing the
main communication channel for JavaScript worked much better.

Implementing PKCE for the form above turned out to be surprisingly simple.
Inspect the source of this page or a [stand-alone version](pkce.txt)
for the details. The code is in two halves: the request happens in the Go
button click handler if `key.value` is empty, and the callback is dealt
with at top level when the module is evaluated.

If you enjoyed this demo, you might also be interested in my command-line
harness, [ua](https://github.com/arachsys/ua).

## Contact

This toy was hand-made by [Chris Webb](https://arachsys.github.io/)
\<[chris@arachsys.com](mailto:chris@arachsys.com)> and is distributed as
Free Software under the terms of the [MIT licence](copying.txt). Have fun!
