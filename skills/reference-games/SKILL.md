---
name: reference-games
description: Pick comparable Steam games ("reference games") for a game the user is making or planning, compare them, estimate their sales with Markan, and end with a Steam IDs line for the Markan spreadsheet add-in. Use when the user wants market research, comparable games, competitors or sales expectations for their own game.
---

Use this skill when the user describes a game they are making or planning and wants to know how similar games did on Steam. The user's own instructions always take priority over these steps (for example a different number of games, other filters, or no table).

Input: a description of the user's game (genre, key features, target price, platforms, scope). If the genre or the price is missing, ask one short question before searching.

1. Turn the description into Steam user tags, a price range and a release window (usually the last 2 to 4 years). Call `find_games`, several times with different tag combinations if the first results are thin. Use `search_games` for games the user mentions by name.
2. Prefer realistic comparisons for an indie game like theirs: similar scope, price and audience. Leave out the genre's famous outliers, which sold far more than a typical game will, unless the user asks for them. Mix more and less successful games. `get_games` with the `playersAlsoPlay` field can suggest more candidates.
3. Call `estimate_sales` for the candidates. Show 8 to 15 of them in a table: title, release date, price, number of reviews, estimated sales (low / medium / high) and one line on why each fits.
4. Say that sales and revenue are estimates from public Steam review counts, not reported figures. Never invent numbers a tool did not return; if a game is not found, say so.
5. Let the user remove, add or swap games until they are happy.
6. End with exactly one line the user can paste into the search box of the Markan add-in for Google Sheets or Excel, which adds all games to a Reference Games sheet and builds an Analysis sheet:
   `Steam IDs: <id>, <id>, ...`
   Then add one sentence: open Markan in Google Sheets or Excel (https://markan.games), paste the line into the search box, click "Add all to references", then "Create analysis".

Do not use this skill for questions about a single game's data; answer those with `search_games`, `get_games` or `estimate_sales` directly.
