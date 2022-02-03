If you're planning on hosting UVOCBot on a Raspberry Pi, these instructions should help you get ready to go. Please note:
- **You will need a Raspberry Pi 2 or upwards**. Unfortunately, the dotnet SDK relies on the ARMv7 architecture, which rules out the first generation and Pi Zeroes, which use the ARMv6 architecture. 
- Unless you'd like to build mariadb yourself, you'll need to be running **Raspbian OS**.

We'll be installing some packages throughout this guide, so start by updating your system:
```
sudo apt update && sudo apt upgrade
```

### Installing .NET 6.0

1. Head over to the [.NET 6 download page](https://dotnet.microsoft.com/download/dotnet/6.0) and grab the direct link for either the Linux ARM32 or ARM64 SDK binary. Make sure you pick the right package to suit the bitness of your Raspbian installation.

2. Open your terminal and download the package, substituting in the direct download link.
    ```    
    wget <download_link>
    ```

3. Extract the dotnet package to the `/opt` directory. Make sure to substitue in your package version.
    ```
    sudo mkdir -p /opt/dotnet-6 && tar zxf dotnet-sdk-<version>-linux-arm.tar.gz -C /opt/dotnet-6
    ```

4. Install the required dependencies.
    ```
    sudo apt-get -y install libunwind8 gettext
    ```

5. Now, we'll setup our environment to run dotnet. Open your `.bashrc` file in your favourite editor. I like to use nano - `nano ~/.bashrc`. Add the following lines
    ```    
    export "DOTNET_ROOT=/opt/dotnet-6"
    export "PATH=$PATH:/opt/dotnet-6"
    ```

6. Apply the environment changes
    ```
    source ~/.bashrc
    ```

7. Done! Check that it's working by running `dotnet --info`

### Installing mariadb

Note that if you aren't using Raspbian as your OS, you will need to build mariadb yourself. Otherwise, grab it through `apt`:
```
sudo apt install mariadb-server
```

---

### Next Steps

Head on over to the [Hosting on Linux](Hosting-on-Linux) page and kick things off with **Setting up the Database**.