# Classic Repair Toolbox TODO

* Go to "Configuration" tab and enable these two options:
  * `Allow notification for BETA version`
  * `Download data from BETA source`

Then update to newest BETA version.

# What to install on your local system?

If you use Windows then the `minipro` executable is distributed with the CRT application, and it can be used out-of-the-box, but if use Linux or macOS, then you will need to compile the sources for the MiniPro and make the executable avilable in `PATH`.

### Linux

* `sudo apt install build-essential`
* `sudo apt install pkg-config`
* `sudo apt install libusb-1.0-0-dev`
* `sudo apt install zlib1g-dev`
* `vi ~/.profile`
* Add at bottom the path for the `minipro` executable:
  * `export PATH="$PATH:/home/user/path-to-minipro-executable"`
* Check from anywhere in a terminal session, that you can execute the `minipro` application

### macOS

* `sudo bun install build-essential`
* `sudo bun install pkg-config`
* `sudo bun install libusb-1.0-0-dev`
* `sudo bun install zlib1g-dev`
* `vi ~/.profile`
* Add at bottom the path for the `minipro` executable:
  * `export PATH="$PATH:/home/user/path-to-minipro-executable"`
* Check from anywhere in a terminal session, that you can execute the `minipro` application

# What to test in CRT?

* Go to a logic component (e.g. `7406` or `74LS139` or alike) and open the component information popup
  * Click the `Test this IC` button
  * Click the `Run test` button - it should finalize almost instantly
  * Do this for a few IC's
* Go to the PLA component
  * Click the `Test this IC` button
  * Check both the two `Quick (25)` and `Standard (512)` for `Test depth`
  * Click the `Run test` button - it should finalize almost instantly
  * Check the `Full (65536)` for `Test depth`
  * Click the `Run test` button - **how long does this take** (give in up to ~5 minutes to finalize)?
  