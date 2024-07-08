## Installation and Setup

This guide walks you through installing and setting up Synthalingua on your system.

### Prerequisites

Before you begin, ensure you have the following installed:

* **Python 3.10.9 or later (but not 3.11 or higher), 64-bit version:** Download and install Python from [https://www.python.org/downloads/](https://www.python.org/downloads/). Make sure to grab the **x64 (64-bit) version**, as this program is not compatible with x86 (32-bit).
* **FFmpeg:** Synthalingua uses FFmpeg for audio processing. Download and install it from [https://ffmpeg.org/download.html](https://ffmpeg.org/download.html). Make sure to add FFmpeg to your system's PATH environment variable. You can find detailed instructions on how to install and set up FFmpeg here: [https://github.com/cyberofficial/Synthalingua/issues/2#issuecomment-1491098222](https://github.com/cyberofficial/Synthalingua/issues/2#issuecomment-1491098222)
* **Git:** (Optional) If you want to clone the repository from GitHub, you'll need Git. Download and install it from [https://git-scm.com/downloads](https://git-scm.com/downloads/).
* **CUDA:** (Optional) If you plan to use your NVIDIA GPU for processing, you'll need to install CUDA. Download it from [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads).

### Installation Steps

1. **Install Python:**
   - Download the Python 3.10.9 (or higher, but not 3.11 or higher) installer from [https://www.python.org/downloads/](https://www.python.org/downloads/) and run it.
   - **Make sure to select the 64-bit installer.**
   - Ensure you check the "Add Python to PATH" option during installation. If you don't, you'll need to add it manually (see [https://datatofish.com/add-python-to-windows-path/](https://datatofish.com/add-python-to-windows-path/)).

2. **Install Git (Optional):**
   - If you're cloning the repository, download the Git installer from [https://git-scm.com/downloads](https://git-scm.com/downloads/) and run it.
   - Using default settings is usually fine.

3. **Install FFmpeg:**
   - Follow the instructions provided in the README: [https://github.com/cyberofficial/Synthalingua/issues/2#issuecomment-1491098222](https://github.com/cyberofficial/Synthalingua/issues/2#issuecomment-1491098222)

4. **Install CUDA (Optional):**
   - If you're using an NVIDIA GPU, download and install CUDA from [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads).

5. **Run Setup Script:**
   - **On Windows:** Open a command prompt and run `setup.bat`.
   - **On Linux:** Open a terminal and run `setup.bash`. Make sure you have `gcc` and `portaudio19-dev` (or `portaudio-devel`) installed.

6. **Run Synthalingua:**
   - After the setup script completes, it will create a batch file (Windows) or bash script (Linux) to run Synthalingua.
   - You can edit this file to customize the command-line arguments according to your needs (see the [Basic Usage](Basic-Usage) page for details).

### Important Notes

* **Virtual Environments:** It's highly recommended to use a virtual environment to manage project dependencies. You can create one using `python -m venv synthalingua-env` and activate it with `synthalingua-env\Scripts\activate` (Windows) or `source synthalingua-env/bin/activate` (macOS/Linux).
* **Whisper Models:** Synthalingua will automatically download the necessary Whisper models when you first run the script.
* **Troubleshooting:** If you encounter issues during installation, refer to the "Troubleshooting" section in the README or create an issue on the GitHub repository. 