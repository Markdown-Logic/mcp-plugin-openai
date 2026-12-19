# 0.3.11 complete OAuth settings

0.3.9 and 0.3.10 declared only `authorizationUrl`, `tokenUrl` and `registrationUrl`. Because OpenAI replaces its stored OAuth settings with the uploaded `auth` block, going live with them would have cleared the scopes, revocation URL, resource and other settings OpenAI had read from the server. The Markdown Logic server entry now declares all of them, with the values `https://auth.markdownlogic.com` and `https://mcp.markdownlogic.com` publish in their OAuth metadata:

- `authorizationServerBase`, `authorizationUrl`, `tokenUrl`, `registrationUrl`, `revocationUrl` and `resource`
- `scopesSupported` and `defaultScopes`: `documents:read`, `documents:write`, `projects:read`, `releases:read`; `baseScopes` empty
- `tokenEndpointAuthMethodsSupported`: `client_secret_basic`, `client_secret_post`, `none`
- `authorizationResponseIssParameterSupported`: false; `oidcEnabled`: true
- dynamic client registration, as before

Markdown Logic Express, skills and help are unchanged apart from the version.
