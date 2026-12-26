<div align="center">
  <a href="https://the-pitwall.pages.dev/"><img src="https://the-pitwall.pages.dev/favicon.png" width="80" alt="The Pitwall"></a>
  <h1>THE PITWALL.</h1>
  <p><strong>Formula 1 race replays and telemetry in your browser.</strong></p>
  <p><a href="https://the-pitwall.pages.dev/"><strong>Enter Pitwall ↗</strong></a> · Built by <a href="https://github.com/ravionry">ravionry</a></p>
</div>

Where did your driver find those last two tenths? Pick a recorded session, follow two cars through the same corner, and check who braked later or got back on the throttle first.

![Yas Marina replay with Verstappen and Hamilton on the circuit and their speed traces below](screenshots/replay.png)

## Three ways to watch

| Replay mode | What you can do |
| --- | --- |
| **Per lap** | Compare two drivers on the same lap number, even if they crossed the line minutes apart. |
| **Full race** | Keep both drivers on the same session clock and watch the gap change through a pit cycle. |
| **All racers** | See the whole field on the circuit. Select a car to follow it or jump to its next recorded pit visit. |

## Try it with a close battle

1. Choose a season, circuit, and session, then select **Load & play**.
2. In **Replay**, pick **All racers** and find two cars running close together. Select a map label to follow a driver.
3. Switch to **Per lap**, choose the pair, and slow playback to **0.25×**. Loop the lap and watch the braking zone before a long straight.
4. Open **Telemetry**. Compare speed, throttle, brake, RPM, and gear. Check whether the driver who braked later still carried more speed onto the straight.

![Lap 36 comparison showing speed, throttle, braking, RPM and gear changes](screenshots/telemetry.png)

## Around the paddock

- **Race control** shows messages as the replay reaches them. Timing and available team radio follow the same clock.
- **Grid** puts faces to the driver numbers. Open **More** for driver profiles and the circuit encyclopedia.
- **Calendar** lets you browse race weekends and sync the F1 schedule.

![Yas Marina race results alongside the selected driver and tyre details](screenshots/grid.png)

## Under the hood

Built with HTML, CSS, and JavaScript. Hosted on Cloudflare Pages.

The dashboard draws on [OpenF1](https://openf1.org/) for recorded session data and [Jolpica F1](https://github.com/jolpica/jolpica-f1) for historical results and standings. The optional local connector can use [FastF1](https://github.com/theOehrly/Fast-F1) to recover missing laps.

Coverage varies by session. A dashed ring marks a position estimated from lap or sector times. A dash in the timing panel means the value is unavailable.

---

The Pitwall is an independent fan project and is unaffiliated with Formula 1 or the FIA.
