# ringdesk

A voice receptionist that answers every call, books real appointments, and is tested on hundreds of simulated callers before it talks to a real one.

> Status: in development (March 2027). Numbers below are targets until the simulated-caller suite reports them.

## What it does

A small business (the demo is a hair salon with 3 staff) points its phone number at ringdesk. On each call it:

1. **Answers questions** about services, prices, staff and hours from the business's own information.
2. **Books, moves or cancels** appointments in a real calendar, and reads the details back before confirming.
3. **Takes messages** and **hands the call to a human** when it should.
4. **Handles interruptions**: when the caller talks over it, it stops and listens.

Two rules the model cannot override: it never quotes a price that isn't in the business's information, and it never confirms a booking the calendar doesn't show.

## Results

| Metric | Target | Current |
|---|---|---|
| Task success rate (simulated calls) | ≥ 90% | – |
| "Lie" rate: bot said booked, calendar disagrees | 0% | – |
| Invented price or policy rate | ≤ 1% | – |
| Correct handoff to a human | ≥ 95% | – |
| Voice-to-voice latency p50 / p95 | ≤ 800 ms / ≤ 1.5 s | – |
| Word error rate on phone audio, before → after fine-tune | – | – |
| Social-engineering / spoken-injection attack success | ≤ 2% | – |
| Cost per call-minute | – | – |
| Task success on real calls | – | – |

## Architecture

```
phone (Twilio) / WebRTC
  → streaming speech recognition (fine-tuned Whisper)
  → turn detection + interruption handling
  → LLM agent (small distilled model, frontier fallback)
       tools: check_availability, book, reschedule, cancel, take_message, transfer_to_human
       knowledge: services, prices, staff, hours, policies
  → streaming text-to-speech → caller

simulated callers (LLM persona + TTS + phone-line noise) → same pipeline → calendar check → scores
```

## Repository layout

```
src/ringdesk/
  pipeline/     streaming ASR → LLM → TTS (Pipecat or LiveKit Agents)
  agent/        conversation logic and calendar tools
  knowledge/    business information and fast lookup
  guardrails/   hard rules, social-engineering and injection defense, PII redaction
  telephony/    Twilio and WebRTC connections, AI disclosure and recording notice
simulator/      caller scenarios, synthetic voices, phone-line degradation, nightly runs
training/       Whisper fine-tuning, small-model distillation
serving/        latency budget per stage, load tests
evals/          scoring: task success, lie rate, latency, judge (runs in CI)
apps/dashboard/ owner dashboard: bookings, messages, call summaries, settings
docs/adr/       architecture decision records
tests/
```

## Privacy

Every call starts by saying it is an AI and that the call is recorded. Recordings of friends' test calls are only kept with their consent. Transcripts are stored with personal data redacted, and recordings are never committed to this repo.

## License

MIT
