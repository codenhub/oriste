---
status: DRAFT
last_updated: 2026-12-06
scope: How Oriste is positioned, named, sounds, and looks, and why each choice was made.
---

# Brand

This guideline records Oriste's brand: what it stands for, how it is written and spoken, and how it looks. [Assets](../assets.md) catalogs the files that carry it and how to place each one. Oriste is a Coden product: it follows the Coden family's conventions, such as lowercase logos, the asset naming, and Inter for interface text, and departs from them only where this guideline says why.

It is a draft until its owner approves it as a whole. On 2026-12-06 the owner chose the name, the wordmark, the palette, the blue icon plate, the tagline, and white-labeling for a team's customers; the strategy and voice are proposed from the product's stated promise and still to be confirmed.

## Where the brand appears

Oriste's brand appears on the project's own surfaces: the README, GitHub, the documentation, a future website, Oriste Cloud, and the screens of the people who answer requests in it. The people who send requests, a team's customers, see that team's helpdesk: its emails, its help portal, its chat widget. Those carry only the team's own brand: its name, logo, and colors replace Oriste's, and no "Powered by Oriste" credit remains. Branding is a feature like any other, so it is free, and there is no vendor between a team and its customers for the brand to put back.

Two things follow. Aegean blue is also the default accent of a helpdesk nobody has customized, so it has to work as a button color, which it does at 6.5:1 with white text. And copy that customers read speaks as the team: "We received your request", never "Oriste received your request".

Rejected: a "Powered by Oriste" credit on the free version, as Crisp and Intercom carry on theirs. It would advertise Oriste on every customer email, but it makes branding a paid feature in all but name, which [Licensing](../licensing.md) rules out.

## Strategy

### Positioning

For support teams that answer their customers by email, chat, and web form and would rather run their own helpdesk than rent one per seat, Oriste is the helpdesk they host themselves, with every feature free, where each request is one conversation from the first message to the answer, whatever channel it came from.

The audience is a team from one person to a few dozen agents, with someone who can run a server, or the money for Oriste Cloud. The person who decides is usually the team's lead or whoever runs its tools; the people who use it all day are the agents, and the people it serves are the team's customers.

Being free is not what sets Oriste apart: Zammad, osTicket, and FreeScout are free to self-host too. What it leads with is the conversation: a request is never split into a ticket, a chat, and an email thread that someone has to stitch together.

### Brand idea: someone picks up

"Ορίστε" is what a person says when they pick up the phone: "Yes? How can I help?". Every request that reaches Oriste reaches a person who answers it, in one conversation both sides can follow. When a choice comes up, ask whether it makes the answer reach the customer sooner and clearer.

### Personality

| Scale                   | Position                        | Why                                                                                 | Misreading to avoid                        |
| ----------------------- | ------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------ |
| Serious ↔ playful       | Warm, mostly serious            | It carries other people's problems; the name is a greeting.                         | Chirpy, or making light of a complaint.    |
| Technical ↔ plain       | Plain                           | Agents and customers are not developers; only the person who installs it has to be. | Vague, or simplified until it is wrong.    |
| Exclusive ↔ accessible  | Accessible                      | Free for any team, at any size.                                                     | Looking like a hobby project or a toy.     |
| Restrained ↔ expressive | Restrained                      | The conversation is the content; the interface stays out of its way.                | Anonymous, or another blue SaaS dashboard. |
| Contemporary ↔ classic  | Contemporary, with a Greek root | The name is an everyday Greek word; the product is software of its time.            | Postcard Greece: meanders, domes, columns. |

### Neighbours

Seventeen helpdesks were surveyed on 2026-12-06 from their own home pages, stylesheets, and logo files: Zammad, osTicket, FreeScout, Chatwoot, UVdesk, Libredesk, Frappe Helpdesk, Zendesk, Freshdesk, Help Scout, Front, Intercom, Crisp, Plain, Gorgias, HappyFox, and Jira Service Management. Peppermint, Trudesk, and Helpy could not be loaded.

| Aspect | Where the category clusters                                                                                                                                                             | Where Oriste stands                                                                                                                          |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Color  | Blue for 5 of 17, all brighter than Oriste's (Chatwoot `#2781F6`, Crisp `#1972F5`, Help Scout `#4176FA`); near-black with one accent for 6; orange or yellow for 3; purple for 2.       | A deep Aegean blue. The nearest, Jira Service Management's hover shade `#1558BC`, is a ΔE of 13 away; the rest are 18 or more.               |
| Mark   | Speech bubbles and chat tails for 5 (Chatwoot, Crisp, Gorgias, Libredesk, Intercom's face); abstract letters and shapes for 7; animals for 3. No headsets.                              | Punctuation inside the name, which nobody uses; no product uses a Greek reference either.                                                    |
| Type   | Neo-grotesque sans for all 17, Inter on 8; a serif accent on 7.                                                                                                                         | A rounded geometric sans for the wordmark; Inter for the interface, as the category and the family do.                                       |
| Claim  | AI or agents in the headline for 12 of 17, every closed product among them; "open source" for 5; "one place" or "one platform" for 5. Help Scout and Gorgias lead with "conversations". | One conversation per request, on a server the team runs, with every feature free. No AI claim until there is something that ships behind it. |

The self-hosted group, Zammad aside, has weak or dated brands: Bootstrap's default blue, a kangaroo, a favicon too small to read. No mark or color here has been checked against trademark registers; that check is for a qualified person before the brand is used commercially.

## Name

- **Written** "Oriste" in prose, and `oriste` where a system needs lowercase: the repository, the root package, the npm scope `@oriste`, and domains. The logo is lowercase, as every Coden logo is, and is always placed as a file, never typed.
- **Said** "o-ree-STEH", with the stress on the last syllable, as in Greek. An English reader's "o-RIST" is acceptable.
- **Meaning:** Greek "ορίστε" is what someone says when picking up the phone or answering a call at the door: "Yes? How can I help?". It is the first thing a helpdesk says.
- **Checked on 2026-12-06:** oriste.app, useoriste.com, getoriste.com, oriste.help, oriste.support, the npm scope `@oriste`, and the bare npm name `oriste` were free. oriste.com and the GitHub account `oriste` were taken. No trademark search was done; this is not legal clearance.

Rejected names:

| Name                                          | Why it lost                                                                                                |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Rang ("you rang?")                            | Read as a restaurant: a brass desk bell, and "rango" is Brazilian Portuguese slang for food. Poor domains. |
| Noren                                         | Domains taken, and many software products already use it.                                                  |
| Duetbird, Helpwick, Porterbell, and compounds | Fused names sat between a short name that clicks and a single word with a meaning, and did neither well.   |

## Voice

Oriste sounds like a good support agent on a busy day: answers first, in plain words, kind without fuss. Guides and the README follow the [documentation voice](documentation.md#voice), and everything a person reads to check or decide stays plain, as that section says. This section sets the voice for the interface, the emails Oriste sends, and marketing copy, with these principles.

### Answer first

Lead with what happened or what to do; explain after, if at all.

- Oriste: "Ana's reply was sent to kostas@example.com."
- Wrong, system-speak: "Message dispatch operation completed successfully."

### Say what happens to the request

Name the request, the person, and the next step, in the words an agent or a customer uses. "Request", "conversation", and "reply" before "ticket", "thread", and "message object".

- Oriste: "This request is waiting for Kostas. It moves back to your queue when Kostas replies."
- Wrong, jargon: "Ticket status set to PENDING_CUSTOMER; SLA timer paused."

### Warm in one place, never in the facts

A friendly turn is allowed in greetings, empty states, and onboarding. Errors, data loss, billing, security, and anything a customer is upset about get the fact and the next step only.

- Oriste, empty queue: "Nobody's waiting. Nice."
- Wrong, joking about a failure: "Whoops! Our inbox tripped over its own feet. 🙈"

### Never claim what doesn't ship

No feature, integration, certification, or customer count that is not in the current release. Show the proof, a number, or a link instead of an adjective.

- Oriste: "Email, chat, and web form requests land in the same conversation."
- Wrong, inflated: "The world's most powerful AI-first omnichannel support platform."

Tone shifts by situation while the voice stays the same: shortest in errors and outages, warmest in onboarding and empty states, and most formal in anything legal or about money. Portuguese copy is written for Brazil from the start, rather than translated word for word from the English.

## Tagline

**Every request, answered.** In Brazilian Portuguese: **Todo pedido, respondido.**

It states the brand idea as what the customer gets, in three words that survive translation. "Yes? How can I help?" stays the story of the name, for the README and the website. Candidates considered, with the Brazilian Portuguese checked alongside:

| Kind        | English                              | Brazilian Portuguese                     | Note                                                                                   |
| ----------- | ------------------------------------ | ---------------------------------------- | -------------------------------------------------------------------------------------- |
| Benefit     | Every request, answered.             | Todo pedido, respondido.                 | Chosen.                                                                                |
| Descriptive | Yes? How can I help?                 | Pois não? Em que posso ajudar?           | The name's own meaning; any helpdesk could say it, so it is the story behind the line. |
| Descriptive | One conversation per request.        | Uma conversa por pedido.                 | Clear and owned; reads as a feature rather than a promise.                             |
| Descriptive | The helpdesk you run yourself.       | O helpdesk que você mesmo hospeda.       | True of Zammad and FreeScout too.                                                      |
| Benefit     | Every feature, on your own server.   | Todos os recursos, no seu servidor.      | The licensing promise; good as a messaging line.                                       |
| Imperative  | Pick up every request.               | Atenda todo pedido.                      | The brand idea as an order to the agent; sounds like a quota.                          |
| Imperative  | Answer the door.                     | Atenda a porta.                          | Charming once explained, obscure before.                                               |
| Imperative  | Say yes to every request.            | Diga sim a todo pedido.                  | Promises the answer will be yes.                                                       |
| Provocative | Every ticket is a conversation.      | Todo chamado é uma conversa.             | Strong website opening line; "ticket" is the word the product avoids.                  |
| Provocative | Nobody waits on hold.                | Ninguém fica esperando na linha.         | A promise the software cannot keep for the team.                                       |
| Benefit     | From question to answer, one thread. | Da pergunta à resposta, uma só conversa. | Accurate; long for small formats.                                                      |
| Benefit     | Requests in, answers out.            | Pedidos entram, respostas saem.          | Mechanical; describes a queue and leaves out the people.                               |
| Descriptive | Your helpdesk, your server.          | Seu helpdesk, seu servidor.              | The category's "own your data" claim.                                                  |
| Benefit     | Help at the first word.              | Ajuda desde a primeira palavra.          | Vague about whose word.                                                                |
| Imperative  | Answer like you're there.            | Responda como se estivesse lá.           | Coaches the agent instead of promising the customer.                                   |
| Provocative | Support shouldn't cost per seat.     | Suporte não deveria custar por agente.   | A price argument; free is not what sets Oriste apart.                                  |

No candidate was searched for prior use as another product's tagline, and a native speaker should check the Portuguese.

## Messaging

- **One line:** Oriste is a free, self-hosted helpdesk where every request is one conversation.
- **25 words:** Oriste is a helpdesk you host yourself, with every feature free. Each customer request, by email, chat, or web form, is one conversation from question to answer.
- **60 words:** Oriste is a helpdesk for teams that answer customers by email, chat, and web form. Each request is one conversation, whatever channel it came from, so nobody stitches a ticket to a chat to an email thread. It runs on your own server with every feature included, free, including for your company's support. Oriste Cloud will host it for teams that would rather not.

| Message                                    | Proof                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------- |
| Every request is one conversation.         | The product, once it ships: one thread per request across channels.             |
| Every feature is free to self-host.        | The [Sustainable Use License](../licensing.md) and no paid edition in the code. |
| Your customers' data stays on your server. | Self-hosting by default; Oriste Cloud is optional.                              |
| Built in the open.                         | The public repository, its documentation, and its decisions.                    |

The first message has no proof until the application exists; do not use it in marketing before then.

## Visual identity

The identity comes back to the name's meaning: a helpful answer to someone at the door. The Greek question mark is ";", so the wordmark "oriste;" reads "Yes? How can I help?".

Keep the Greek link to the name and the one blue. Avoid postcard clichés, such as the meander pattern or white-and-blue domes, and food or restaurant cues, such as desk bells.

### Logo

- **Construction:** "oriste;" set in Figtree SemiBold (weight 600), tracking −10/1000 em with the font's kerning, outlined to paths. The ";" is punctuation inside the word, like the "!" in Yahoo!, not a separate symbol after it, and is the only part that takes the accent color.
- **Versions:** color on bright and on dark backgrounds, and one color on each; [Assets](../assets.md#logos) lists the files. The one-color versions are for where only one ink exists, such as embroidery or a fax, and on an Aegean-blue ground, where the blue ";" would vanish.
- **Clear space:** keep the height of the "o" empty on every side.
- **Minimum size:** 20 px tall, about 61 px wide, where the ";" still reads as two marks. Smaller, use the app icon.
- **Misuse:** do not retype the wordmark in a font, recolor the ";" to match the letters in a color version, stretch or outline the logo, or show the ";" alone without the name. Alone, a semicolon reads as a developer tool and as the Project Semicolon mental-health symbol.

Rejected marks: two halves of a speech bubble (generic in the category); the ";" standing in an open doorway, kept as an illustration idea for empty states and onboarding (the ";" becomes a smudge at favicon sizes, and the mark carried two ideas instead of one).

### App icon and favicon

The icon is the first and last characters of the wordmark, "o;", in white on an Aegean-blue plate with corners rounded to 23% of the side, so it reads as a word and not as a code symbol. At 24 px and below, the small icon sets "o;" in Figtree ExtraBold (weight 800) at 72% of the plate's width, because the SemiBold strokes fall under 2 px at 16 px and blur in a browser tab.

The plate departs from the family's ink plate: a browser tab is where agents find their helpdesk among a dozen others all day, and the blue plate is the one place the brand color can carry the recognition. Rejected: the family's ink plate, which would make Oriste one more dark square in a row of tabs.

### Color

| Token       | Hex       | RGB           | Role                                          |
| ----------- | --------- | ------------- | --------------------------------------------- |
| Aegean blue | `#0D5EAF` | 13, 94, 175   | The accent: the ";", the icon plate, actions. |
| Ink         | `#0E1A2B` | 14, 26, 43    | Text and the dark background.                 |
| Paper       | `#EEF3FA` | 238, 243, 250 | The light background and text on Ink.         |
| Light blue  | `#6FA3E0` | 111, 163, 224 | The accent on dark backgrounds.               |

Approved pairings, with WCAG contrast ratios: Ink on Paper 15.7:1; Aegean blue on Paper 5.8:1 and on white 6.5:1; white on Aegean blue 6.5:1; Light blue on Ink 6.7:1. Each passes AA for body text.

Proportion: mostly Paper or Ink, text in the other, and Aegean blue only where something can be acted on or where the brand signs, such as the ";" and the icon. A page with more blue than one button and the logo has too much.

The palette is Oriste's own and departs from the `@codenhub/styles` greys the other Coden products use: Ink and Paper carry a little of the blue, so the neutrals and the accent read as one color family. Rejected: the family greys, which would leave the blue alone on a neutral ground like most of the category's blue products.

Why: blue reads as calm and trustworthy, which suits support. It is also the category's color, so the deeper Aegean blue, close to the Greek flag's, ties it to the name rather than to the bright SaaS blues of Chatwoot, Crisp, and Help Scout. Rejected: `#2D6BDB`, a brighter blue too close to those products.

### Typography

| Family  | Role                                                | License     | Fallback                              |
| ------- | --------------------------------------------------- | ----------- | ------------------------------------- |
| Figtree | The wordmark and icon, as outlines.                 | SIL OFL 1.1 | None needed; the logo is outlined.    |
| Inter   | Everything else: the interface, body, and headings. | SIL OFL 1.1 | Segoe UI, then the system sans-serif. |

Inter is the Coden family's interface typeface, drawn to stay clear at the small sizes a queue of requests is set in. Figtree stays off the interface: the wordmark there is the logo file. Rejected: Figtree for the interface, which would give Oriste a second voice next to every other Coden product without a reason the strategy names.

## Not decided

Interface details that wait for the application: status colors for requests, the icon set, illustration, motion, and social images.
