<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>تست ویجت</title>
<style>
  body { font-family: sans-serif; max-width: 480px; margin: 20px auto; padding: 0 12px; }
  #log { border: 1px solid #ccc; border-radius: 8px; height: 320px; overflow-y: auto; padding: 10px; margin-bottom: 10px; }
  .me { color: #1a56db; margin: 6px 0; }
  .bot { color: #111; margin: 6px 0; }
  .err { color: #c00; margin: 6px 0; }
  form { display: flex; gap: 6px; }
  input { flex: 1; padding: 8px; font-size: 16px; }
  button { padding: 8px 14px; font-size: 16px; }
</style>
</head>
<body>
<h3>تست ویجت</h3>
<div id="log"></div>
<form id="f">
  <input id="msg" maxlength="1000" placeholder="پیام خود را بنویسید" required>
  <button type="submit">ارسال</button>
</form>

<script>
const WIDGET_ID = "w_bfe867d112914119bf862e010e671487";
const URL_CHAT = "https://ai-assistant-platform.ebief89.workers.dev/v1/widget/" + WIDGET_ID + "/chat";
const log = document.getElementById("log");

function add(text, cls) {
  const p = document.createElement("div");
  p.className = cls;
  p.textContent = text;
  log.appendChild(p);
  log.scrollTop = log.scrollHeight;
}

document.getElementById("f").addEventListener("submit", async (e) => {
  e.preventDefault();
  const input = document.getElementById("msg");
  const text = input.value.trim();
  if (!text) return;
  add("شما: " + text, "me");
  input.value = "";
  try {
    const res = await fetch(URL_CHAT, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ content: text })
    });
    const data = await res.json().catch(() => ({}));
    if (res.ok && data.ok) {
      add("ربات: " + data.reply.content, "bot");
    } else if (res.status === 403) {
      add("خطا ۴۰۳: دامنه‌ی این صفحه مجاز نیست.", "err");
    } else if (res.status === 404) {
      add("خطا ۴۰۴: شناسه‌ی ویجت پیدا نشد.", "err");
    } else if (res.status === 429) {
      add("خطا ۴۲۹: تعداد پیام‌ها به حد مجاز رسیده است.", "err");
    } else {
      add("خطا " + res.status + ": " + (data.error || "نامشخص"), "err");
    }
  } catch (err) {
    add("خطای شبکه: " + err.message, "err");
  }
});
</script>
  } catch (err) {
    add("خطای شبکه: " + err.message, "err");
  }
});
</script>
<script src="https://ai-assistant-platform.ebief89.workers.dev/v1/widget/w_bfe867d112914119bf862e010e671487/embed.js"></script>
</body>
</html>
