### Prerequisites

Download the MOSA source code via a [zip download](https://github.com/mosa/MOSA-Project/archive/master.zip) or git:

<pre>
git clone https://github.com/tgiphil/MOSA-Project.git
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

On Windows, double click on the "Run-HelloWorld.bat" script in the root directory. On Linux, execute the "Run-HelloWorld.sh" script in the root directory.

The scripts will:

* Compile MOSA compiler, tools, and sample hello world kernel.
* Compile the hello world kernel to native binary using the MOSA compiler.
* Create an virtual disk image, format it, and then copy the compiled binary and boot loader to the disk image.
* Launch QEMU with the virtual disk image.

See some [[Screenshots]].
