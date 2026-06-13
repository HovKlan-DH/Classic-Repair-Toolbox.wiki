# Classic Repair Toolbox TODO

* Go to `Configuration` tab and enable these two options:
  * `Allow notification for BETA version`
  * `Download data from BETA source`

Then update to newest BETA version.

# What to install on your local system?

If you use Windows then the MiniPro application is distributed with the CRT application, and it can be used out-of-the-box, but if use Linux or macOS, then you will need to compile the sources for the MiniPro and make the executable avilable in `PATH`.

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
  
# Known issues

We have already discovered an issue with the PLA 65K test taking "too long time" to execute - from ~1 minute to ~5 minutes, depending on system. Jonathan will be investigating this.

As such this is not a bug, as the TL866/T48/T56 hardware cannot support it any better (not fast enough), but if you get a green/success test, then the truth-table is tested OK/good, but the **timing has not been tested!** This means that there could potentially be cases where this will actually fail in the physical computer due to these timing requirements. **The big question here is... is this acceptable by the users???** Or is this considered too insecure a result and by then the test in CRT will never be used? As info - if the test fails, then you can be sure the IC is broken (truth-table does not match)!

UI is not final, and we need to figure out exactly how it should be implemented. Maybe the as-is is fine for the first public version, but ideas are welcome.