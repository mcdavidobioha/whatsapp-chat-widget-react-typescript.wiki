# Script-Tag Build (no React)

> Available from v0.7.0. Live chat is React-only; everything else on this page works in the script build.

`dist/standalone.global.js` is the same widget as one dependency-free file for sites that do not use React: plain HTML, WordPress, Webflow, Shopify, Squarespace, Wix and anything else that lets you add a `<script>` tag. It has the same markup, styles and keyboard and screen reader behavior as the React component, and a test compares the two.

## Add it with no JavaScript

```html
<script
  src="https://cdn.jsdelivr.net/npm/whatsapp-chat-widget-react@0.8.0/dist/standalone.global.js"
  data-phone="+2348012345678"
  data-title="Chat with Acme"
  data-hint="We usually reply within minutes."
  data-theme="brand"
  data-position="bottom-right"
  data-greeting="Questions? Ask us here."
  defer
></script>
```

Paste it before `</body>` (or in your platform's footer code field). The widget starts as soon as the page is ready. It auto-starts only when the script tag has `data-phone` or `data-config`.

Also on unpkg: `https://unpkg.com/whatsapp-chat-widget-react@0.8.0/dist/standalone.global.js`. **Pin a version** in production. Unpinned URLs are cached for hours by the CDNs and can change under you.

### Subresource Integrity

Because the script runs on your visitors' pages, add an integrity hash so the browser refuses a tampered file:

```html
<script
  src="https://cdn.jsdelivr.net/npm/whatsapp-chat-widget-react@0.8.0/dist/standalone.global.js"
  integrity="sha384-<hash>"
  crossorigin="anonymous"
  data-phone="+2348012345678"
  defer
></script>
```

Compute the hash for any version with:

```bash
curl -sL https://cdn.jsdelivr.net/npm/whatsapp-chat-widget-react@0.8.0/dist/standalone.global.js | openssl dgst -sha384 -binary | openssl base64 -A
```

## Configure with `data-*` attributes

Every option becomes a kebab-case attribute: `showNotificationDot` is `data-show-notification-dot`.

| Value | How to write it | Example |
| --- | --- | --- |
| Text | as is | `data-theme="dark"` |
| Number (`zIndex`, `showAfter`) | digits | `data-show-after="3000"` |
| Boolean (`showNotificationDot`, `defaultOpen`, `deepLink`, `shadowDom`, `includePageContext`) | `true` or `false` | `data-show-notification-dot="true"` |
| Object or array | JSON, in single quotes | `data-agents='[{"id":"a","name":"Ada","phoneNumber":"+2348011111111"}]'` |
| Everything at once | one JSON object | `data-config='{"phoneNumber":"+2348012345678","theme":"brand"}'` |

- A `data-*` attribute wins over the same key in `data-config`.
- Aliases: `data-phone` = `phoneNumber`, `data-account-name` = `title`, `data-welcome-message` = `hint`, `data-include-context` = `includePageContext`.
- Functions (`onSubmit`, `onBeforeHandoff`, `ai`, ...) cannot be written as attributes. Use `WhatsAppChatWidget.init` for those.
- Invalid JSON logs a warning in the console and that attribute is skipped.

## Configure with JavaScript

```html
<script src="https://cdn.jsdelivr.net/npm/whatsapp-chat-widget-react@0.8.0/dist/standalone.global.js"></script>
<script>
  WhatsAppChatWidget.init({
    agents: [
      { id: 'sales', name: 'Ada Obi', role: 'Sales', phoneNumber: '+2348011111111' },
      { id: 'support', name: 'Tunde Bello', role: 'Support', phoneNumber: '+2348022222222' },
    ],
    businessHours: { timezone: 'Africa/Lagos', schedule: { mon: ['09:00', '17:00'], tue: ['09:00', '17:00'] } },
    includePageContext: true,
    webhookUrl: 'https://hooks.example.com/leads',
    onSubmit: function (details, agent) { console.log('lead', details, agent); },
  });
</script>
```

## The global API

| Member | What it does |
| --- | --- |
| `WhatsAppChatWidget.init(config)` | Creates the widget. Calling it again replaces the existing widget. |
| `.open()` / `.close()` | Opens or closes the form, for your own buttons. |
| `.toggle()` | Opens it when closed and closes it when open. |
| `.openWithDraft({ name?, subject?, message?, agentId? })` | Opens the form, fills the fields, selects the agent and focuses the first empty field. |
| `.isOpen` | A property: `true` while the form is open, including when the visitor opened it. |
| `.destroy()` | Removes the widget, its styles, timers and listeners. |
| `.createOpenAICompatibleAI(options)` | Builds the `ai` option. See [Bring Your Own AI](Bring-Your-Own-AI). |

Before the widget is on screen (for example while `showAfter` is waiting), `open()` and `toggle()` do nothing, and an `openWithDraft` call is remembered and applied when the widget appears.

```html
<button onclick="WhatsAppChatWidget.openWithDraft({ subject: 'Pro plan', message: 'I would like to know more about Pro.' })">
  Ask about Pro
</button>
```

## Options

The script build takes the same options as the React props (see the [Props Reference](Props-Reference)), except the React-only ones (`className`, `style`, `isOpen`, `onOpenChange`, `hidden`, `hideOnPaths`, `injectStyles`, `transport`, `iconOnly`).

| Option | Notes |
| --- | --- |
| `phoneNumber`, `agents`, `businessHours`, `includePageContext` | As in React. |
| `title`, `hint`, `buttonLabel`, `submitLabel`, `defaultMessage`, `greeting` | Text. |
| `position`, `dir`, `variant`, `size`, `theme`, `accentColor`, `offset`, `zIndex`, `showNotificationDot` | Appearance. |
| `fields`, `messageTemplate`, `labels` | Form and text. |
| `defaultOpen`, `showAfter`, `onOpen`, `onClose` | Visibility and events. |
| `onSubmit` / `onSend` | Called with `(details, agent?)` just before WhatsApp opens. `onSend` is an alias, matching the React name. |
| `webhookUrl`, `onBeforeHandoff` | See [Lead Webhooks](Lead-Webhooks). |
| `ai`, `onDeflection` | See [Bring Your Own AI](Bring-Your-Own-AI). |
| `deepLink` | `true` opens `whatsapp://send?phone=...` (the app) instead of `https://wa.me`. Only use it for mobile-only audiences, because desktop browsers without the app cannot open it. |
| `shadowDom` | `true` by default. See below. |

## Style isolation (Shadow DOM)

By default the widget renders inside a Shadow DOM. Your site's CSS cannot restyle it, and its CSS cannot leak out. This is why it looks the same on every theme.

- The CSS variables `--wa-primary`, `--wa-bg`, `--wa-text`, `--wa-radius` and `--wa-z-index` still work: set them on `:root` or `body` and they pass through the boundary. See [Styling and Theming](Styling-and-Theming).
- Set `shadowDom: false` (or `data-shadow-dom="false"`) to render in the page instead, for example to override styles with your own CSS. The stylesheet is injected once into `<head>` (`#wcr-widget-styles`), however many times `init` runs.
- Inside a Shadow DOM, `document.querySelector` cannot see the widget's elements. Use `shadowDom: false` if a testing or analytics tool needs to.

## Platform guides

Menu names change. If you cannot find a menu, search the platform's help for "custom code" or "code injection".

- **WordPress.** Install a header-and-footer plugin such as WPCode, then add the snippet as a site-wide **footer** script. Avoid editing theme files directly, because theme updates overwrite them.
- **Webflow.** Project Settings, Custom Code, **Footer Code**, then publish the site.
- **Shopify.** Online Store, Themes, Edit code, open `layout/theme.liquid` and paste before `</body>`.
- **Squarespace.** Settings, Advanced, Code Injection, **Footer** (needs a plan that includes code injection).
- **Wix.** Settings, Custom Code, add the snippet to the **Body - end** of all pages (needs a premium plan).
- **Google Tag Manager.** Create a Custom HTML tag with the snippet and fire it on All Pages. Use the JavaScript form (`WhatsAppChatWidget.init`), since `document.currentScript` is not available there.

## Content Security Policy

If your site sends a CSP header, allow the script host in `script-src` (for example `https://cdn.jsdelivr.net`), and allow inline styles in `style-src` (`'unsafe-inline'` or a nonce) because the widget adds a `<style>` element. If you cannot allow that, use the React package with `injectStyles={false}` instead.

## Troubleshooting

- **Nothing appears.** Open the browser console. A missing widget is usually a blocked script (CSP, ad blocker), a missing `data-phone`, or an invalid phone number (the button shows but is disabled).
- **It appears twice.** The snippet is on the page twice, or two tags both have `data-phone`. Only one widget exists at a time: a second `init` replaces the first, so look for two *different* widgets, such as one from a plugin and one pasted by hand.
- **Styles look wrong.** Hard reload. If you set `shadowDom: false`, check for global rules on `button` or `svg` in your theme.
- **`WhatsAppChatWidget is not defined`.** Your own inline script ran before the library loaded. Remove `defer` from the library tag, or call `init` in a `DOMContentLoaded` handler.
- **WhatsApp does not open on a phone.** See [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
