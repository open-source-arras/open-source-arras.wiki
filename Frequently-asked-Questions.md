## Why am I getting a "Windows Protected Your PC" notification?

- Because Windows doesn't like unsigned `.bat` files. Click "More info" and then "Run anyway".
- Open Source Arras does not perform any malicious behavior by itself. If you're still not sure, the source code is public for you to check for yourself.

## How do I access the Shiny menu or dev tanks?

- The `.env` (environment variables) file in the root directory of `server/` lists every token ID used by the server, followed by the token itself. You can change what each of these tokens do in `server/game/permissions.js`.
- We highly recommend changing all of these (and the API key) if you plan to make your server public.

## Why is my code from my old `arras-template`-based server not working?

- A lot of changes have been made to things like `Class`/`guntype` names in order to make them immediately understandable to novices, among other changes to improve code quality. **You _will_ need to change your code to accommodate these changes!**

## My code editor has red underlines and my game crashes but my code looks fine!

> "you prob forgot a bracket, syntax error, learn js syntax, or maybe learn js basics as well"

— @trplnr, 2023
