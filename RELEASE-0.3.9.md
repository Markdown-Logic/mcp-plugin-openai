# 0.3.9 OAuth addresses and Markdown Logic Express

- The Markdown Logic server entry in `openai-main/.mcp.json` now declares `authorizationUrl`, `tokenUrl` and `registrationUrl` in `extensions["com.openai"].auth`, as OpenAI's plugin packaging now requires for a public submission with a fixed MCP URL. The values are the ones `https://auth.markdownlogic.com` already publishes in its OAuth metadata; dynamic client registration is unchanged.
- The public plugin is now shown as **Markdown Logic Express**, described as giving an AI assistant Markdown Logic's formatting and conversion services, in every locale. Its package name, endpoint and skills are unchanged.

Skills are unchanged from 0.3.8; see [SOURCE-MANIFEST-0.3.9.json](SOURCE-MANIFEST-0.3.9.json).
