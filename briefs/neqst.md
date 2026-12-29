# NEQST — Tennis Court Queue App

You are testing **NEQST**, a web app for managing queues at public tennis
courts. The app runs at `https://neqst.vercel.app`.

## What the app does

People arrive at a tennis court, join the queue by tapping a button on
their phone (no account needed), and wait for their turn. The queue is
real-time: everyone sees who is ahead, who is playing and when the next
turn starts. A group of friends can join together.

## Key flows to test

1. **Find a court** — the home screen should show nearby courts or parks.
   Try tapping on a court to see its queue.
2. **Join the queue** — the main action. Look for a button to enter the
   queue. You may need to type your name. Try joining as a single person
   and also as a group (adding a friend).
3. **See the queue** — once in, the queue should update in real time.
   Check that your position, estimated wait and the current players are
   visible and readable.
4. **Leave the queue** — find the way to leave. It should be easy and
   obvious.
5. **Totem / tablet view** — the app has a mode for a tablet fixed at the
   court. If you can find it, check whether it is usable on your screen.

## What to look for

- **Text cut off or overlapping**, especially on small screens and large
  text sizes.
- **Buttons unreachable** — hidden behind the keyboard, below the fold,
  or under the browser's navigation bar.
- **Translations missing or broken** — parts left in Portuguese when the
  phone is set to another language, or labels that do not fit.
- **Dark mode** — colors that become invisible or hard to read.
- **Touch targets too small** — buttons or links hard to tap on a phone.
- **Flow dead ends** — screens with no way back, or actions that do
  nothing without feedback.
- **Loading states** — does the app show something while loading, or does
  it look broken?
- **Error messages** — if something fails, is the message helpful?

## Notes

- The app does NOT require an account to join the queue (since Sprint 8).
  If it asks you to log in just to see the queue, that is a bug.
- The queue requires proximity to the court (GPS check). Since you are
  testing from an emulator, geolocation may not work — report what
  happens but do not mark it as a bug if the app says you are too far.
- The app uses WebSocket (Supabase Realtime) for live updates. If the
  queue does not update, note it.
