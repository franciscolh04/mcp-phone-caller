# mcp-phone-caller

An MCP server that lets an AI assistant make a short phone call for you.

You ask Claude to book a table. It calls the restaurant, has the conversation in European Portuguese, and tells you how it went.

> **Status: design phase.** The architecture is defined and the code comes next. See the [roadmap](#roadmap).

This is a personal project for learning how MCP, real-time audio and telephony work together. It only ever calls my own phone, where I play the restaurant.

## Architecture

![Architecture: Claude calls an MCP server on Cloudflare, which connects a phone call to Gemini Live and returns the result](docs/architecture.svg)

1. I ask Claude to book a table.
2. Claude calls the `make_call` tool with the booking details.
3. The call tool checks that calls are enabled and starts the live call bridge.
4. The bridge dials my phone.
5. The bridge streams audio both ways between the phone and Gemini Live.
6. When someone hangs up, the bridge records the outcome.
7. Claude, which has been checking the call's status, receives the result.
8. Claude tells me whether the table is booked.

## Design decisions

| Decision | Why |
|---|---|
| **Stateless MCP server** | It follows the [2026-07-28 MCP specification](https://modelcontextprotocol.io/specification/2026-07-28/changelog), which removed protocol sessions. Any request can be handled on its own. |
| **One Durable Object per call** | A call lasts minutes and needs memory and open connections. A Worker request does not. |
| **MCP tasks for the result** | A call can outlast a tool timeout. With a task, Claude can follow the call until it ends. Clients without task support will use a `get_call` fallback. |
| **No Code Mode** | Code Mode keeps large tool catalogues out of the model's context. This server has one main tool, and "call the restaurant" is easier to approve than a block of code. |
| **Simulated phone first** | A browser page stands in for the phone, so the conversation can be built and tested without telephony costs. |

## Safety

- Calls are off by default and controlled by a switch.
- The destination number is fixed in the configuration. The tool does not accept another one.
- The MCP endpoint requires a key.
- The assistant introduces itself as an AI at the start of every call.
- Repeating the same request must not make the phone ring twice.
- If the booking is not clearly confirmed, the result is `inconclusive`.
- Call audio is not recorded.

## Planned stack

- **Language:** TypeScript
- **Hosting:** Cloudflare Workers and Durable Objects
- **Protocol:** Model Context Protocol over Streamable HTTP
- **Voice:** Gemini Live API
- **Telephony:** browser simulator, then Plivo

## Roadmap

- [ ] **1. Call tool:** Claude starts a fake call and receives its result
- [ ] **2. Live call bridge:** I speak into a browser phone and hear my own echo
- [ ] **3. Voice:** I talk to the AI in European Portuguese and can interrupt it
- [ ] **4. Booking logic:** I play the restaurant and Claude gets a structured summary
- [ ] **5. Real telephony:** my phone rings

## License

[MIT](LICENSE)
