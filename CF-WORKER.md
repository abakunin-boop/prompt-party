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

Перед вставкой замените `ВСТАВЬ_ТОКЕН` на ваш API-токен (Шаг 3). Account ID уже вписан.

```js
const ACCOUNT_ID = "f26b6a10c203fc6b8584412678b55c0b";
const API_TOKEN = "ВСТАВЬ_ТОКЕН";

const CORS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "POST, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type"
};

export default {
  async fetch(request) {
    if (request.method === "OPTIONS") return new Response(null, { headers: CORS });
    if (request.method !== "POST") return new Response("POST only", { status: 405, headers: CORS });
    try {
      const { prompt, seed, width, height } = await request.json();
      const res = await fetch("https://api.cloudflare.com/client/v4/accounts/" + ACCOUNT_ID + "/ai/run/@cf/black-forest-labs/flux-1-schnell", {
        method: "POST",
        headers: { "Authorization": "Bearer " + API_TOKEN, "Content-Type": "application/json" },
        body: JSON.stringify({
          prompt: String(prompt || "").slice(0, 2048),
          seed: Number(seed) || 0,
          width: Math.min(1024, Number(width) || 512),
          height: Math.min(1024, Number(height) || 512),
          steps: 4
        })
      });
      const j = await res.json();
      const image = j && j.result && j.result.image;
      if (!image) return new Response(JSON.stringify({ error: (j && j.errors && j.errors[0] && j.errors[0].message) || "no image" }), { status: 500, headers: CORS });
      return new Response(JSON.stringify({ image: image }), { headers: Object.assign({ "Content-Type": "application/json" }, CORS) });
    } catch (e) {
      return new Response(JSON.stringify({ error: String(e && e.message || e) }), { status: 500, headers: CORS });
    }
  }
};
```

## Шаг 3. API-токен

1. В левом меню дашборда: **AI** → кнопка **Use REST API** (или раздел API tokens).
2. **Create API Token** → скопируйте токен.
3. Вставьте его в код воркера вместо `ВСТАВЬ_ТОКЕН` → **Deploy**.

## Шаг 4. Проверка

Откройте `https://prompt-party-img.<ваш-логин>.workers.dev` — должно быть написано **POST only**. Значит, воркер жив.

## Шаг 5. Ссылка в игру

На телефоне в игре: **⚙️** в шапке → после окна с ключом появится окно «Cloudflare Workers AI» → вставьте ссылку воркера → ОК.

Список автоматически передаётся и на телевизор.

## Лимиты и несколько аккаунтов

Один аккаунт Cloudflare = ~200 картинок в день (обновляется в полночь UTC). Игра сама переключается между подключёнными воркерами, когда один упирается в дневной лимит.

Чтобы добавить ещё один аккаунт: зарегистрируйте второй аккаунт Cloudflare, повторите шаги 1–3 (воркер с тем же кодом, но токен от второго аккаунта), затем в игре ⚙️ → вставьте второй URL — он добавится в список. Можно подключить сколько угодно.
