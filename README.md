# RoosPlus Website Builder

Turn a business idea into a private RoosPlus website draft, check the details in chat, review the design with Alex and request changes before launch.

It works the same way in Claude and ChatGPT: one skill, one connection and the same tools.

## Use it

Ask, for example:

- "Start a private website for my Toronto pizza shop."
- "Show me a private preview for a photography studio."
- "Open my current RoosPlus draft."

No RoosPlus account or API key is needed to start a draft. Registration, email verification and publication happen on RoosPlus.

## What to expect

- Some business types support private previews only. The assistant checks the current rules for your type before building.
- Restaurants, pizza shops, cafés, bakeries and bars can start from a ready-made design. It needs no AI processing.
- An AI design is generated only after you give permission for private AI processing. It can take several minutes and does not create AI pictures. You can add your own photos on RoosPlus.
- Private preview links work once and expire after ten minutes. Guest access and drafts also expire; see the privacy notice.
- After email verification, a new website is saved privately. An eligible owner starts the free website trial by publishing from Website Setup.
- A draft does not activate orders, payments or appointments.

## What it connects to

The plugin contains one skill, `build-website`, and connects to one remote server: `https://roosplus.net/website-studio/guest/mcp`. It runs no local scripts or hooks. The business details you supply for a draft are sent to RoosPlus.

`.mcp.json` configures the connection for Claude and `mcp.json` configures it for ChatGPT. Keep the address the same in both.

## Install

In Claude Code:

```
/plugin install roosplus-website-builder --marketplace roosplus/RoosPlus-Website-Builder
```

In the Claude app, add the connector once:

1. Open [Connectors](https://claude.ai/customize/connectors), choose Add, then Add custom connector.
2. Paste this address into Server URL. If the form opened from the plugin's Set up button, the address may be empty, so paste it there too.

   ```
   https://roosplus.net/website-studio/guest/mcp
   ```

3. Choose Connect, then start a new chat and say what business the website is for.

On a Team or Enterprise plan, an owner adds the connector in Organization settings, Connectors. Each member then opens Connectors and chooses Connect.

You do not need a RoosPlus account, a client ID or a secret to start.

## Links

- [Website Builder](https://roosplus.net/website-builder)
- [Support](https://roosplus.net/website-builder/support)
- [Privacy](https://roosplus.net/website-builder/privacy)
- [Terms](https://roosplus.net/website-builder/terms)

## License

The plugin files are under the [MIT license](LICENSE). The RoosPlus name and logo, including the icon files, are not covered by it and remain the property of RoosPlus. The RoosPlus website and service have their own [terms](https://roosplus.net/website-builder/terms).
