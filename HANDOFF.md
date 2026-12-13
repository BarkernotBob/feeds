# HANDOFF — feeds

## Status
Working. `pool.xml` is the RSS feed for pool reminders. A scheduled job in
`BarkernotBob/pool-data` regenerates and commits it about once a day
("Update pool feed" commits). GitHub Pages serves it.

## Just changed
Nothing by hand. Recent commits are all the automated daily feed update.

## Next step
None planned. Feed behaviour is decided in pool-data, not here.

## Gotchas
- Don't hand-edit `pool.xml`. The next automated run overwrites it.
