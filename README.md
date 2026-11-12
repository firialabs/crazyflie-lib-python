# Firia Labs CodeAIR port of cflib

This branch holds Firia Labs' port of a small part of Bitcraze's
[crazyflie-lib-python](https://github.com/bitcraze/crazyflie-lib-python) (`cflib`), as it runs
on the CodeAIR drone. The repository's `master` branch is an unchanged copy of Bitcraze's.

The port is adapted for CircuitPython on CodeAIR's ESP32-S3: threading is removed and polling
replaces sleeps, and packets go to the flight controller through CodeAIR's `crtp` module. It
contains only the modules CodeAIR uses: the commander, the motion commander, the high-level
commander and the position high-level commander.

LabBlocks, Firia Labs' open-source block and Python coding environment, fetches this branch at
a pinned commit to simulate CodeAIR flight in the browser.

## License

GNU General Public License, version 2 or (at your option) any later version, as in the original
library. See `COPYING`. Original code copyright Bitcraze AB; modifications copyright Firia, Inc.
