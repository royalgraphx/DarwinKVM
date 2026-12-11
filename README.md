<p align="center">
  <img width="40%" height="40%" src="./docs/assets/royalgraphx/DarwinKVMLogo.png">
</p>

<p align="center">
  <img width="80%" height="80%" src="./docs/assets/DarwinKVM/HeaderTextOnly.png">
</p>

<h3 align="center">The Advanced Guide for running macOS within QEMU</h3>
<h5 align="center">Host Requirements, Host Configuration, Setting Expectations, GRUB and systemd-boot Support, Package Configuration, Bridged Networking using systemd, IOMMU Viability, x86_64 and PowerPC Support, OpenCore for Q35 as Mac Pro models, Hardware Compatibility Charts, DarwinFetch + DiskProvision, Virt-Manager XMLs, Single and Dual GPU Setup passthrough, QEMU and macOS Debugging, Fake Core Count for incompatible CPU Topologies, CPU Thread Pinning, VirtIO Thread for disk images, Motherboard Audio passthrough, Bridged Networking on Ethernet, KB/M Sharing via Evdev, Custom Memory Mapping, USB Controller Mapping, Display Overrides, sPPT / Zero-RPM Disable, Legacy NVIDIA Patching, Home of the VMHide Kernel Extension. Welcome to DarwinKVM!</h5>

</br>
<hr>
</br>
<h3 align="center">This is the git repository contents itself, please follow the documentation <a href="https://docs.darwinkvm.org/">here!</a></h3>
<h5 align="center">This is NOT a Pre-Built EFI! You are responsible for creating one reading the documentation above.</h5>
</br>
<hr>

<p align="center">
  <img width="650" height="200" src="./docs/assets/Headers/HeaderGallery.png">
</p>

<details align="center">
  <summary><b>Click to expand the OS X / macOS Showcase Gallery</b></summary>

<br>
<h5 align="center">The entries can have various (but not all) information tagged:</h5>

<br>
<h2 align="center"><b>Name of OS release</b></h2>
<h5 align="center"><i>Mac Model (####) - ModelIdentifier#,#</i></h5>
<h5 align="center"><i>Another supported Mac Model (####) - ModelIdentifier#,#</i></h5>
  <h3 align="center">
    Architecture - Mac Product Name - Credits: @username
  </h3>
<div>
  <h3 align="center">
    Product Version - Product Codename (Product Build Number) - Graphics Processing Unit
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Example/Example.png"><img src="./docs/gallery/Example/Example.png" alt=""></a>
</div>
<br>
<br>

<h5 align="center">The entries can have multiple screenshots of the various versions of said release. The gallery is sorted by chronological order. 10.6.8 will appear above 10.6.4 and so on. We also have Server variants, and AppleInternal copies running under DarwinKVM showcased here. Preservation is key! Submit your very own screenshot via the <a href="https://discord.gg/UjmHNbej4p">Discord</a> in the <a href="https://discord.com/channels/1131552514412654683/1140004584216072252">#showcase</a> channel for consideration in the next update.</h5>

<br>
<br>
<br>
<hr>
<h2 align="center"><b>macOS Tahoe</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    26.1 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Tahoe/HacPro261.png"><img src="./docs/gallery/Tahoe/HacPro261.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    26.0.0 Developer Beta 1 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Tahoe/HacPro26Beta.png"><img src="./docs/gallery/Tahoe/HacPro26Beta.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Sequoia</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    15.1.1 - WX 9100 16GB - x86_64 - Credits: @athleticat
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sequoia/athleticatMacPro71Seq1511.png"><img src="./docs/gallery/Sequoia/athleticatMacPro71Seq1511.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    15.1 - RX 6650 XT 8GB - x86_64 - Credits: @f0xb4t
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sequoia/f0xb4tMacPro71Seq151.png"><img src="./docs/gallery/Sequoia/f0xb4tMacPro71Seq151.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    15.0 Developer Beta 1 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sequoia/HacProKVM15BetaAlt.png"><img src="./docs/gallery/Sequoia/HacProKVM15BetaAlt.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Sonoma</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    14.7 - RX 5700 XT 8GB - x86_64 - Credits: 
    <a href="https://github.com/Naymmmm">@Naymmmm</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sonoma/naymmmiscoolMacPro71Sonoma147.png"><img src="./docs/gallery/Sonoma/naymmmiscoolMacPro71Sonoma147.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    14.5 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sonoma/HacProKVM145.png"><img src="./docs/gallery/Sonoma/HacProKVM145.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    14.4 Beta - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sonoma/HacProKVM144Beta.png"><img src="./docs/gallery/Sonoma/HacProKVM144Beta.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    14.3 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sonoma/HacProKVM143.png"><img src="./docs/gallery/Sonoma/HacProKVM143.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    14.2.1 - RX 6750 XT 12GB - x86_64 - Credits: 
    <a href="https://github.com/heliokroger">@heliokroger</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sonoma/Helio1421.png"><img src="./docs/gallery/Sonoma/Helio1421.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    14.1 - RX 6800 XT 16GB - x86_64 - Credits: 
    <a href="https://github.com/haxi0">@haxi0</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sonoma/haxi0DKVM141.png"><img src="./docs/gallery/Sonoma/haxi0DKVM141.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    14.0 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sonoma/HacProKVM140.png"><img src="./docs/gallery/Sonoma/HacProKVM140.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Ventura</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    13.5.1 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Ventura/HacProKVM1351.png"><img src="./docs/gallery/Ventura/HacProKVM1351.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    13.5 - GTX 1050 Ti 4GB - x86_64 - Credits: 
    <a href="https://github.com/Zormeister">@Zormeister</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Ventura/ZormDKVMnvidia.png"><img src="./docs/gallery/Ventura/ZormDKVMnvidia.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    13.5 - RX 5600 XT 6GB - x86_64 - Credits: 
    <a href="https://github.com/rolowilde">@rolowilde</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Ventura/kaggsterDKVM135.png"><img src="./docs/gallery/Ventura/kaggsterDKVM135.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    13.4 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Ventura/HacProKVM134.png"><img src="./docs/gallery/Ventura/HacProKVM134.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Monterey</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    12.7.5 - RX 6600 8GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Monterey/ProMacMonterey.png"><img src="./docs/gallery/Monterey/ProMacMonterey.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Big Sur</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    11.7.10 - ATI Radeon HD 5450 2GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/BigSur/MP51BigSurATI.png"><img src="./docs/gallery/BigSur/MP51BigSurATI.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS 10.16</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    AppleInternal GoldenGateSpike (20A2314a) - VESA / VGA Graphics - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/1016/1016CataSurMacPro71.png"><img src="./docs/gallery/1016/1016CataSurMacPro71.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Catalina</b></h2>
<h5 align="center"><i>Mac Pro (2019) - MacPro7,1</i></h5>
<div>
  <h3 align="center">
    10.15.7 - ATI Radeon HD 5450 2GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Catalina/MP51CatalinaATI.png"><img src="./docs/gallery/Catalina/MP51CatalinaATI.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Mojave</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.14.6 - NVIDIA GeForce GTX 760 2GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Mojave/LexiMP51.png"><img src="./docs/gallery/Mojave/LexiMP51.png" alt=""></a>
</div>

<div>
  <h3 align="center">
    10.14.6 - ATI Radeon HD 5450 2GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Mojave/MP51MojaveATI.png"><img src="./docs/gallery/Mojave/MP51MojaveATI.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS High Sierra</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.13.6 - GTX 470 1280MB
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/HighSierra/HacProKVM10136.png"><img src="./docs/gallery/HighSierra/HacProKVM10136.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>macOS Sierra</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.12.6 - GTX 470 1280MB
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sierra/MP51SierraGTX.png"><img src="./docs/gallery/Sierra/MP51SierraGTX.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.12.5 - AppleInternal Phoenix (16F5049f) - GTX 470 1280MB
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Sierra/ProMacSierraInternal.png"><img src="./docs/gallery/Sierra/ProMacSierraInternal.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X El Capitan</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.11.6 - ATI Radeon HD 5450 1GB - x86_64 - GPU Donated By: 
    <a href="https://github.com/PJFrye">@PJFrye</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/ElCapitan/MP51CaptainATIMatty.png"><img src="./docs/gallery/ElCapitan/MP51CaptainATIMatty.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.11.6 - NVIDIA GTX 760 2048MB - x86_64 - Credits: 
    <a href="https://github.com/lexira1n">@lexira1n</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/ElCapitan/ElCapLexiGTX.png"><img src="./docs/gallery/ElCapitan/ElCapLexiGTX.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Yosmite</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.10.5 - ATI Radeon HD 5450 1GB - x86_64 - GPU Donated By: 
    <a href="https://github.com/PJFrye">@PJFrye</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Yosemite/MP51YosATIMatty.png"><img src="./docs/gallery/Yosemite/MP51YosATIMatty.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.10.5 - NVIDIA GTX 760 2048MB - x86_64 - Credits: 
    <a href="https://github.com/lexira1n">@lexira1n</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Yosemite/LexiYosGTX.png"><img src="./docs/gallery/Yosemite/LexiYosGTX.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Mavericks</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.9.5 - ATI Radeon HD 5450 1GB - x86_64 - GPU Donated By: 
    <a href="https://github.com/PJFrye">@PJFrye</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Mavericks/MP51MavericksATIMatty.png"><img src="./docs/gallery/Mavericks/MP51MavericksATIMatty.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.9.5 - NVIDIA GTX 760 2048MB - x86_64 - Credits: 
    <a href="https://github.com/lexira1n">@lexira1n</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Mavericks/LexiMavGTX.png"><img src="./docs/gallery/Mavericks/LexiMavGTX.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Mountain Lion</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.8.5 - ATI Radeon HD 5450 1GB - x86_64 - GPU Donated By: 
    <a href="https://github.com/PJFrye">@PJFrye</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/MountainLion/MP51MLATIMatty.png"><img src="./docs/gallery/MountainLion/MP51MLATIMatty.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.8.5 - NVIDIA GTX 760 2048MB - x86_64 - Credits: 
    <a href="https://github.com/lexira1n">@lexira1n</a>
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/MountainLion/LexiMLGTX.png"><img src="./docs/gallery/MountainLion/LexiMLGTX.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Lion</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<div>
  <h3 align="center">
    10.7.5 - ATI Radeon HD 5450 2GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Lion/MP51LionATI.png"><img src="./docs/gallery/Lion/MP51LionATI.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.7.5 - GTX 470 1280MB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Lion/ProMacLion.png"><img src="./docs/gallery/Lion/ProMacLion.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Snow Leopard</b></h2>
<h5 align="center"><i>Mac Pro (2010) - MacPro5,1</i></h5>
<h5 align="center"><i>Xserve Xeon (2009) - Xserve3,1</i></h5>
<h5 align="center"><i>Mac mini (2009) - Macmini3,1</i></h5>
<h5 align="center"><i>PowerMac G4 AGP (1999) - PowerMac3,1</i></h5>
<div>
  <h3 align="center">
    10.6.8 - ATI Radeon HD 5450 2GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/SnowLeopard/ProMacSnowLeopardHD5450-2.png"><img src="./docs/gallery/SnowLeopard/ProMacSnowLeopardHD5450-2.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.6.8 Server - ATI Radeon HD 5450 2GB - x86_64
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/SnowLeopard/ProMacSnowLeopardServerHD5450.png"><img src="./docs/gallery/SnowLeopard/ProMacSnowLeopardServerHD5450.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.6.2 - AppleInternal Factory (10C540) - ATI Radeon HD 5450 2GB - i386
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/SnowLeopard/MacMini31SnowLeopardFactory1062.png"><img src="./docs/gallery/SnowLeopard/MacMini31SnowLeopardFactory1062.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.6 - Developer Preview 1 (10A190) - PowerPC
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/SnowLeopard/PowerMacSnowLeopard.png"><img src="./docs/gallery/SnowLeopard/PowerMacSnowLeopard.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Leopard</b></h2>
<h5 align="center"><i>Mac Pro (2009) - MacPro4,1</i></h5>
<h5 align="center"><i>Mac Pro (2008) - MacPro3,1</i></h5>
<h5 align="center"><i>PowerMac G4 AGP (1999) - PowerMac3,1</i></h5>
<div>
  <h3 align="center">
    10.5.8 - VESA / VGA Graphics - i386
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Leopard/MacPro41Leopard1058.png"><img src="./docs/gallery/Leopard/MacPro41Leopard1058.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.5.4 - VESA / VGA Graphics - PowerPC
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Leopard/PowerMacLeopard.png"><img src="./docs/gallery/Leopard/PowerMacLeopard.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.5 Server - VESA / VGA Graphics - i386
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Leopard/MacPro41LeopardServer105.png"><img src="./docs/gallery/Leopard/MacPro41LeopardServer105.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Tiger</b></h2>
<h5 align="center"><i>Mac Pro (2007) - MacPro2,1</i></h5>
<h5 align="center"><i>Mac Pro (2006) - MacPro1,1</i></h5>
<h5 align="center"><i>Apple Developer Transition Kit (2005) - ADP2,1</i></h5>
<h5 align="center"><i>PowerMac G4 AGP (1999) - PowerMac3,1</i></h5>

<div>
  <h3 align="center">
    10.4.11 - VESA / VGA Graphics - i386
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Tiger/MacPro21Tiger10411.png"><img src="./docs/gallery/Tiger/MacPro21Tiger10411.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.4.11 Server - VESA / VGA Graphics - i386
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Tiger/MacPro11TigerServer10411.png"><img src="./docs/gallery/Tiger/MacPro11TigerServer10411.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.4.11 - VESA / VGA Graphics - PowerPC
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Tiger/PowerMacTiger.png"><img src="./docs/gallery/Tiger/PowerMacTiger.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.4.7 - VESA / VGA Graphics - i386
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Tiger/MacPro11Tiger1047.png"><img src="./docs/gallery/Tiger/MacPro11Tiger1047.png" alt=""></a>
</div>
<div>
  <h3 align="center">
    10.4.1 - Apple DTK Build 8B1025 - VESA / VGA Graphics - i386
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Tiger/ADP21-1041.png"><img src="./docs/gallery/Tiger/ADP21-1041.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Panther</b></h2>
<h5 align="center"><i>PowerMac G4 AGP (1999) - PowerMac3,1</i></h5>
<div>
  <h3 align="center">
    10.3 - VESA / VGA Graphics - PowerPC
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Panther/PowerMacPanther.png"><img src="./docs/gallery/Panther/PowerMacPanther.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Jaguar</b></h2>
<h5 align="center"><i>PowerMac G4 AGP (1999) - PowerMac3,1</i></h5>
<div>
  <h3 align="center">
    10.2 - VESA / VGA Graphics - PowerPC
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Jaguar/PowerMacJaguar.png"><img src="./docs/gallery/Jaguar/PowerMacJaguar.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Puma</b></h2>
<h5 align="center"><i>PowerMac G4 AGP (1999) - PowerMac3,1</i></h5>
<div>
  <h3 align="center">
    10.1 - VESA / VGA Graphics - PowerPC
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Puma/PowerMacPuma.png"><img src="./docs/gallery/Puma/PowerMacPuma.png" alt=""></a>
</div>

<hr>
<h2 align="center"><b>Mac OS X Cheetah</b></h2>
<h5 align="center"><i>PowerMac G4 AGP (1999) - PowerMac3,1</i></h5>
<div>
  <h3 align="center">
    10.0.3 - VESA / VGA Graphics - PowerPC
  </h3>
  <a href="https://raw.githubusercontent.com/royalgraphx/DarwinKVM/refs/heads/main/docs/gallery/Cheetah/PowerMacCheetah.png"><img src="./docs/gallery/Cheetah/PowerMacCheetah.png" alt=""></a>
</div>

</details>

<hr>
</br>
</br>
</br>
<h1 align="center">Need Help?</h1>
</br>
<p align="center">
  <img width="50%" height="50%" src="./docs/assets/Discord/discord-logo-white.png">
</p>
<h4 align="center">If you run into any issues, you can join the <a href="https://discord.gg/UjmHNbej4p">DarwinKVM</a> Discord server! Feel free to ping the <span style="color: #d48dff;">@Helpers</span> role within a help channel for support. Hexley provides our discord users with a multitude of commands to assist anyone who may need specific actions performed. Such features that Hexley offers aim to speed up the process with command such as:</h4>

<h6 align="center">/genplatinfo - Generates PlatformInfo for a given Mac model</h6>
<h6 align="center">/checkcoverage - Allows to get a serial numbers Coverage status</h6>
<h6 align="center">/pci - Find PCI devices by vendor ID and device ID.</h6>
<h6 align="center">/usb - Find USB devices by vendor ID and device ID.</h6>
<h6 align="center">/link - Quickly link a URL for someone.</h6>
<h6 align="center">/time - Displays the time of a given user.</h6>

</br>

<h1 align="center">Contributing to the Documentation</h1>
</br>
<p align="center">
  <img width="30%" height="30%" src="./docs/assets/GitHub/GitHub_Logo_White.png">
</p>
<h4 align="center">If you have any changes or improvements you'd like to contribute for review and merge, to update misinformation or outdated information, as well as maybe even adding whole new pages, you can follow the general outline below to get a local copy of the documentation running.</h4>
<h6 align="center">Instructions written for macOS hosts but is adoptable to other OSs.</h6>

</br>

1. Install/Update ``brew`` 
   - Visit https://brew.sh/ for instructions and information.

2. Install/Update ``ruby``
   - Once ``brew`` is installed, you can run ``brew install ruby`` in your terminal.
   - If using ZSH (any recent versions of macOS) Be sure to read the post install text as it suggest you should run the following command to export to PATH:
      - ``echo 'export PATH="/usr/local/opt/ruby/bin:$PATH"' >> ~/.zshrc``
      - Restart Terminal for changes to apply.

3. Install/Update ``gem`` and ``bundler``
   - Run ``gem update`` in your terminal window.
   - Run ``gem install bundler`` in your terminal window.

4. Fork DarwinKVM, git clone your fork, navigate to Docs directory.
   - ``git clone --recursive git@github.com:yourusername/DarwinKVM.git``
   - ``cd DarwinKVM/docs``

5. Installing Docs dependencies, and running the server.
   - Run ``bundle install`` in your terminal window.
   - Running ``bundle exec jekyll serve --incremental`` will build and run a live copy of the DarwinKVM docs on port 4000 by default.
   - To change the port, you can specify the IP address and port to run on, allowing local mobile devices to also connect and preview DKVM Docs.
      - ``bundle exec jekyll serve --host YOUR_IP_ADDRESS --port PORT --incremental``

<h4 align="center">You'll now be able to see the changes you make update live so you can work quickly and preview the final look of your Markdown files easily. Once you are done making your changes you can then proceed to submit a Pull Request for review, and eventual merge to Main.</h4>
<h6 align="center">A big thanks to all contributors and future contributors! ꩓</h6>
