_CRT_ can control a network connected oscilloscope from the keyboard/numpad, from within the component information window. The controlling is not available on the "Oscilloscope" tab itself.

To enable and use the controls then you must do this:

* Check the `Enable network connected oscilloscope tab` checkbox in "Configuration" tab.
* Go to "Oscilloscope" tab and fill in details for your oscilloscope
* When you have connected to your oscilloscope, then click on a component having a oscilloscope baseline (images depicting a working system)
* Make sure `NUMPAD` is on.
* Select an image in component

You can use these keys:

<img width="1051" height="358" alt="image" src="https://github.com/user-attachments/assets/8f339e2c-bf05-49bd-ab8d-9cad2a3b018b" />

If your oscilloscope is not in the list or it actually does not work properly, then please do investigate which **SCPI commands** works for your specific oscilloscope model, as this varies quite a lot - even within same vendor. I do not know all oscilloscopes, nor do I have access to anything else than my own, so you will need to provide this data yourself. You can add and test the required data in the main Excel data file `Classic-Repair-Toolbox.xlsx` in the sheet `Oscilloscope`.