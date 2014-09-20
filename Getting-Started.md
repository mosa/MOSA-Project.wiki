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

Next double click on the "Launcher.bat" script, which will bring up the MOSA Launcher tool (screenshot below) that can:

* Compile the operating system
* Create a virtual disk image, with the compiled binary and boot loader
* Launch a virtual machine instance (QEMU by default)

By default, the reference CoolWorld operating system demo is pre-selected. Click the "Compiler and Emulator" button to compile and launch the demo.

![MOSA Launcher](https://raw.githubusercontent.com/mosa/MOSA-Screenshots/master/MOSA%20Launcher.png)

![MOSA CoolWorld Demo](https://raw.githubusercontent.com/mosa/MOSA-Screenshots/master/MOSA%20QEMU%20CoolWorld.png)
