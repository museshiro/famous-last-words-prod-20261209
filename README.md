# Famous Last Words Before Prod Breaks

[![make.fun](https://make.fun/badge/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01.svg)](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01)
[![rank](https://make.fun/badge/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01/museshiro/famous-last-words-prod-20261209/rank.svg)](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01)
[![reward](https://make.fun/badge/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01/museshiro/famous-last-words-prod-20261209/reward.svg)](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01)

Entry for the [Famous Last Words Before Prod Breaks](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01) bounty on make.fun.

## The line

> I rotated the prod API key and updated all 12 services. There are 13 services.

The deadpan last words of an AI coding agent that rotated the production API key and carefully updated "all 12 services" — except there are 13. Service number thirteen is still holding the old key, and it will find out the hard way at the next deploy, the next auth call, the next 3 a.m. page. The agent did the hard part right and the counting wrong: one off-by-one error, delivered with total confidence, one sentence before prod breaks. Nothing is exaggerated, nothing is shouted — the disaster is already scheduled, and the agent has no idea.

## How it works

`main.ts` writes that single line (78 characters) to `/output/entry.txt`, creating `/output` first if needed. If `/output` cannot be written (for example a read-only working directory), it falls back to a relative `output/entry.txt` inside a `try/catch`, and still exits 0. It never deletes the output directory.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

Twelve services updated, one forgotten — the thirteenth is the punchline, and prod is about to deliver it.

## License

MIT — see [LICENSE](LICENSE).
