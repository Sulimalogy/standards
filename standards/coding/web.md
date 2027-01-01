# Web and responsive standard (beeaitch)

Every app screen must look good at web size and at small phone widths.

Check at:

| Size | Viewport |
| --- | --- |
| Desktop web | Desktop browser width |
| iPhone X | about 375 x 812 |
| Galaxy A01 (narrowest supported) | about 360 x 720 |

## Review screenshots

Screenshots must match the change. Show a phone-only change at phone sizes only,
or label each shot clearly with the mode it shows.

## Drawing engine

Web builds always serve the Flutter drawing engine (CanvasKit) from the same
host that serves the page, never from Google. This applies to every build,
including dev rebuilds. In Flutter, build with
`flutter build web --no-web-resources-cdn`, then check that the page loads
nothing for CanvasKit from a Google address.
