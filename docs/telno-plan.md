# The telno portal: one package, one page, one phone system

`christ.telno.services` is the front door of the voice estate. This is what it
has to become, what already exists towards it, and the order the work goes in.
It is a live prototype: nothing here depends on the cut from Asterisk, and
nothing here is allowed to break a working call.

## The five pieces, and what each one is for

| Piece | What it is | Where it lives |
| --- | --- | --- |
| **Cantus** | The protocol: one signed UDP flow carries signalling and media, plus the normative routing document | `apps/cantus` |
| **cantus-switch** | The call engine: lines, trunks, calls, bridging, recording, routing evaluation, control API, ARI, softphone socket | `apps/cantus-switch` |
| **cantus-gateway** | The SIP border: SRTP, T.38, one carrier trunk | `apps/cantus-gateway` |
| **Telno** | The platform and the inventory: accounts, numbers, extensions, trunks, IVR, voicemail, CDRs, billing, browser softphone. Owns the routing document; never sees a datagram | `apps/telno` |
| **Estate console** | The operator's view: records, people, mail, messages, routing edits, and the shell telno and opensms open in | `apps/console` |
| **OpenSMS** | Messaging beside the call: SMS threads, numbers, templates, delivery records | `apps/opensms-android` |

The portal is the composition root, not a sixth implementation: it wires the
five, shows what each is doing, and says plainly which parts are containers and
which are not.

## One package

`deploy/merged/Dockerfile` already builds **one image that runs five of the
services** under supervisord, from the estate tree, with no compose in the
container. That is the shape the portal ships in: one image, one healthcheck
port, one log stream, the same five processes that `compose.yml` runs separately
for development. `compose.yml` stays as the development and per-service shape;
the merged image is what a customer box runs.

The portal page is the merged image's front door: `/api/board` for the live
state, the layers for the map, one card per product with a link that opens it.

## What is wired today

- The board probes each project and reports `up`, `HTTP n`, or
  `not configured`; a product that is deliberately absent is never painted red.
- The switch's live state (routes, registered lines, active calls) is read from
  the control API and shown as one line of topology: carrier → in hours → after
  hours → switch.
- Telno, cantus-switch, cantus-gateway and the estate console are all on the
  board; the console's URL comes from `ESTATE_CONSOLE_URL` and defaults to the
  console service in this compose.
- OpenSMS is on the board via `OPENSMS_URL`; empty means the stack is not
  selected, not that it is broken.

## Order of work

1. **Integration, not invention.** Every product keeps its own process and its
   own tests. The portal gains a page, a probe and a link, and nothing else.
2. **The routing document is the contract.** Telno generates it, the switch
   evaluates it, the console edits it. Any change to that document is a change
   to the contract, reviewed as such, with the schema in `apps/cantus` as the
   only authority.
3. **The console is the operator surface.** telno and opensms open inside it
   rather than beside it; the console is what a customer is trained on.
4. **One image, one deploy.** Once the console and opensms are in the merged
   image, `christ.telno.services` is a single artifact with a single rollback.

## Replacing Asterisk

Asterisk is not replaced by "a new PBX". It is replaced by moving each thing it
does today onto the piece that already does it here, with a parity matrix and a
dual-run, and only then by turning it off.

### Phase 0 — inventory and parity

Write down every Asterisk feature in use: extensions and their registrations,
ring groups and queues, IVR trees, voicemail boxes, dialplan contexts, trunks
and their codecs, SRTP and T.38 state, call recording and retention, CDRs and
billing feeds, BLF/presence, parking, paging, conferencing, attendant console,
fax, and every external integration that dials in or out (door controllers, PA,
CRM click-to-dial, alarms). For each: **the Cantus equivalent, or the decision
that it is dropped.** No migration starts with an empty cell in that table.

### Phase 1 — the border first

The gateway becomes the only SIP speaker at the edge, with its own trunk
registration and SRTP/T.38 proven against the carrier (voipms) on a test DID.
Asterisk keeps the production trunk. Nothing else moves yet.

### Phase 2 — phones, not numbers

Register handsets against the gateway/switch in a pilot group (one office, one
hunt group, three handsets). They get their extensions from telno's inventory.
Asterisk and Cantus run side by side on different extensions; a call between
them goes through the carrier trunk as an outside call. Mail, voicemail and the
console are exercised by the pilot group daily.

### Phase 3 — numbers, one DID at a time

Move DIDs in small batches, starting with the least sensitive (a fax, a
department line), each with a named rollback: the DID goes back to the carrier
trunk pointed at Asterisk. CDRs from both systems are reconciled for the
batch — a missing CDR is a failed batch, not a rounding error.

### Phase 4 — the features that are not dialtone

Queues, IVR, recording retention, paging, conferencing, BLF, the attendant
console, and every machine that dials in. Each is its own cutover with its own
rollback, done after the plain calls are boring.

### Phase 5 — decommission

Asterisk stops answering, keeps a frozen configuration and its CDRs, and is
removed after an agreed quiet period. The routing document in telno is the only
description of the estate left.

### Exit criteria

- No DID, extension or feature in the parity matrix without a Cantus owner.
- A week of pilot calls with no unexplained failure, and CDRs equal on both
  systems for every migrated batch.
- The gateway carries 100% of trunks for a week before Asterisk is switched off.
- A documented, rehearsed rollback per batch that has never been needed twice.

### What kills this if it is ignored

Carrier SRTP and T.38 details that only Asterisk gets right today; emergency
calling and its address records; codec transcoding on the media path; recording
retention and legal hold; the attendant console as a habit, not a feature; and
the ARI surface dograh depends on staying compatible while the switch changes
under it.
