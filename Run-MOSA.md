### Prerequisites

1. Download the MOSA source code. 

2. *Windows*: Install [Visual Studio 2013](http://www.visualstudio.com), any version including the free [Express Edition](http://www.microsoft.com/express/Downloads) from [Microsoft](http://www.microsoft.com).

3. *Linux*: Install [Mono](http://www.mono-project.com) and [Qemu](http://wiki.qemu.org/Main_Page).

<pre>
sudo apt-get -y install mono-devel qemu
</pre>

4. *MacOS*: Install [Mono](http://www.mono-project.com) and [Qemu](http://wiki.qemu.org/Main_Page).

### Running

On Windows, double click on the "Run-HelloWorld.bat" script in the root directory. On Linux, execute the "Run-HelloWorld.sh" script in the root directory.

The scripts will:

* Compile MOSA compiler, tools, and sample hello world kernel.
* Compile the hello world kernel to native binary using the MOSA compiler.
* Create an virtual disk image, format it, and then copy the compiled binary and boot loader to the disk image.
* Launch QEMU with the virtual disk image.

See some [[Screenshots]].
