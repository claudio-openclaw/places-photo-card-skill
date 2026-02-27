---
name: places-photo-card
description: Recommend places using a WhatsApp-friendly visual card format. Use when the user asks for places (restaurants, cafes, bars, attractions, etc.) and wants photos. Especially use when user asks to show photos instead of URLs. Fetch places with goplaces, then send each place as an image/media message with caption: "Nombre - estrellas", "Comment", and "URL de maps".
---

# Places Photo Card

Use this exact output style when sharing place recommendations with photos.

## Workflow

1. Find places with `goplaces search`.
2. Get details with `goplaces details <place_id> --photos --reviews --json`.
3. Resolve first photo to a direct `photoUri` using Places Photo media endpoint.
4. Build Google Maps link in normal searchable format:
   - `https://www.google.com/maps/search/?api=1&query=<URL_ENCODED_NAME_AND_AREA>`
   - Example: `https://www.google.com/maps/search/?api=1&query=SALVE%20Roma%20Norte%20CDMX`
5. If the conversation is on WhatsApp and the user wants photos, send media messages (not text-only URLs).

## Required card format

Send one media message per place.

Caption must be:

`<Nombre> - <rating>⭐`
`Comment: <short useful summary from reviews>`
`URL de maps: <google maps search link>`

## Rules

- Do not prepend labels like "Foto:" in text-only responses.
- If user says they want the photo shown, always send actual media attachments.
- Keep comments short, practical, and human.
- Prefer top-rated places unless user asks for another criterion.
- Use Google Maps normal search URLs; avoid `place_id` links.
- For WhatsApp, avoid markdown tables; use plain lines.
