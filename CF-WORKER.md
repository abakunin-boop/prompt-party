# Cloudflare Workers AI — быстрый генератор картинок для Prompt Party

Бесплатно: **~10 000 «нейронов» в день ≈ 170–230 картинок** (обновляется каждый день). Рисует FLUX.1-schnell — та же модель, что и раньше, без очередей.

Нужна разовая настройка (~5 минут). После этого картинки будут появляться за 2–5 секунд.

## Шаг 1. Аккаунт и воркер

1. Зарегистрируйтесь на **https://dash.cloudflare.com** (бесплатно, карта не нужна).
2. Слева в меню: **Compute → Workers & Pages** → **Create application** → **Start with Hello World!**
3. Имя: `prompt-party-img` → **Deploy**.
4. **Edit code** → удалите всё в редакторе → вставьте код из Шага 2 ниже → **Deploy**.

Привязку (Bindings) добавлять НЕ нужно.

## Шаг 2. Код воркера

**Edit code** → удалите всё в редакторе → вставьте код ниже целиком → **Deploy**. Токены не нужны.

```js
const CORS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "POST, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type"
};

export default {
  async fetch(request, env) {
    if (request.method === "OPTIONS") return new Response(null, { headers: CORS });
    if (request.method !== "POST") return new Response("POST only", { status: 405, headers: CORS });
    try {
      const { prompt } = await request.json();
      const p = String(prompt || "").slice(0, 2048);
      let result = null;
      try {
        result = await env.AI.run("@cf/black-forest-labs/flux-1-schnell", { prompt: p, steps: 4 });
      } catch (e1) {
        result = await env.AI.run("@cf/black-forest-labs/flux-1-schnell", { prompt: p });
      }
      if (!result || !result.image) return new Response(JSON.stringify({ error: "no image" }), { status: 500, headers: CORS });
      return new Response(JSON.stringify({ image: result.image }), { headers: Object.assign({ "Content-Type": "application/json" }, CORS) });
    } catch (e) {
      return new Response(JSON.stringify({ error: String(e && e.message || e) }), { status: 500, headers: CORS });
    }
  }
};
```

## Шаг 3. Привязка Workers AI

**Settings → Bindings → + Add binding → Workers AI** → Variable name: **`AI`** → **Add Binding**.

В таблице Bindings должна появиться строка `Workers AI | AI`.

## Шаг 4. Проверка

Откройте `https://prompt-party-img.<ваш-логин>.workers.dev` — должно быть написано **POST only**. Значит, воркер жив.

## Шаг 5. Ссылка в игру

На телефоне в игре: **⚙️** в шапке → после окна с ключом появится окно «Cloudflare Workers AI» → вставьте ссылку воркера → ОК.

Список автоматически передаётся и на телевизор.

## Лимиты и несколько аккаунтов

Один аккаунт Cloudflare = ~200 картинок в день (обновляется в полночь UTC). Игра сама переключается между подключёнными воркерами, когда один упирается в дневной лимит.

Чтобы добавить ещё один аккаунт: зарегистрируйте второй аккаунт Cloudflare, повторите шаги 1–3 (воркер с тем же кодом и той же привязкой AI), затем в игре ⚙️ → вставьте второй URL — он добавится в список. Можно подключить сколько угодно.
