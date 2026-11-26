---
version: "0.1.1"
level: copilot
processes:
  design: copilot
  implementation: copilot
  testing: assist
  documentation: copilot
  review: assist
  deployment: copilot
---

## Notes

- Claude (by Anthropic) wrote nearly all of the code, documentation and release steps in this repository, and every commit carries a Claude co-author line. The maintainer is not a professional programmer. He decides what the plugin should do, how the window should look, and which sources to use and credit.
- Every change is tested by the maintainer in the game and reported back, often with log output, before it goes public. Claude asks before it builds, commits, pushes, publishes a release or edits the plugin manifest in the hub repository.
- Sources.json and Carnivale.json are produced by the scripts in `tools/` from credited third-party facts, not typed by hand.
- Testing is marked `assist` because Claude reads logs and game data, while the pass or fail judgment comes from playing the game. Review is marked `assist` because the maintainer reviews behavior and wording rather than line by line code.
