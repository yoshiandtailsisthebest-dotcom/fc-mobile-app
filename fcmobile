export default {
  async fetch(request) {
    const targetOrigin = "https://web.cloudmoonapp.com";
    const defaultGamePath = "/game/com.ea.gp.fifamobile/";
    const url = new URL(request.url);

    // 1. Serve the main full-screen HTML wrapper on the root path
    if (url.pathname === "/") {
      const html = `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>FC Mobile Web App</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #000000;
      touch-action: none;
    }
    iframe {
      width: 100vw;
      height: 100vh;
      border: none;
      display: block;
    }
  </style>
</head>
<body>
  <iframe 
    src="/play" 
    allow="autoplay; fullscreen; gamepad; microphone; clipboard-read; clipboard-write" 
    allowfullscreen>
  </iframe>
</body>
</html>`;

      return new Response(html, {
        headers: { "Content-Type": "text/html; charset=utf-8" }
      });
    }

    // 2. Proxy the game entry path and all sub-assets/WebSockets
    const targetPath = url.pathname === "/play" ? defaultGamePath : url.pathname;
    const targetUrl = new URL(targetPath + url.search, targetOrigin);

    const modifiedHeaders = new Headers(request.headers);
    modifiedHeaders.set("Host", "web.cloudmoonapp.com");
    modifiedHeaders.set("Origin", targetOrigin);
    modifiedHeaders.set("Referer", targetOrigin + defaultGamePath);

    // Handle WebSocket upgrades for real-time game controls/streaming
    if (request.headers.get("Upgrade") === "websocket") {
      return fetch(targetUrl.toString(), {
        headers: modifiedHeaders
      });
    }

    const proxyRequest = new Request(targetUrl.toString(), {
      method: request.method,
      headers: modifiedHeaders,
      body: request.method !== "GET" && request.method !== "HEAD" ? request.body : null,
      redirect: "follow"
    });

    const response = await fetch(proxyRequest);

    // Strip frame-blocking security headers so the iframe loads cleanly
    const newHeaders = new Headers(response.headers);
    newHeaders.delete("X-Frame-Options");
    newHeaders.delete("Content-Security-Policy");
    newHeaders.set("Access-Control-Allow-Origin", "*");

    return new Response(response.body, {
      status: response.status,
      statusText: response.statusText,
      headers: newHeaders
    });
  }
};

