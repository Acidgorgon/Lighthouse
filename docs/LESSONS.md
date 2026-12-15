# Lessons from real integrations

What we learned putting Lighthouse into Acid's own games: a football manager sim, a football match game and
a ski racing game. It is for anyone using Lighthouse in a game or working on Lighthouse itself. Dates are
when the lesson was learned.

Lighthouse is the profiling member of the Harbor family: [Current](https://acidgorgon.github.io/Current/)
(networking), [Ripple](https://acidgorgon.github.io/Ripple/) (state sync),
[Anchor](https://acidgorgon.github.io/Anchor/) (saving), [Tide](https://acidgorgon.github.io/Tide/) (motion)
and Lighthouse (profiling).

## 1. Design rules for the library

- **Very easy to use.** One `Lighthouse.start` per side and one line per probe. A game should get useful
  numbers before it adds a single probe.
- **Free when off, near free when on.** Zero allocations per probe; the off state is one upvalue test
  (measured: a probe pair ~186 ns on, ~57 ns off; end of frame ~5 us with 50 probes).
- **A frozen hook contract for the other libraries.** Libraries find Lighthouse through
  `shared.Lighthouse` (`probe`, `net`, `count`, `gauge`) and read it once per frame. Do not change that
  shape; other libraries' generated code depends on it.
- **Creators only by default.** The overlay opens for the creator and in Studio. Opening it to others is
  the game's choice (for example an admin check).
- **Made with Claude notice.** README and docs home keep the short notice: "**Made with Claude.** Most of
  Lighthouse was written with [Claude](https://claude.ai), Anthropic's AI, to speed up my own Roblox
  workflow. Issues and pull requests are welcome." README: a `> [!NOTE]` alert after the intro. Docs home:
  a `::: tip Made with Claude` block right after the frontmatter. Every Harbor library and every docs
  rebuild keeps it (Acid 2026-11-16).

## 2. Integration lessons

### Pick an overlay key that works in Studio and live

Roblox marks F7 as game-processed, so the first default (F7) never opened the overlay; the default moved
to F8. But Studio itself uses F8 while you test, so in Studio F8 can be eaten too. Two games ended up
setting their own key: the ski racing game used `L`, the football match game used `;`. Set `overlayKey`
in your game config and keep the gamepad combo (L3 + R3, or a hold combo) as a second way in
(2026-11-18, 2026-11-24).

### Wrap the big systems first, through one game module

The football manager sim started with 14 probes, one around each big client system, behind a small
game-side `Profiling` module that forwards to Lighthouse. That module is also where the switch
(`LibsConfig.Lighthouse`) and the overlay key live, so game code never touches Lighthouse directly. Use
literal probe names at the call site (`Profiling.count("Ball.Touches")`), not names built at run time, so
they can be checked and searched.

### It finds real hot spots

In the ski racing game, probes showed two client hot spots: other racers' snow trails and a sparkle
effect. After a fix, the snow trails went from 1.94 to 0.22 ms per frame and the ski systems' total from
5.4 to 2.8 ms; the sparkle effect's p95 halved (5.3 -> 2.5 ms) (2026-11-24). Follow
[the slow client frame recipe](./guide/fm-recipes.md): measure, wrap, compare script ms with frame ms,
then narrow down.

### Memory numbers in Studio vs live

Memory by tag needs `Stats.MemoryTrackingEnabled`, usually on only in Studio. Lighthouse skips those calls
when it is off and falls back to `gcinfo()`. In the ski racing game the biggest RAM cost was terrain
voxels, which a Luau profiler cannot see; check the engine's memory view too.

### Telemetry: sample, and keep it light

The football manager sim turned telemetry on with a 10% client sample every 60 s. Start low; telemetry
goes through AnalyticsService custom events, which have their own limits.

### Turn it on behind a switch

Every Harbor game put Lighthouse behind a switch and a Studio override attribute, ran a Studio Play, and
only then turned it on. All switches off must equal the live game exactly.

## 3. Hooks in the other libraries

- Current's hooks are in its **generated** code: a game gets them only after a Current release and a
  regenerate. They add about 19 KB of native code per generated module.
- Tide reports an `Anim` out channel for its animation events.

## 4. Developing Lighthouse

- The shared docs theme kit lists every Harbor library. When you copy its SVG icons into a repo, strip
  any embedded metadata first: one copy carried ~8 KB of injected content-credential (c2pa) data per
  file.
- Tests run on a Luau 0.700 host with a Roblox mock (`tests/run.sh`). Anything that depends on real
  engine input (key handling, game-processed events) still needs a Studio check: the F7 problem above
  passed every mock test.

## 5. Open issues

- Input handling fixes (overlay keys and gamepad combos) were prepared as a 0.2.0 change while one game
  used its own workaround. Once they ship, games should drop the workaround and update.
- The overlay has had only limited real-device testing; check it on a phone and a controller before
  relying on it there.
