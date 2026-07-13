# Ultrasonic

Arduino library for HC-SR04-class ultrasonic rangefinders, written for the
Virtuabotix Ultrasonic 5V 1-or-2-wire rangefinder sensor. One-wire and
two-wire timing modes, metric/imperial distance conversion, automatic
timeout handling, and optional Versalino bus support for Virtuabotix
Versalino boards.

Restored from the Virtuabotix-era codebase and published for
[josephdattilo.com/open-source/ultrasonic/](https://josephdattilo.com/open-source/ultrasonic/),
which has the full product write-up, specs, and history.

## Install

**Arduino IDE (manual):**

1. Download this repository as a ZIP.
2. Sketch → Include Library → Add .ZIP Library... → select the downloaded ZIP.
3. Restart the Arduino IDE. The library appears under Sketch → Include Library → Ultrasonic.

Or clone/copy this folder directly into your Arduino `libraries/` directory
(the folder itself, containing `Ultrasonic.h`).

## Usage

```cpp
#include <Ultrasonic.h>

#define TRIGGER_PIN  12
#define ECHO_PIN     13

Ultrasonic ultrasonic(TRIGGER_PIN, ECHO_PIN);

void setup() {
  Serial.begin(9600);
}

void loop() {
  long microsec = ultrasonic.timing();
  float cm = ultrasonic.convert(microsec, Ultrasonic::CM);
  float in = ultrasonic.convert(microsec, Ultrasonic::IN);
  Serial.print("CM: "); Serial.print(cm);
  Serial.print(", IN: "); Serial.println(in);
  delay(1000);
}
```

See `examples/UltrasonicDemo` for a runnable sketch. (`examples/UltrasonicStdDev`
is kept for historical completeness but does not compile against this version
of the library — see the Known issue note below.)

Two-wire mode (separate trigger/echo pins) is shown above. One-wire mode and
Versalino-bus mode are supported via the constructor/`begin()` overloads in
`Ultrasonic.h`; Versalino bus mode requires the bundled `Versalino.h`.

## Known issue

`examples/UltrasonicStdDev/UltrasonicStdDev.pde` calls `sampleCreate()` and
`unbiasedStdDev()`, methods that do not exist on this repository's
`Ultrasonic` class — they were removed in the 2S0A rewrite (statistical
helpers were split into a separate, unrelated analysis library that isn't
part of this repo). That sketch will not compile as-is. Use
`examples/UltrasonicDemo` for working example code. See `NOTICE` for detail.

## License and lineage

Licensed **GPL-3.0-or-later** — see [`LICENSE`](LICENSE).

This library is not solely original work. Per the history block at the top
of `Ultrasonic.h`/`Ultrasonic.cpp`, it is Joseph Dattilo's (Virtuabotix LLC)
rewrite and extension of an earlier **HC-SR04 library by cnobile (2011)**,
which itself builds on **original concepts by ITead Studio (2010)**. Joseph
Dattilo's authorship covers the Arduino 1.0 compatibility update, one-wire
mode, Versalino bus support, and the 2012 structural rewrite; the underlying
timing approach and GPL terms are inherited from that earlier lineage. Full
detail in [`NOTICE`](NOTICE).

Project page: <https://josephdattilo.com/open-source/ultrasonic/>
