# Setup

* Download and build the [2mantools](https://github.com/mikesoloviev/2man-tools) console application
* Add **2mantools** to the _Tools_ menu of _Visual Studio_
  * Open _Tools_ > _External Tools_
  * Click _Add_
  * Fill the form fields
    * Title: _2mantools_
    * Command: (Path to _2mantools.exe_)
    * Arguments: _-a upgrade_
    * Initial directory: _$(ProjectDir)_
  * Check _Use Output window_
  * Click _Apply_ and _OK_