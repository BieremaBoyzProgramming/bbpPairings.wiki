The author of Vega ([vegachess.com](vegachess.com)) has added support in Vega 7.5 for using BBP Pairings to perform pairings with the Burstein system under the pre-2017 rules. However, because BBP Pairings is not installed automatically with Vega, it must be downloaded separately. Please follow these instructions:

* First, download and install Vega 7.5 or later from [vegachess.com](vegachess.com).
* Next, go to <https://github.com/BieremaBoyzProgramming/bbpPairings/releases>. If you are using Vega 7.5, you should select version 2.2, since version 3 uses the 2017 bye-eligibility rules, which Vega 7.5 does not support. Choose the download that applies to your operating system (Windows/Linux) and your installation of Vega. If you installed a 32-bit version of Vega (including all Windows users), choose one of the i686 downloads; for the 64-bit Linux distribution of Vega, use the appropriate x86_64 download.
* After you download the file, extract it. On Windows, you can do this by right-clicking on the .zip file and choosing "Extract All…." This will create a new folder at the path you specify.
* Open the extracted folder, and you will find several files, including bbpPairings.exe. Copy bbpPairings.exe, and paste it into the folder called "plugin" inside the location where Vega is installed.
* If Vega is currently running, you should close it and start it again.

Now if you configure a tournament to use the Burstein system in Vega, it will use BBP Pairings for automatic pairings.