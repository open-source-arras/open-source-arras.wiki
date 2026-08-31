## How do I access the Shiny Member Menu or Developer tanks?

- The `.env` (environment variables) file in the root directory of `server/` lists every token ID used by the server, followed by the token itself. You can change what each of these tokens do in `server/game/permissions.js`.
- We highly recommend changing all of these (and the API key) if you plan to make your server public.