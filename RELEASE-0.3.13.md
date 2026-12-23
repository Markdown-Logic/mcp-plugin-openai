# 0.3.13 OpenID settings

The Markdown Logic server entry also declares `oidcConfigurationUrl` and `oidcScopesSupported`, the two stored settings OpenAI still marked **Removed** when 0.3.12 was uploaded. Both hold the values `https://auth.markdownlogic.com/.well-known/openid-configuration` publishes. The scopes requested when someone signs in (`defaultScopes`) are unchanged. A test now fails if any stored OAuth setting is missing from the package.

Markdown Logic Express, skills and help change only their version.
