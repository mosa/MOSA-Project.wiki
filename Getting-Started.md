### Prerequisites

Download the MOSA source code via a [zip download](https://github.com/mosa/MOSA-Project/archive/master.zip) or git:

<pre>
git clone https://github.com/mosa/MOSA-Project.git
</pre>

**Windows**

Install [Visual Studio 2013](http://www.visualstudio.com), any version including the free [Express Edition](http://www.microsoft.com/express/Downloads) from [Microsoft](http://www.microsoft.com).

**Linux**

Install [Mono](http://www.mono-project.com) and [Qemu](http://wiki.qemu.org/Main_Page).

<pre>
sudo apt-get -y install mono-devel qemu
</pre>

**Mac**

Install [Mono](http://www.mono-project.com) and [Qemu](http://wiki.qemu.org/Main_Page).

### Running

On Windows, double click on the "Compile.bat" script in the root directory to compiler all the tools, sample kernels, and demos.

Next double click on the "Launcher.bat" script, which will bring up the a GUI tool that can:

* Compile the operating systems
* Create an virtual disk image, with the compiled binary and boot loader
* Launch a virtual machine instance (QEMU by default)

See some [[Screenshots]].
