# Setup

* Download and build the [2mantools](https://github.com/mikesoloviev/2man-tools) console application
* Ensure that the paths to the needed database shells are up to date by checking [settings](./07-Settings)
* Add **2mantools** to the _Tools_ menu of _Visual Studio_
  * Open _Tools_ > _External Tools_
  * Click _Add_
  * Fill the form fields
    * Title: _2mantools_
    * Command: (Path to _2mantools.exe_)
    * Arguments: _-a **template**_
    * Initial directory: _$(ProjectDir)_
  * Check _Use Output window_
  * Click _Apply_ and _OK_

**template** is the name of the file (extension _.sut_) in the same folder where _2mantools.exe_ is located.
It contains the script which runs the installation procedures and modifies the web app files. 
The available templates are described in [Templates](./03-Templates) section.
You can also create your own templates -- see [Customization](./04-Customization) section.