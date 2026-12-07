# MamaFirst.AI

A gentle chat companion for first-time mums in Singapore, from the third trimester to baby's first birthday. 

**Live site: [mamafirst-ai.vercel.app](https://mamafirst-ai.vercel.app)**

![MamaFirst.AI home page](docs/home.png)

## What it is

New mums often have small, worried questions between check-ups: *is this normal? why won't she sleep? why do I feel like this?* MamaFirst.AI gives them somewhere calm to ask, in their own words, at any hour. It also checks in on how mum is feeling and points her to real help (995, mindline 1771) when she needs more than a chatbot.

It's a companion, not a doctor. It doesn't give medical advice, needs no sign-up, and the site stores nothing.

Built for SMU COR2221 *AI & Humanity* as a group project.

## What I built

- **The full website**: home, chat, "Why mums trust it" and help pages, written in plain HTML, CSS and JavaScript with no framework or build step.
- **A custom chat interface**: a phone-style chat card that sends messages to a Google CX Agent Studio agent through its web widget's JavaScript API and shows the replies in the page's own design, with typing indicator, error handling, starter prompts, "New chat" and "Finish chat".
- **Voice input**: a mic button that uses the browser's Web Speech API to turn speech into text, so a mum holding a baby can talk instead of type. The text goes into the box for her to check before sending, and the button hides itself in browsers that don't support it.
- **Safety by design**: a "Need urgent help?" button on every page with tap-to-call numbers, a clear "not a doctor" message, a reminder not to share NRIC or medical records, and a fresh session on every visit so no one picks up someone else's conversation.
- **Accessibility**: skip link, keyboard support, screen-reader announcements for new replies, respect for "reduce motion", and a layout that works on phones.
- **Visual design**: a soft pink and plum theme with hand-drawn SVG illustrations, made to feel warm rather than clinical.

![MamaFirst.AI chat page](docs/chat.png)

## Tech

HTML · CSS · JavaScript · Google CX Agent Studio (conversational agent) · Web Speech API · Vercel

## Run it locally

```
python -m http.server 8000
```

Then open http://localhost:8000. A local server is needed for the page links, the Google widget and the mic.
