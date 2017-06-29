The author of Vega ([vegachess.com](vegachess.com)) has added BBP Pairings as an engine for computing pairings in the Burstein system as of Vega 7.6. If you have Vega 7.6, all you have to do to use BBP Pairings is select "swiss Burstein (BBP)" as the play system when creating a tournament.

Vega 7.5 had support for using BBP Pairings to perform pairings with the Burstein system under the pre-2017 rules. However, because BBP Pairings was not installed automatically with Vega, it had to be downloaded separately. We are no longer supporting this setup, and no new bug fixes will be released for users of Vega 7.5, but we are leaving the instructions here temporarily for interested people:

* First, download and install Vega 7.5 or later from [vegachess.com](vegachess.com).
* Next, go to <https://github.com/BieremaBoyzProgramming/bbpPairings/releases>. If you are using Vega 7.5, you should select version 2.2, since version 3 uses the 2017 bye-eligibility rules, which Vega 7.5 does not support. Choose the download that applies to your operating system (Windows/Linux) and your installation of Vega. If you installed a 32-bit version of Vega (including all Windows users), choose one of the i686 downloads; for the 64-bit Linux distribution of Vega, use the appropriate x86_64 download.
* After you download the file, extract it. On Windows, you can do this by right-clicking on the .zip file and choosing "Extract All…." This will create a new folder at the path you specify.
* Open the extracted folder, and you will find several files, including bbpPairings.exe. Copy bbpPairings.exe, and paste it into the folder called "plugin" inside the location where Vega is installed.
* If Vega is currently running, you should close it and start it again.

Now if you configure a tournament to use the Burstein system in Vega, it will use BBP Pairings for automatic pairings.