**1. Download/install the required software**

To compile on Windows, you will need to download and install:

* Git
* Visual Studio 2019 Community (compiler)
* vcpkg (package manager)

**2. Set up vcpkg**

Make sure to follow full installation of vcpkg, per Official Quickstart execute the following in cmd or Powershell:

To open Powershell navigate to your desired directory and choose Open PowerShell window here (shift + right click).

If you prefer cmd (command prompt) click on your Start windows button or just use the windows key on your keyboard and search for cmd then navigate to your desired directory using cd e.g. you want to have your vcpkg folder on root of your C drive:

<pre>
cd C:\
</pre>

then you can safely proceed with configuring vcpkg

<pre>
git clone https://github.com/Microsoft/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg integrate install
</pre>

**3. Download the source code**

<pre>
git clone --recursive https://github.com/otland/forgottenserver.git
</pre>

**4. Install libraries**

Choose one set of libraries, depending on the target platform and execute the following in Git Bash or Powershell:

For 64-bit (x64) build:

<pre>
./vcpkg install --triplet x64-windows boost-iostreams boost-asio boost-system boost-filesystem boost-variant boost-lockfree luajit libmysql pugixml cryptopp mpir zlib
</pre>

For 32-bit (Win32) build:

<pre>
./vcpkg install boost-iostreams boost-asio boost-system boost-filesystem boost-variant boost-lockfree luajit pugixml cryptopp mpir libmysql zlib
</pre>

Now enter in this folder `vcpkg\installed\x64-windows\lib` and **copy **`zlib.lib` and **paste renaming it to** `zlib1.lib`

_If 32-bit enter in x32-windows at the place x64-windows_

After choosing and installing one of the library sets, use the command below to integrate the installation with Visual Studio:

<pre>
./vcpkg integrate install
</pre>

**5. Build**

**Open** `vc14/theforgottenserver.vcxproj`. This should launch Visual Studio.

Choose build configuration from the drop downs (Debug or Release and Win32 or x64). For best performance choose Release & x64.

To start compiling **press F7**.