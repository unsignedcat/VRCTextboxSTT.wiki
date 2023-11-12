With default settings, this program has following requirements:

- [.NET 4.8.1](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net481-web-installer) (***Should*** be preinstalled on Windows 10 and up)
- [Visual C++ 2015-2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)
- SteamVR (IF ran in VR, no Oculus/Meta support as of now.)
- Inference on GPU (Recommended): 
  - CUDA enabled GPU (NVIDIA ONLY), otherwise it will fall back to using CPU.
  - ~11gb of available space for installation, ~6GB of space used after successful installation and loading models.
  - ~1GB of available RAM.
  - ~600MB of available VRAM.
- Inference on CPU:
  - ~4gb of available space for installation, ~2GB of space used after successful installation and loading models.
  - ~400MB of available RAM.

> [!NOTE]
> Depending on settings changed in the program those requirements can change exponentially:
> Example VRAM usages:
> ~200MB with base.en
> ~400MB with small.en
> ~500MB with distil-medium.en
> ~900MB with medium.en
> ~900MB with distil-large-v2
> ~1.7GB with large-v2