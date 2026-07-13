# Ultrasonic

An Arduino library for HC-SR04-class ultrasonic rangefinders — written for the
Virtuabotix Ultrasonic 5V rangefinder I sold back at Virtuabotix. One-wire and
two-wire timing modes, metric/imperial conversion, automatic timeout so a missing
echo doesn't hang your sketch, and optional Versalino-bus support.

## Where it came from

This was one of the sensors Virtuabotix shipped in the 2012–2013 stretch, and it
got a genuinely kind writeup from Paul McWhorter (toptechboy) at the time, which I
still appreciate. The library is the code that came with it — the part that turns
a raw echo pulse into a distance you can actually use.

I'll be straight about the lineage, because it matters for the license: this one
isn't wholly mine. My work here is the Arduino 1.0 compatibility pass, the
one-wire mode, the Versalino-bus support, and the 2012 structural rewrite. Under
that sits an earlier HC-SR04 library by **cnobile (2011)**, which itself built on
**original concepts from ITead Studio (2010)**. The timing approach — and the GPL
terms — come down from that lineage, so unlike my from-scratch libraries this one
stays copyleft. Credit where it's due.

## Install

**Arduino IDE:** download this repo as a ZIP, then *Sketch → Include Library → Add
.ZIP Library…* and pick it (or copy the folder straight into your `libraries/`
directory). Versalino-bus mode uses the bundled `Versalino.h`.

## Usage

```cpp
#include <Ultrasonic.h>

Ultrasonic ultrasonic(12, 13);   // trigger pin, echo pin

void setup() { Serial.begin(9600); }

void loop() {
  long microsec = ultrasonic.timing();
  Serial.print("CM: ");
  Serial.println(ultrasonic.convert(microsec, Ultrasonic::CM));
  delay(1000);
}
```

See `examples/UltrasonicDemo` for a runnable sketch. One-wire and Versalino-bus
modes are handled through the constructor overloads in `Ultrasonic.h`. (The old
statistical helpers — running standard deviation and the like — were split out
into a separate analysis library in the 2012 rewrite, so they're not in here.)

## License

**GPL-3.0-or-later** — see [LICENSE](LICENSE) and [NOTICE](NOTICE). This one keeps
its copyleft license honestly, because it descends from cnobile's and ITead
Studio's earlier work rather than being something I wrote from scratch. If you
build on it, keep it open.

## The full write-up

Specs, the product history, and the McWhorter review:
<https://josephdattilo.com/open-source/ultrasonic/>

— Joseph Dattilo
