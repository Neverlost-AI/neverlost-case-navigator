# Case Navigator: project background

This document explains the intent behind the public, synthetic Case Navigator application. It is orientation material, not a new product specification or authorization to change the application. For current run instructions and implementation details, see the [README](../README.md).

## The problem it addresses

A complex healthcare or disability-focused case may be spread across clinical notes, referrals, a person's own account, and employer records. When those sources are merged into a single fluent summary, important distinctions can disappear: who said something, what a record actually supports, what remains uncertain, and whether a human has reviewed a proposed interpretation.

Case Navigator was designed to make those distinctions visible. Its organizing principle is **preserve the evidence, propose an interpretation, then require a human decision before that interpretation becomes accepted case state**. The application demonstrates a healthcare-consulting workflow, not a medical or benefits determination.

## The synthetic case and intended journey

The demonstration follows Maya Bennett, a fictional client. Exactly six newly authored source records (`S01`–`S06`) represent specialist, cardiology, primary-care, referral, client-reported, and former-employer material. Their labels distinguish the scope and authority of each source; a client report is not presented as a clinician finding. See the [source fixtures](../src/fixtures/maya/sources.ts) and [synthetic-data notice](../SYNTHETIC-DATA-NOTICE.md).

The intended journey is:

1. Inspect the preserved sources and their excerpts.
2. Review proposed facts or events alongside supporting evidence and uncertainty labels.
3. Accept, apply an available bounded edit, reject, or hold each proposal. An unreviewed proposal is not an accepted fact.
4. See accepted statements, eligible timeline events, and draft packet sections derived from the reviewed case state.
5. Inspect provenance back through the human decision, original proposal, excerpt, and source; rejected material must not silently reappear as accepted information.

The two output views are the **SSA Disability Intake Packet — Synthetic Draft** and **Neurology Referral Background Packet — Synthetic Draft**. They are review aids, not official forms, provider opinions, submissions, or eligibility decisions. The outputs preserve source and uncertainty labels and expose missing or unresolved evidence rather than hiding it.

## Where AI fits

There are two distinct paths:

- **Deterministic reference path:** pre-authored synthetic proposals and deterministic packet previews. This is reproducible without a network request or API key.
- **Optional OpenAI-assisted analysis:** a server-side request can analyze one of the included synthetic sources and return structured, evidence-grounded proposal candidates. The server reconstructs the selected canonical source, validates candidates against its excerpts and allowed schema, and places valid results in the **unreviewed** queue. AI does not accept a proposal or directly change the timeline, packet, or provenance.

The demonstrated packet remains a deterministic projection of accepted state. The experimental AI packet-draft route is disabled and is not part of the working demo path. The public portfolio deployment is configured for the deterministic path with live AI disabled; consult the README before making any new deployment claim.

## Non-negotiable boundaries in this demonstration

- Source evidence stays identifiable, and authority or uncertainty labels stay visible.
- Human review controls what enters accepted case state. Accept and bounded edit can do so; reject and hold do not.
- AI-generated text is a proposal, not a clinical, legal, institutional, or benefits conclusion.
- Rejected and unresolved material remains inspectable without being promoted into accepted outputs.
- The case is fully synthetic. Do not introduce real patient records, private Neverlost OS materials, secrets, or production claims into this public project.
- The app has in-memory demo state, not production authentication, persistence, clinical validation, HIPAA controls, or a live claims workflow.

These boundaries describe the accepted demonstration. They do not authorize future integrations or product changes. New work should be explicitly scoped and verified against the applicable files and human decisions.
