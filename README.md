# Oracle Live Bet Cockpit v3 — Live Match Layer

This version adds a top graphical live-game layer similar to the ChatGPT match card.

## Files

- `index.html` — the cockpit app
- `.nojekyll` — disables Jekyll processing
- `README.md` — this file

## Important

The graphical match layer is local/manual by default. The ChatGPT live game card itself cannot be embedded outside ChatGPT. For semi-live behavior, publish a Google Sheet match tab as CSV and paste that CSV URL into the Match CSV field.

Match CSV headers:

`left_flag,left_team,left_score,status,minute,time_label,right_score,right_team,right_flag`

Example row:

`🇿🇦,South Africa,0,Live,16:44,,0,Canada,🇨🇦`
