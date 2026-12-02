# Right-to-Left and Translations

## Text direction

| `dir` value | Behavior |
| --- | --- |
| `auto` (default) | Follows the page: if your `<html dir="rtl">` is set, the widget is right-to-left. |
| `rtl` | Force right-to-left for the widget only. |
| `ltr` | Force left-to-right for the widget only. |

The layout uses CSS logical properties, so padding, borders, the status dot, the agent cards and the close button all mirror automatically. For the corner of the screen, use `position="bottom-end"` (or `bottom-start`), which flips with the direction. `bottom-right` and `bottom-left` stay physical.

## Translating the text

Four props hold visible text, and `labels` holds the rest.

| Where | Props |
| --- | --- |
| Launcher | `buttonLabel` |
| Form header and help | `title`, `hint` |
| Submit button | `submitLabel` |
| Everything else | `labels`: `name`, `subject`, `message`, `close`, `fillAll`, `invalidNumber`, `online`, `offline`, `offlineMessage`, `chooseAgent` |
| AI helpers | `labels`: `polish`, `polishing`, `undo`, `polished`, `polishFailed`, `routedTo` (use `{name}` for the agent), `thinking`, `instantReplyTitle`, `solved`, `needHuman`, `resolved`, `handoffReady`, `openWhatsApp` |
| Live chat | `labels`: `conversation`, `composer`, `send`, `sending`, `sent`, `delivered`, `sendFailed`, `retry`, `continueOnWhatsApp`, `endChat`, `you`, `agent` |

Also translate `greeting`, and the `offlineMessage` inside `businessHours` (it takes priority over `labels.offlineMessage`). Agent names and roles are your own text.

### Arabic example

```tsx
<WhatsAppChat
  phoneNumber="+9715551234"
  dir="rtl"
  position="bottom-end"
  title="كيف يمكننا مساعدتك؟"
  hint="جهّز رسالة هنا ثم راجعها وأرسلها في واتساب."
  buttonLabel="تحدث عبر واتساب"
  submitLabel="فتح في واتساب"
  labels={{
    name: 'الاسم',
    subject: 'الموضوع',
    message: 'الرسالة',
    close: 'إغلاق',
    fillAll: 'يرجى ملء جميع الحقول.',
    invalidNumber: 'رقم الهاتف غير صالح.',
    online: 'متصل',
    offline: 'غير متصل',
  }}
/>
```

### Switching language with your app

Build the props from your i18n library:

```tsx
const t = useTranslation(); // your i18n hook

<WhatsAppChat
  phoneNumber="+12025550123"
  dir={t.dir}
  title={t('chat.title')}
  buttonLabel={t('chat.launcher')}
  labels={{ name: t('chat.name'), subject: t('chat.subject'), message: t('chat.message') }}
/>
```

## The message sent to WhatsApp

The text that arrives in WhatsApp uses English field names by default (`Name:`, `Subject:`). To send it in another language, use `messageTemplate`:

```tsx
<WhatsAppChat
  phoneNumber="+9715551234"
  messageTemplate={({ name, subject, message }) => `الاسم: ${name}\nالموضوع: ${subject}\n\n${message}`}
/>
```

The page-context footer (`Page:`, `URL:`, `Source:`) is English unless you build your own text from `details.page`. `label` changes only the title line.
