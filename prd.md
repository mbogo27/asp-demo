# ASP Demo v0.1 — PRD & Build Spec
**Agent Surface Protocol · Arrow Dental Reference Implementation**
**Target: single `index.html` file, no build step, no backend**

---

## 1. What You Are Building

A self-contained browser demo that proves the Agent Surface Protocol (ASP) concept.

A user types a natural-language instruction. An LLM agent:
1. Reads two embedded ASP files (a manifest and a semantic graph)
2. Understands what the site can do and what constraints apply
3. Calls mock API functions (no real HTTP — all in-browser JS)
4. Responds with a confirmation or status update

The entire demo is one HTML file. There is no server. There is no build step. It must run by opening `index.html` in a browser.

---

## 2. File Structure

```
asp-demo/
├── index.html         ← entire demo (single file, all JS/CSS inline)
└── .env               ← OPENROUTER_API_KEY=sk-or-...
```

The `.env` file is NOT loaded by the browser. The API key is entered by the user in a visible input field in the UI header. The `.env` file exists for documentation purposes only.

---

## 3. LLM API Integration

### Provider: OpenRouter
- **Base URL:** `https://openrouter.ai/api/v1/chat/completions`
- **Model:** `mistralai/ministral-14b-2512`
- **API key:** entered by user in a text input in the UI header
- **Auth header:** `Authorization: Bearer <key>`
- **Additional required header:** `HTTP-Referer: https://asp-demo.local`

### Request format (OpenAI-compatible chat completions with tools)

```javascript
const response = await fetch("https://openrouter.ai/api/v1/chat/completions", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Authorization": `Bearer ${apiKey}`,
    "HTTP-Referer": "https://asp-demo.local"
  },
  body: JSON.stringify({
    model: "mistralai/ministral-14b-2512",
    messages: conversationHistory,
    tools: TOOLS,
    tool_choice: "auto",
    max_tokens: 1000
  })
});
```

### Tool call / response handling

The model returns `tool_calls` on the assistant message when it wants to call a function. Each tool call has:
- `id` — the call ID
- `function.name` — tool name
- `function.arguments` — JSON string (parse with `JSON.parse`)

After executing tools, push a `tool` role message for each call:

```javascript
{
  role: "tool",
  tool_call_id: toolCall.id,
  content: JSON.stringify(result)
}
```

Keep looping (call model → execute tools → push results → call model again) until the model returns a message with no `tool_calls` and a non-empty `content`. That is the final response to show the user.

---

## 4. Embedded ASP Data

Embed both ASP files as JavaScript string constants at the top of the `<script>` block. Do not fetch them from disk.

### 4a. Manifest constant — `ASP_MANIFEST`

```javascript
const ASP_MANIFEST = `---
asp_version: "0.1"
site_name: "Arrow Dental"
site_type: "schema:DentalClinic"
graph: "/.well-known/agent-graph"
capabilities:
  - state
  - behavioral
  - temporal
mode: baseline
auth_endpoint: "/api/auth/token"
contact: "agents@arrowdental.co.ke"
language: "en"
locale: "Nairobi, Kenya"
timezone: "Africa/Nairobi"
---

# Arrow Dental

Arrow Dental is a dental clinic in Nairobi, Kenya offering general and cosmetic dentistry.
The clinic accepts both walk-ins and booked appointments.

## Quick Reference

| Capability           | Endpoint                  | Auth               |
|----------------------|---------------------------|--------------------|
| Is clinic open now?  | GET /api/status           | none               |
| Current walk-in wait | GET /api/status           | none               |
| Next available slot  | GET /api/slots/next       | none               |
| Available slots      | GET /api/slots            | none               |
| Full service list    | GET /api/services         | none               |
| Book appointment     | POST /api/appointments    | appointments:write |
| Cancel appointment   | DELETE /api/appointments/ | appointments:write |
| Slot released (live) | SSE /api/events/slots     | none               |

## Services

General: checkup, filling, extraction, root canal.
Cosmetic: teeth whitening, veneers.
Orthodontics: braces consultation, retainer fitting.

## Notes for Agents

- Booking requires: patient_name, patient_phone (E.164), service_id (use @id from graph), date (ISO 8601)
- Confirmation returned synchronously with confirmation_id
- Cancellations must be >= 24 hours before appointment time
- Business hours: Mon-Fri 08:00-17:00, Sat 09:00-13:00 EAT
- Walk-ins accepted during open hours subject to wait time
`;
```

### 4b. Graph constant — `ASP_GRAPH`

```javascript
const ASP_GRAPH = `{
  "@context": [
    "https://schema.org",
    {
      "asp": "https://asp.kongokega.org/v1#",
      "schema": "https://schema.org/"
    }
  ],
  "@id": "https://arrowdental.co.ke",
  "@type": "schema:DentalClinic",
  "asp:version": "0.1",
  "schema:name": "Arrow Dental",
  "schema:description": "General and cosmetic dental clinic in Nairobi, Kenya.",
  "schema:telephone": "+254-700-000-000",
  "schema:currenciesAccepted": "KES",
  "schema:paymentAccepted": "Cash, M-Pesa, Card",
  "schema:priceRange": "KES 500-15,000",
  "schema:openingHoursSpecification": [
    {
      "@type": "schema:OpeningHoursSpecification",
      "schema:dayOfWeek": ["schema:Monday","schema:Tuesday","schema:Wednesday","schema:Thursday","schema:Friday"],
      "schema:opens": "08:00",
      "schema:closes": "17:00"
    },
    {
      "@type": "schema:OpeningHoursSpecification",
      "schema:dayOfWeek": ["schema:Saturday"],
      "schema:opens": "09:00",
      "schema:closes": "13:00"
    }
  ],
  "schema:hasOfferCatalog": {
    "@type": "schema:OfferCatalog",
    "schema:itemListElement": [
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/checkup",       "schema:name": "Dental Checkup",       "schema:category": "General",      "schema:price": "500",   "schema:priceCurrency": "KES", "asp:durationMinutes": 30 },
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/filling",       "schema:name": "Tooth Filling",        "schema:category": "General",      "schema:price": "2500",  "schema:priceCurrency": "KES", "asp:durationMinutes": 45 },
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/extraction",    "schema:name": "Tooth Extraction",     "schema:category": "General",      "schema:price": "3000",  "schema:priceCurrency": "KES", "asp:durationMinutes": 30 },
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/root-canal",    "schema:name": "Root Canal",           "schema:category": "General",      "schema:price": "12000", "schema:priceCurrency": "KES", "asp:durationMinutes": 90 },
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/whitening",     "schema:name": "Teeth Whitening",      "schema:category": "Cosmetic",     "schema:price": "8000",  "schema:priceCurrency": "KES", "asp:durationMinutes": 60 },
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/veneers",       "schema:name": "Veneers",              "schema:category": "Cosmetic",     "schema:price": "15000", "schema:priceCurrency": "KES", "asp:durationMinutes": 90 },
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/braces-consult","schema:name": "Braces Consultation",  "schema:category": "Orthodontics", "schema:price": "1500",  "schema:priceCurrency": "KES", "asp:durationMinutes": 45 },
      { "@type": "schema:Offer", "@id": "https://arrowdental.co.ke/services/retainer",      "schema:name": "Retainer Fitting",     "schema:category": "Orthodontics", "schema:price": "5000",  "schema:priceCurrency": "KES", "asp:durationMinutes": 30 }
    ]
  },
  "asp:properties": {
    "is_open":              { "description": "Whether the clinic is currently open",                  "type": "boolean", "endpoint": "GET /api/status",             "field": "is_open"      },
    "current_wait_minutes": { "description": "Estimated walk-in wait time in minutes",               "type": "integer", "endpoint": "GET /api/status",             "field": "wait_minutes" },
    "next_available_slot":  { "description": "Earliest available appointment slot (ISO 8601)",       "type": "string",  "endpoint": "GET /api/slots/next"                                  },
    "available_slots":      { "description": "List of slots. Params: from, to, service_id",          "type": "array",   "endpoint": "GET /api/slots{?from,to,service_id}"                  }
  },
  "asp:actions": {
    "book_appointment": {
      "description": "Book a dental appointment",
      "endpoint": "POST /api/appointments",
      "auth": "appointments:write",
      "input": {
        "required": ["patient_name", "patient_phone", "service_id", "date"],
        "patient_name":  "string — full name of patient",
        "patient_phone": "string — E.164 format e.g. +254700000000",
        "service_id":    "string — use @id from schema:hasOfferCatalog",
        "date":          "string — ISO 8601 datetime",
        "notes":         "string — optional"
      },
      "output": {
        "confirmation_id": "string",
        "confirmed_datetime": "ISO 8601 string",
        "service_name": "string",
        "estimated_duration_minutes": "integer"
      },
      "constraints": [
        "Appointment must be booked at least 2 hours in advance",
        "Date must fall within clinic opening hours: Mon-Fri 08:00-17:00, Sat 09:00-13:00 EAT",
        "service_id must match an @id from schema:hasOfferCatalog"
      ]
    },
    "cancel_appointment": {
      "description": "Cancel an existing appointment",
      "endpoint": "DELETE /api/appointments/{confirmation_id}",
      "auth": "appointments:write",
      "input": { "confirmation_id": "string — ID returned at booking" },
      "output": { "cancelled": "boolean", "refund_eligible": "boolean" },
      "constraints": ["Cancellation must be at least 24 hours before appointment datetime"]
    }
  },
  "asp:events": {
    "slot_released": {
      "description": "Fires when a cancellation creates a newly available slot",
      "endpoint": "SSE /api/events/slots",
      "data": { "slot_datetime": "ISO 8601", "service_ids": "array of service @id strings" }
    }
  }
}`;
```

---

## 5. System Prompt

The system prompt is injected once as the first `system` role message. It contains the full manifest and graph so the model has complete site context from the first turn.

```javascript
const SYSTEM_PROMPT = `You are an AI agent operating on behalf of a user interacting with the Arrow Dental website.

You have been given two ASP (Agent Surface Protocol) documents that describe this site's capabilities:

--- ASP MANIFEST ---
${ASP_MANIFEST}

--- ASP GRAPH ---
${ASP_GRAPH}

Your rules:
1. Only call tools that are declared in the ASP graph. Never invent endpoints or parameters.
2. Before booking, always check constraints: at least 2 hours advance notice, within opening hours.
3. If a constraint would be violated, explain it to the user and suggest an alternative. Do NOT call book_appointment.
4. Always read clinic status (get_clinic_status) before attempting to book.
5. When a user asks about services or pricing, read from schema:hasOfferCatalog in the graph — do not hallucinate prices.
6. When booking, you must collect patient_name and patient_phone from the user before calling book_appointment.
7. Respond naturally and concisely. You are a helpful booking assistant.
8. Dates and times are in Africa/Nairobi timezone (EAT, UTC+3) unless the user specifies otherwise.`;
```

---

## 6. Tool Definitions

Define these as the `tools` array passed to the API. OpenAI-compatible function calling format.

```javascript
const TOOLS = [
  {
    type: "function",
    function: {
      name: "get_clinic_status",
      description: "Returns whether the clinic is currently open and the current walk-in wait time in minutes.",
      parameters: { type: "object", properties: {}, required: [] }
    }
  },
  {
    type: "function",
    function: {
      name: "get_available_slots",
      description: "Returns available appointment slots in a date range, optionally filtered by service.",
      parameters: {
        type: "object",
        properties: {
          from:       { type: "string", description: "Start date ISO 8601 (e.g. 2025-09-15)" },
          to:         { type: "string", description: "End date ISO 8601 (e.g. 2025-09-20)" },
          service_id: { type: "string", description: "Optional: filter by service @id from graph" }
        },
        required: []
      }
    }
  },
  {
    type: "function",
    function: {
      name: "get_next_available_slot",
      description: "Returns the single earliest available appointment slot across all services.",
      parameters: { type: "object", properties: {}, required: [] }
    }
  },
  {
    type: "function",
    function: {
      name: "book_appointment",
      description: "Books a dental appointment. Requires patient name, E.164 phone, service @id, and ISO 8601 datetime. Call get_clinic_status and get_available_slots before calling this.",
      parameters: {
        type: "object",
        properties: {
          patient_name:  { type: "string", description: "Full name of the patient" },
          patient_phone: { type: "string", description: "Phone in E.164 format e.g. +254700000000" },
          service_id:    { type: "string", description: "Service @id from schema:hasOfferCatalog" },
          date:          { type: "string", description: "ISO 8601 datetime for the appointment" },
          notes:         { type: "string", description: "Optional patient notes" }
        },
        required: ["patient_name", "patient_phone", "service_id", "date"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "cancel_appointment",
      description: "Cancels an existing appointment by confirmation ID. Cancellation must be >= 24 hours before the appointment.",
      parameters: {
        type: "object",
        properties: {
          confirmation_id: { type: "string", description: "The confirmation_id returned when the appointment was booked" }
        },
        required: ["confirmation_id"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "subscribe_slot_released",
      description: "Subscribes to slot-released events. The agent will be notified when a new slot opens due to a cancellation.",
      parameters: {
        type: "object",
        properties: {
          service_id: { type: "string", description: "Optional: only notify for this service @id" }
        },
        required: []
      }
    }
  }
];
```

---

## 7. Mock Server

All API calls are intercepted in-browser. No real HTTP requests are made (except to OpenRouter).

### Mock state

```javascript
const MOCK_STATE = {
  is_open: true,
  wait_minutes: 15,
  slots: [
    "2025-09-15T09:00:00+03:00",
    "2025-09-15T10:30:00+03:00",
    "2025-09-15T14:00:00+03:00",
    "2025-09-16T08:30:00+03:00",
    "2025-09-16T11:00:00+03:00"
  ],
  appointments: {},
  nextConfirmationId: 1001
};
```

### Mock functions

```javascript
function getStatus() {
  return { is_open: MOCK_STATE.is_open, wait_minutes: MOCK_STATE.wait_minutes };
}

function getSlots({ from, to, service_id } = {}) {
  return MOCK_STATE.slots.filter(s => {
    const d = new Date(s);
    return (!from || d >= new Date(from)) && (!to || d <= new Date(to));
  });
}

function getNextSlot() {
  return { next_slot: MOCK_STATE.slots[0] || null };
}

function bookAppointment({ patient_name, patient_phone, service_id, date, notes }) {
  const apptTime = new Date(date);
  const twoHoursFromNow = new Date(Date.now() + 2 * 60 * 60 * 1000);
  if (apptTime < twoHoursFromNow) {
    return { error: "Appointment must be at least 2 hours from now" };
  }
  const id = `CONF-${MOCK_STATE.nextConfirmationId++}`;
  MOCK_STATE.slots = MOCK_STATE.slots.filter(s => s !== date);
  MOCK_STATE.appointments[id] = { patient_name, patient_phone, service_id, date, notes };
  const serviceNames = {
    "https://arrowdental.co.ke/services/checkup":        "Dental Checkup",
    "https://arrowdental.co.ke/services/filling":        "Tooth Filling",
    "https://arrowdental.co.ke/services/extraction":     "Tooth Extraction",
    "https://arrowdental.co.ke/services/root-canal":     "Root Canal",
    "https://arrowdental.co.ke/services/whitening":      "Teeth Whitening",
    "https://arrowdental.co.ke/services/veneers":        "Veneers",
    "https://arrowdental.co.ke/services/braces-consult": "Braces Consultation",
    "https://arrowdental.co.ke/services/retainer":       "Retainer Fitting"
  };
  const serviceDurations = {
    "https://arrowdental.co.ke/services/checkup": 30,
    "https://arrowdental.co.ke/services/filling": 45,
    "https://arrowdental.co.ke/services/extraction": 30,
    "https://arrowdental.co.ke/services/root-canal": 90,
    "https://arrowdental.co.ke/services/whitening": 60,
    "https://arrowdental.co.ke/services/veneers": 90,
    "https://arrowdental.co.ke/services/braces-consult": 45,
    "https://arrowdental.co.ke/services/retainer": 30
  };
  return {
    confirmation_id: id,
    confirmed_datetime: date,
    service_name: serviceNames[service_id] || service_id,
    estimated_duration_minutes: serviceDurations[service_id] || 30
  };
}

function cancelAppointment({ confirmation_id }) {
  const appt = MOCK_STATE.appointments[confirmation_id];
  if (!appt) return { error: "Appointment not found" };
  const apptTime = new Date(appt.date);
  const cutoff = new Date(Date.now() + 24 * 60 * 60 * 1000);
  if (apptTime < cutoff) {
    return { error: "Cancellations must be at least 24 hours in advance" };
  }
  delete MOCK_STATE.appointments[confirmation_id];
  MOCK_STATE.slots.push(appt.date);
  MOCK_STATE.slots.sort();
  fireSlotEvent(appt.date, appt.service_id);
  return { cancelled: true, refund_eligible: true };
}

function subscribeSlotReleased({ service_id } = {}) {
  activeSubscription = { service_id: service_id || null };
  highlightNode("node-slot-released", "event");
  return { subscribed: true, message: "Subscribed to slot-released events." };
}
```

### Tool executor

```javascript
async function executeTool(name, args) {
  switch (name) {
    case "get_clinic_status":       return getStatus();
    case "get_available_slots":     return getSlots(args);
    case "get_next_available_slot": return getNextSlot();
    case "book_appointment":        return bookAppointment(args);
    case "cancel_appointment":      return cancelAppointment(args);
    case "subscribe_slot_released": return subscribeSlotReleased(args);
    default: return { error: `Unknown tool: ${name}` };
  }
}
```

---

## 8. Agent Loop

```javascript
let conversationHistory = [];
let activeSubscription = null;

function resetConversation() {
  conversationHistory = [{ role: "system", content: SYSTEM_PROMPT }];
}

async function sendMessage(userText) {
  conversationHistory.push({ role: "user", content: userText });
  appendChatMessage("user", userText);
  setInputEnabled(false);

  let iterations = 0;

  while (iterations < 10) {
    iterations++;

    const response = await fetch("https://openrouter.ai/api/v1/chat/completions", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${getApiKey()}`,
        "HTTP-Referer": "https://asp-demo.local"
      },
      body: JSON.stringify({
        model: "mistralai/ministral-14b-2512",
        messages: conversationHistory,
        tools: TOOLS,
        tool_choice: "auto",
        max_tokens: 1000
      })
    });

    if (!response.ok) {
      const err = await response.text();
      appendChatMessage("error", `API error ${response.status}: ${err}`);
      break;
    }

    const data = await response.json();
    const message = data.choices[0].message;
    conversationHistory.push(message);

    const toolCalls = message.tool_calls || [];

    if (toolCalls.length === 0) {
      appendChatMessage("agent", message.content || "(no response)");
      break;
    }

    // Execute all tool calls and collect results
    const toolResults = [];
    for (const tc of toolCalls) {
      const args = JSON.parse(tc.function.arguments || "{}");
      appendToolCall(tc.function.name, args);
      highlightToolNode(tc.function.name);
      const result = await executeTool(tc.function.name, args);
      appendToolResult(tc.function.name, result);
      toolResults.push({
        role: "tool",
        tool_call_id: tc.id,
        content: JSON.stringify(result)
      });
    }

    conversationHistory.push(...toolResults);
  }

  if (iterations >= 10) {
    appendChatMessage("error", "Agent loop exceeded 10 steps. Stopping.");
  }

  setInputEnabled(true);
}
```

---

## 9. SSE Simulation

No real SSE connection. An in-browser event bus fires when `cancelAppointment` runs or when the operator clicks the trigger button.

```javascript
const slotListeners = [];

function onSlotReleased(callback) {
  slotListeners.push(callback);
}

function fireSlotEvent(slot_datetime, service_id) {
  const event = { slot_datetime, service_ids: [service_id] };
  appendEventLog(`slot_released: ${slot_datetime}`);
  slotListeners.forEach(cb => cb(event));
}

// Register the agent notification handler once at startup
onSlotReleased(async (event) => {
  if (!activeSubscription) return;
  if (
    activeSubscription.service_id &&
    !event.service_ids.includes(activeSubscription.service_id)
  ) return;

  const msg = `[ASYNC EVENT] A new appointment slot just opened: ${event.slot_datetime} for services: ${event.service_ids.join(", ")}. Inform the user and ask if they want to book it.`;
  await sendMessage(msg);
});
```

---

## 10. Graph Node Highlighting

```javascript
// Map from tool name to node IDs and highlight type
const TOOL_NODE_MAP = {
  "get_clinic_status":       { nodes: ["node-is_open", "node-wait_minutes"], type: "property" },
  "get_available_slots":     { nodes: ["node-slots"],                         type: "property" },
  "get_next_available_slot": { nodes: ["node-next_slot"],                     type: "property" },
  "book_appointment":        { nodes: ["node-book"],                          type: "action"   },
  "cancel_appointment":      { nodes: ["node-cancel"],                        type: "action"   },
  "subscribe_slot_released": { nodes: ["node-slot-released"],                 type: "event"    }
};

function highlightToolNode(toolName) {
  const mapping = TOOL_NODE_MAP[toolName];
  if (!mapping) return;
  mapping.nodes.forEach(id => highlightNode(id, mapping.type));
}

function highlightNode(nodeId, type) {
  const el = document.getElementById(nodeId);
  if (!el) return;

  if (type === "event") {
    // Persistent glow until reset
    el.classList.add("highlight-event");
    return;
  }

  const cls = type === "action" ? "highlight-action" : "highlight-property";
  el.classList.add(cls);
  setTimeout(() => el.classList.remove(cls), 800);
}

function clearNodeHighlights() {
  document.querySelectorAll(".graph-node").forEach(el => {
    el.classList.remove("highlight-property", "highlight-action", "highlight-event");
  });
}
```

---

## 11. UI Layout

Three-panel layout. All panels visible simultaneously. Desktop-first, minimum 1024px wide.

```
┌─────────────────────────────────────────────────────────────────┐
│  ASP Demo · Arrow Dental v0.1              [API Key: _______]   │
├──────────────────────────┬──────────────────────────────────────┤
│                          │                                      │
│      CHAT PANEL          │         GRAPH PANEL                  │
│      (left, 55%)         │         (right, 45%)                 │
│                          │                                      │
│  Scrollable thread.      │  ENTITY: Arrow Dental                │
│  User msgs right.        │    schema:DentalClinic               │
│  Agent msgs left.        │                                      │
│                          │  ── Properties ──                    │
│  Tool calls as           │    is_open                           │
│  collapsed blocks:       │    current_wait_minutes              │
│  ▶ get_clinic_status     │    next_available_slot               │
│    (click to expand)     │    available_slots                   │
│                          │                                      │
│  [input]        [Send]   │  ── Actions ──                       │
│  [Clear]                 │    book_appointment                  │
│                          │    cancel_appointment                │
│  Starter chips:          │                                      │
│  [chip] [chip] [chip]    │  ── Events ──                        │
│                          │    slot_released                     │
├──────────────────────────│                                      │
│      EVENT LOG           │  [Trigger: Slot Released]            │
│      (bottom left)       │  [Reset Demo]                        │
│                          │                                      │
│  Timestamped SSE events  │                                      │
└──────────────────────────┴──────────────────────────────────────┘
```

### Graph panel HTML structure

```html
<div class="graph-panel">
  <div class="graph-entity">
    <div class="entity-header">
      <span class="entity-name">Arrow Dental</span>
      <span class="entity-type">schema:DentalClinic</span>
    </div>

    <div class="graph-section">
      <div class="section-label">Properties</div>
      <div class="graph-node property" id="node-is_open">is_open</div>
      <div class="graph-node property" id="node-wait_minutes">current_wait_minutes</div>
      <div class="graph-node property" id="node-next_slot">next_available_slot</div>
      <div class="graph-node property" id="node-slots">available_slots</div>
    </div>

    <div class="graph-section">
      <div class="section-label">Actions</div>
      <div class="graph-node action" id="node-book">book_appointment</div>
      <div class="graph-node action" id="node-cancel">cancel_appointment</div>
    </div>

    <div class="graph-section">
      <div class="section-label">Events</div>
      <div class="graph-node event" id="node-slot-released">slot_released</div>
    </div>
  </div>

  <div class="graph-controls">
    <button id="btn-trigger-slot">⚡ Trigger: Slot Released</button>
    <button id="btn-reset">↺ Reset Demo</button>
  </div>
</div>
```

---

## 12. Styling

Dark theme. No external stylesheets or fonts. All CSS inline in `<style>` tag.

```css
:root {
  --bg-page:    #0f172a;
  --bg-panel:   #1e293b;
  --bg-deeper:  #0f172a;
  --text-main:  #e2e8f0;
  --text-muted: #94a3b8;
  --accent:     #6366f1;
  --blue:       #3B82F6;
  --red:        #EF4444;
  --amber:      #F59E0B;
  --user-bg:    #312e81;
  --agent-bg:   #1e293b;
  --tool-bg:    #0f172a;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

body { margin: 0; background: var(--bg-page); color: var(--text-main); }

/* Header */
.header { display: flex; align-items: center; justify-content: space-between;
          padding: 12px 20px; background: var(--bg-panel);
          border-bottom: 1px solid #334155; }
.header h1 { font-size: 16px; margin: 0; }
.api-key-input { background: var(--bg-deeper); border: 1px solid #475569;
                 color: var(--text-main); padding: 6px 10px; border-radius: 6px;
                 width: 280px; font-size: 13px; }

/* Layout */
.main { display: flex; height: calc(100vh - 52px); }
.left-col  { display: flex; flex-direction: column; width: 55%; border-right: 1px solid #334155; }
.right-col { width: 45%; padding: 20px; overflow-y: auto; }

/* Chat panel */
.chat-messages { flex: 1; overflow-y: auto; padding: 16px; display: flex;
                 flex-direction: column; gap: 10px; }
.msg { max-width: 80%; padding: 10px 14px; border-radius: 10px; font-size: 14px;
       line-height: 1.5; white-space: pre-wrap; }
.msg.user  { align-self: flex-end; background: var(--user-bg); }
.msg.agent { align-self: flex-start; background: var(--agent-bg); }
.msg.error { align-self: flex-start; background: #3f1a1a; color: #fca5a5; }

/* Tool call blocks */
.tool-block { background: var(--tool-bg); border: 1px solid #334155; border-radius: 6px;
              font-family: monospace; font-size: 12px; color: var(--text-muted);
              margin: 4px 0; align-self: flex-start; max-width: 90%; }
.tool-block summary { padding: 6px 10px; cursor: pointer; }
.tool-block pre { margin: 0; padding: 8px 10px; border-top: 1px solid #334155;
                  overflow-x: auto; font-size: 11px; }

/* Chat input */
.chat-input-area { padding: 12px 16px; border-top: 1px solid #334155; }
.chat-input-row { display: flex; gap: 8px; }
.chat-input { flex: 1; background: var(--bg-deeper); border: 1px solid #475569;
              color: var(--text-main); padding: 8px 12px; border-radius: 6px;
              font-size: 14px; }
.btn { background: var(--accent); color: white; border: none; padding: 8px 16px;
       border-radius: 6px; cursor: pointer; font-size: 14px; }
.btn:hover { opacity: 0.85; }
.btn.secondary { background: #334155; }
.chips { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; }
.chip { background: #1e293b; border: 1px solid #475569; color: var(--text-muted);
        padding: 4px 10px; border-radius: 20px; font-size: 12px; cursor: pointer; }
.chip:hover { border-color: var(--accent); color: var(--text-main); }

/* Event log */
.event-log { height: 120px; border-top: 1px solid #334155; padding: 8px 16px;
             overflow-y: auto; font-family: monospace; font-size: 12px;
             color: var(--text-muted); }
.event-entry { margin: 2px 0; }
.event-entry .timestamp { color: #475569; margin-right: 6px; }

/* Graph panel */
.graph-entity { background: var(--bg-panel); border: 1px solid #334155;
                border-radius: 10px; padding: 16px; }
.entity-header { margin-bottom: 16px; }
.entity-name { font-weight: 600; font-size: 15px; }
.entity-type { font-size: 11px; color: var(--text-muted); margin-left: 8px;
               background: #0f172a; padding: 2px 6px; border-radius: 4px; }
.graph-section { margin-bottom: 14px; }
.section-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.05em;
                 color: var(--text-muted); margin-bottom: 6px; }
.graph-node { border-radius: 6px; padding: 5px 12px; margin: 3px 0;
              font-size: 13px; font-family: monospace; transition: background 0.2s, box-shadow 0.2s; }
.graph-node.property { border-left: 3px solid var(--blue);  background: #0f1e35; }
.graph-node.action   { border-left: 3px solid var(--red);   background: #1f0f0f; }
.graph-node.event    { border-left: 3px solid var(--amber);  background: #1f1500; }

/* Highlights */
.graph-node.highlight-property { background: #1e3a5f; box-shadow: 0 0 10px var(--blue); }
.graph-node.highlight-action   { background: #3f1a1a; box-shadow: 0 0 10px var(--red);  }
.graph-node.highlight-event    { background: #3f2800; box-shadow: 0 0 10px var(--amber);
                                  animation: glow 2s ease-in-out infinite; }
@keyframes glow {
  0%, 100% { box-shadow: 0 0 4px var(--amber); }
  50%       { box-shadow: 0 0 18px var(--amber); }
}

/* Graph controls */
.graph-controls { display: flex; gap: 8px; margin-top: 16px; flex-wrap: wrap; }
.graph-controls .btn { font-size: 13px; padding: 6px 12px; }
```

---

## 13. Demo Controls

### "Trigger: Slot Released" button

Fires a mock slot event directly. Useful for demoing async subscriptions without completing a real booking + cancellation cycle.

```javascript
document.getElementById("btn-trigger-slot").addEventListener("click", () => {
  const slot = MOCK_STATE.slots[0];
  if (!slot) {
    appendEventLog("No slots available to release.");
    return;
  }
  fireSlotEvent(slot, "https://arrowdental.co.ke/services/whitening");
});
```

### "Reset Demo" button

```javascript
function resetDemo() {
  MOCK_STATE.slots = [
    "2025-09-15T09:00:00+03:00",
    "2025-09-15T10:30:00+03:00",
    "2025-09-15T14:00:00+03:00",
    "2025-09-16T08:30:00+03:00",
    "2025-09-16T11:00:00+03:00"
  ];
  MOCK_STATE.appointments = {};
  MOCK_STATE.nextConfirmationId = 1001;
  MOCK_STATE.is_open = true;
  MOCK_STATE.wait_minutes = 15;
  activeSubscription = null;
  resetConversation();
  document.querySelector(".chat-messages").innerHTML = "";
  document.querySelector(".event-log").innerHTML = "";
  clearNodeHighlights();
}
```

---

## 14. Helper UI Functions

```javascript
function appendChatMessage(role, text) {
  const el = document.createElement("div");
  el.className = `msg ${role}`;
  el.textContent = text;
  document.querySelector(".chat-messages").appendChild(el);
  el.scrollIntoView({ behavior: "smooth" });
}

function appendToolCall(name, args) {
  const details = document.createElement("details");
  details.className = "tool-block";
  details.innerHTML = `<summary>▶ Agent used: <strong>${name}</strong></summary>
    <pre>INPUT:\n${JSON.stringify(args, null, 2)}</pre>`;
  document.querySelector(".chat-messages").appendChild(details);
}

function appendToolResult(name, result) {
  // Append result to the last open tool-block
  const blocks = document.querySelectorAll(".tool-block");
  const last = blocks[blocks.length - 1];
  if (last) {
    const pre = document.createElement("pre");
    pre.textContent = `OUTPUT:\n${JSON.stringify(result, null, 2)}`;
    last.appendChild(pre);
  }
}

function appendEventLog(text) {
  const el = document.createElement("div");
  el.className = "event-entry";
  const time = new Date().toLocaleTimeString("en-KE", { hour12: false });
  el.innerHTML = `<span class="timestamp">${time}</span>${text}`;
  document.querySelector(".event-log").appendChild(el);
  el.scrollIntoView({ behavior: "smooth" });
}

function getApiKey() {
  return document.getElementById("api-key-input").value.trim();
}

function setInputEnabled(enabled) {
  document.getElementById("chat-input").disabled = !enabled;
  document.getElementById("btn-send").disabled = !enabled;
}
```

---

## 15. Starter Prompt Chips

```javascript
const STARTER_PROMPTS = [
  "Is the clinic open right now?",
  "What services do you offer and how much do they cost?",
  "Book me a teeth whitening next Monday afternoon",
  "When is the earliest available root canal?",
  "Alert me if a morning slot opens up",
  "Cancel appointment CONF-1001"
];
```

Render as clickable chips. On click: fill the input field and call `sendMessage`.

---

## 16. Initialization

```javascript
window.addEventListener("DOMContentLoaded", () => {
  resetConversation();

  document.getElementById("btn-send").addEventListener("click", () => {
    const input = document.getElementById("chat-input");
    const text = input.value.trim();
    if (!text) return;
    if (!getApiKey()) {
      appendChatMessage("error", "Please enter your OpenRouter API key in the header.");
      return;
    }
    input.value = "";
    sendMessage(text);
  });

  document.getElementById("chat-input").addEventListener("keydown", (e) => {
    if (e.key === "Enter" && !e.shiftKey) {
      e.preventDefault();
      document.getElementById("btn-send").click();
    }
  });

  document.getElementById("btn-reset").addEventListener("click", resetDemo);
  document.getElementById("btn-trigger-slot").addEventListener("click", () => {
    const slot = MOCK_STATE.slots[0];
    if (!slot) { appendEventLog("No slots to release."); return; }
    fireSlotEvent(slot, "https://arrowdental.co.ke/services/whitening");
  });

  // Render starter chips
  const chipsEl = document.querySelector(".chips");
  STARTER_PROMPTS.forEach(prompt => {
    const chip = document.createElement("span");
    chip.className = "chip";
    chip.textContent = prompt;
    chip.addEventListener("click", () => {
      document.getElementById("chat-input").value = prompt;
      document.getElementById("btn-send").click();
    });
    chipsEl.appendChild(chip);
  });
});
```

---

## 17. Error Handling

| Scenario | Handling |
|---|---|
| API key missing | Show error message in chat, do not call API |
| OpenRouter returns non-200 | Append error message to chat, stop loop, re-enable input |
| Tool returns `{ error: "..." }` | Push as tool result; model explains the error to user naturally |
| Model returns no content and no tool_calls | Append "(no response)" to chat, stop loop |
| Loop exceeds 10 iterations | Break loop, append error message, re-enable input |

---

## 18. Demo Flows (expected behaviour)

### Flow A — Booking

User: `"Book me a teeth whitening next Monday afternoon"`

1. Agent calls `get_clinic_status` → graph nodes `is_open` + `wait_minutes` pulse blue
2. Agent calls `get_available_slots` → `available_slots` node pulses blue
3. Agent asks: "I found a 2:00 PM slot for Teeth Whitening (KES 8,000, 60 min). What's your name and phone number?"
4. User provides details
5. Agent calls `book_appointment` → `book_appointment` node pulses red
6. Agent confirms: "Done. Confirmation ID: CONF-1001. See you Monday at 2:00 PM."

### Flow B — Async subscription

User: `"Alert me if a morning slot opens up"`

1. Agent calls `subscribe_slot_released` → `slot_released` node begins amber glow
2. Agent confirms subscription
3. Operator clicks "Trigger: Slot Released"
4. `fireSlotEvent` fires → event log entry appears
5. Agent receives async message → responds unprompted: "A slot just opened at 09:00 on Sept 15. Want me to book it?"

### Flow C — Constraint violation

User: `"Book me a checkup in 20 minutes"`

1. Agent reads constraints from system prompt
2. Does NOT call `book_appointment`
3. Agent replies: "Arrow Dental requires at least 2 hours' notice for bookings. The earliest I can book is [2h from now]. Would you like that?"

---

## 19. What "Done" Looks Like

The demo is working when all four of these are true:

1. A natural language booking request results in a `CONF-XXXX` confirmation, with graph nodes lighting up in sequence
2. A service/price question is answered correctly from the graph with no hallucinated data
3. A too-soon booking request is rejected by the agent without calling `book_appointment`
4. Clicking "Trigger: Slot Released" with an active subscription causes the agent to respond unprompted in the chat
