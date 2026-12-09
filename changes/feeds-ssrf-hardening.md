---
agent: patch
---
A feed or page the agent did not choose itself — a redirect target, or a feed auto-discovered from an untrusted page's HTML — is now fetched through the same SSRF protection as reading an article: only public http/https addresses, pinned to a validated public IP. A redirect or a discovered link can no longer send the agent to a link-local or internal address. A feed URL the owner subscribes to themselves still reaches any address they choose.
<!-- zh -->
agent 并非自己选定的 feed 或页面——跳转目标、或从不可信页面 HTML 自动发现的 feed——现在都和阅读文章一样走同一套 SSRF 防护：只允许公网 http/https 地址，并固定到已校验的公网 IP。跳转或被发现的链接无法再把 agent 指向链路本地或内网地址。而 owner 自己订阅的 feed URL 仍可指向其选择的任意地址。
