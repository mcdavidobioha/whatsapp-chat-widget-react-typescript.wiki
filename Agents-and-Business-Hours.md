# Agents and Business Hours

Two features that work together: let visitors choose who to talk to, and show whether that person or team is available.

## Agents (people or departments)

```tsx
<WhatsAppChat
  title="Talk to us"
  agents={[
    { id: 'sales',   name: 'Ada Obi',     role: 'Sales',            phoneNumber: '+2348011111111' },
    { id: 'support', name: 'Tunde Bello', role: 'Customer support', phoneNumber: '+2348022222222' },
    { id: 'billing', name: 'Chioma Eze',  role: 'Billing',          phoneNumber: '+2348033333333', avatar: '/team/chioma.jpg' },
  ]}
/>
```

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Unique id. Also passed back to `onSend`. |
| `name` | yes | Display name. |
| `phoneNumber` | yes | This agent's WhatsApp number (international format). |
| `role` | no | Role or department shown under the name. |
| `avatar` | no | Image URL. Initials are shown when omitted. |
| `businessHours` | no | This agent's own hours. Falls back to the top-level `businessHours`. |

How it behaves:

- **Two or more agents:** a picker appears at the top of the form (a native radio group, so keyboard and screen readers work). The chat opens with the selected agent's number.
- **One agent:** that agent's number is used and no picker is shown.
- **No agents:** the top-level `phoneNumber` is used.
- **Preselection:** the first agent who is online is selected. If none are online (or no hours are set), the first agent is selected.
- **`onSend(details, agent)`** receives the selected agent as its second argument, which is handy for analytics.

## Business hours

```tsx
<WhatsAppChat
  phoneNumber="+2348011111111"
  businessHours={{
    timezone: 'Africa/Lagos',
    schedule: {
      mon: ['09:00', '17:00'],
      tue: ['09:00', '17:00'],
      wed: ['09:00', '17:00'],
      thu: ['09:00', '17:00'],
      fri: ['09:00', '17:00'],
      sat: null,
    },
    offlineMessage: 'We reply Monday to Friday, 9am to 5pm (WAT).',
  }}
/>
```

| Field | Meaning | Default |
| --- | --- | --- |
| `timezone` | IANA timezone of the schedule, such as `Africa/Lagos` or `America/New_York`. | required |
| `schedule` | Opening hours per day (see below). | required |
| `offlineMessage` | Notice shown while closed. | "We're offline right now. Leave a message and we'll reply when we're back." (editable through `labels.offlineMessage`) |
| `allowOfflineMessages` | Set `false` to disable sending while closed. | `true` |
| `enabled` | Set `false` to ignore the schedule and always show as open. | `true` |

### Schedule rules

- Keys are days: `mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun`. Full names (`Monday`) and any capitalization also work.
- A day is `["09:00", "17:00"]` in 24-hour time, or `null` for closed. A day you leave out is closed.
- The start time is included and the end time is not: `["09:00", "17:00"]` is open at 09:00 and closed at 17:00. Use `"24:00"` as the end to stay open until midnight.
- A range cannot cross midnight. For a late shift, close at `"24:00"` on one day and open at `"00:00"` on the next.
- The schedule is evaluated in the schedule's `timezone`, not the visitor's, and follows daylight saving changes.
- A broken schedule or unknown timezone fails open: the business shows as open and one warning is logged to the console. A misconfiguration never hides your contact button.

### What visitors see

- **Header status:** "Online" (filled dot) or "Offline" (hollow dot). The state is shown as text and dot shape, not color alone.
- **Offline notice:** a short note above the form while closed.
- **Sending while closed:** allowed by default, because WhatsApp messages are asynchronous. With `allowOfflineMessages: false` the submit button is disabled while closed.
- **Live updates:** the status refreshes every minute, so a page left open flips to Online or Offline on its own.
- **Server rendering:** the status is computed after the page loads, so server and client HTML match and there are no hydration warnings. Nothing is shown for a moment before mount.

## Combining both

Give each agent their own hours, with a team-wide fallback:

```tsx
<WhatsAppChat
  agents={[
    { id: 'sales', name: 'Ada Obi', role: 'Sales', phoneNumber: '+2348011111111' },
    { id: 'support', name: 'Tunde Bello', role: 'Support', phoneNumber: '+2348022222222',
      businessHours: { timezone: 'Africa/Lagos', schedule: { mon: ['08:00', '20:00'], tue: ['08:00', '20:00'] } } },
  ]}
  businessHours={{
    timezone: 'Africa/Lagos',
    schedule: { mon: ['09:00', '17:00'], tue: ['09:00', '17:00'], wed: ['09:00', '17:00'], thu: ['09:00', '17:00'], fri: ['09:00', '17:00'] },
  }}
/>
```

Ada uses the team hours; Tunde uses his own. Each card in the picker shows that agent's status.

## Checking hours yourself

```ts
import { isOpenNow } from 'whatsapp-chat-widget-react';

isOpenNow({ timezone: 'Africa/Lagos', schedule: { mon: ['09:00', '17:00'] } }); // true or false right now
```
