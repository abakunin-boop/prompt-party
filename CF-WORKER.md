# Cloudflare Workers AI — быстрый генератор картинок для Prompt Party

Бесплатно: **~10 000 «нейронов» в день ≈ 170–230 картинок** (обновляется каждый день). Рисует FLUX.1-schnell — та же модель, что и раньше, без очередей.

Нужна разовая настройка (~5 минут). После этого картинки будут появляться за 2–5 секунд.

## Шаг 1. Аккаунт

1. Зарегистрируйтесь на **https://dash.cloudflare.com** (бесплатно, карта не нужна).
2. Слева в меню выберите **Workers & Pages** → **Create** → **Create Worker**.
3. Имя: `prompt-party-img` → **Deploy**.

## Шаг 2. Код

1. Нажмите **Edit code** (Редактировать код).
2. Удалите всё в редакторе и вставьте код ниже целиком.
3. Нажмите **Deploy** (справа сверху).

```js
export default {
  async fetch(request, env) {
    const cors = {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type"
    };
    if (request.method === "OPTIONS") return new Response(null, { headers: cors });
    if (request.method !== "POST") return new Response("POST only", { status: 405, headers: cors });
    try {
      const { prompt, seed, width, height } = await request.json();
      const result = await env.AI.run("@cf/black-forest-labs/flux-1-schnell", {
        prompt: String(prompt || "").slice(0, 2048),
        seed: Number(seed) || 0,
        width: Math.min(1024, Number(width) || 512),
        height: Math.min(1024, Number(height) || 512),
        steps: 4
      });
      return new Response(JSON.stringify({ image: result.image }), {
        headers: Object.assign({ "Content-Type": "application/json" }, cors)
      });
    } catch (e) {
      return new Response(JSON.stringify({ error: String(e && e.message || e) }), { status: 500, headers: cors });
    }
  }
};
```

## Шаг 3. Подключить Workers AI

1. Вернитесь в воркер → **Settings** (Настройки) → **Bindings** → **Add binding**.
2. Тип: **Workers AI**, имя переменной: `AI` → **Deploy**.

## Шаг 4. Ссылка в игру

Скопируйте адрес воркера — он вида `https://prompt-party-img.<ваш-логин>.workers.dev`.

На телефоне в игре: **⚙️** в шапке → после окна с ключом появится окно «Cloudflare Workers AI» → вставьте ссылку → ОК.

Готово. Список автоматически передаётся и на телевизор.

## Лимиты и несколько аккаунтов

Один аккаунт Cloudflare = ~200 картинок в день (обновляется в полночь UTC). Игра сама переключается между подключёнными воркерами, когда один упирается в дневной лимит.

Чтобы добавить ещё один аккаунт: зарегистрируйте второй аккаунт Cloudflare, повторите шаги 1–3 (воркер с тем же кодом), затем в игре ⚙️ → вставьте второй URL — он добавится в список. Можно подключить сколько угодно.
