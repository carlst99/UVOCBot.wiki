If you're planning on hosting UVOCBot on a Raspberry Pi, these instructions should help you get ready to go. One thing to note, is that **you will need a Raspberry Pi 2 or upwards**. Unfortunately, the dotnet SDK relies on the ARMv7 architecture, which rules out the first generation and pi Zeroes, which use the ARMv6 architecture. Furthermore, unless you'd like to build MySQL/mariadb yourself, you'll need to be running *Raspbian OS*.

We'll be installing some packages throughout this guide, so start by updating your system:
`sudo apt update && sudo apt upgrade`

### Installing dotnet-5

1. Head over to the [dotnet-5 download page](https://dotnet.microsoft.com/download/dotnet/5.0) and grab the direct link for the Linux ARM*32* SDK binary. Raspbian isn't yet 64-bit, so don't try with the 64-bit binary.
2. In your terminal, run the `wget <address>` command, substituting in the direct download link
3. Now, we'll extract the dotnet package to the `/opt` directory. Run `sudo mkdir -p /opt/dotnet-5 && tar zxf dotnet-sdk-<version>-linux-arm.tar.gz -C /opt/dotnet-5`. Make sure you substitute in your package version
4. Next, we'll install the required dependencies. Run `sudo apt-get -y install libunwind8 gettext`
5. Now, we'll setup our environment to run dotnet. Open your `.bashrc` file in your favourite editor. I like to use nano - `nano ~/.bashrc`. Add the following lines
    1. `export "DOTNET_ROOT=/opt/dotnet-5"`
    2. `export "PATH=$PATH:/opt/dotnet-5"`
6. Finally, run `source ~/.bashrc` to apply the changes.
7. Done! Check that it's working by running `dotnet --info`

### Installing mariadb

This is easy as long as you're running Raspbian. Simply install mariadb using `sudo apt install mariadb-server`. If you *aren't* running Raspbian, you'll probably have to compile mariadb yourself.

---

### Next Steps

Now, head on over to the [Hosting on Linux](Hosting-on-Linux) page and kick things off by setting up mariadb.