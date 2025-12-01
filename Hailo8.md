# Support for Hailo8 AI Card

>**Note**
>
> Building Hailo RT package from source, which is supported by Example Image V1.5.1, is no longer supported by Example Image V1.6.
>
> Use this document to install Hailo packages on the IOT2050.

The following configurations are supported and recommended for achieving optimal
performance with the Hailo8 AI Card:

- IOT2050 SM with Hailo-8™ mPCIe or Hailo-8™M.2 B+M

  ![hailo_sm](./images/hailo_sm.png)

- IOT2050 Advanced with Hailo-8™ mPCIe and heatsink

  ![hailo_advanced](./images/hailo_advanced.png)

For more information about Hailo, please refer to the
[Hailo website](https://hailo.ai/) and the
[Hailo Open Source repository](https://github.com/hailo-ai).

## How to Have a Quick Practice?

>**Note**
>
>Pre-condition: Example Image V1.6 is deployed into IoT2050’s eMMC or plugged-on Micro SD card. IOT2050 starts up with firmware V1.6 and Example Image V1.6 without errors.

### Install HailoRT and driver

- Visit [https://hailo.ai/developer-zone/](https://hailo.ai/developer-zone/)
- Register (If you have no account) and login
- Follow below picture to download `hailort-pcie-driver_4.23.0_all.deb`/`hailort_4.23.0_arm64.deb`
 ![Download Hailo Packages](./images/download_hailo_pacakges.png)

- Copy `hailort-pcie-driver_4.23.0_all.deb`/`hailort_4.23.0_arm64.deb` to IOT2050, then run below command on IOT2050:

  ```bash
  apt update && apt install -y dkms
  dpkg -i hailort-pcie-driver_4.23.0_all.deb
  dpkg -i hailort_4.23.0_arm64.deb
  # Reboot IOT2050 to load Hailo driver
  reboot
  ```

### Install HailoRT Python package

>**Note**
>
>1. IOT2050 Example Image V1.6 uses Python 3.13, but Hailo does not provide Hailo8 support for Python 3.13. Therefore, you need to create a Python virtual environment and install the Python 3.12 version of the HailoRT Python package.
>2. The released IOT2050 Example Image V1.6 does not include the HailoRT Python package; install it manually using the steps below.

1. Instal pyenv and Python 3.12 via pyenv

   - Install dependencies for pyenv

      ```bash
      apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git
      ```

   - Install pyenv

      ```bash
      curl https://pyenv.run | bash

      cat << EOF >> ~/.bashrc
      export PYENV_ROOT="\$HOME/.pyenv"
      [[ -d \$PYENV_ROOT/bin ]] && export PATH="\$PYENV_ROOT/bin:\$PATH"
      eval "\$(pyenv init - bash)"
      eval "\$(pyenv virtualenv-init -)"
      EOF
      ```

   - Install Python 3.12 using pyenv

      ```bash
      pyenv install 3.12.12
      source ~/.bashrc
      ```

2. Install HailoRT Python package

   - Visit [Hailo Developer Zone](https://hailo.ai/developer-zone/)
   - Register (If you have no account) and login
   - Follow below picture to download `hailort-4.23.0-cp312-cp312-linux_aarch64.whl`

     ![download HailoRT Python package](./images/download_hailort_python_pacakges.png)

   - Copy `hailort-4.23.0-cp312-cp312-linux_aarch64.whl` to IOT2050,
     then run below command on IOT2050:

      ```bash
      # Switch to Python 3.12 environment if not yet done
      pyenv shell 3.12.12
      # Check Python version
      python --version
      # Install HailoRT Python package
      pip install hailort-4.23.0-cp312-cp312-linux_aarch64.whl
      ```

   - Test HailoRT Python package via Hailo Application Code Examples

        ```bash
        # Switch to Python 3.12 environment if not yet done
        pyenv shell 3.12.12
        # Check Python version
        python --version
        # Clone Hailo Application Code Examples repository
        git clone --depth=1 https://github.com/hailo-ai/Hailo-Application-Code-Examples.git
        # Download model files and sample video for object detection example
        apt install -y jq
        cd Hailo-Application-Code-Examples/runtime/resources_download
        ./get_input.sh get --app object_detection --i bus --target-dir ../python/object_detection/
        ./get_hef.sh get --app object_detection --hw-arch hailo8 --net yolov10b --dest ../python/object_detection/
        cd ../python/object_detection/
        # Install required Python packages
        pip install -r requirements.txt
        # Run object detection example
        python ./object_detection.py -n yolov10b.hef -i bus.jpg
        ```

     Expected output:

     There should be a image file named `output_x.png` (where `x` is a number) generated in `output` directory, such as below:

     ![object detection output](./images/object-detection-bus.png)

### Install tappas

- Follow [Manual install guide](https://github.com/hailo-ai/tappas/blob/master/docs/installation/manual-install.rst) to install dependency packages, below is a brief instruction.

  ```bash
  apt-get install -y rsync ffmpeg x11-utils python3-pip python3-setuptools python3-virtualenv  cmake git gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio python3-gi python3-gi-cairo gir1.2-gtk-3.0 libopencv-imgcodecs410 libopencv-imgproc410

  apt-get install -y pkg-config gcc-12 g++-12 libopencv-dev python3-opencv python-gi-dev libzmq3-dev python3-dev libcairo2-dev libgirepository1.0-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev python-gi-dev
  ```

  If you are using Python installed via pyenv and have already activated the corresponding Python environment, please install `virtualenv` using `pip`:

  ```bash
  pip install virtualenv
  ```

- Clone tappas

  ```bash
  git clone --depth=1 -b v5.1.0 https://github.com/hailo-ai/tappas.git
  cd tappas
  mkdir -p hailort
  git clone https://github.com/hailo-ai/hailort.git hailort/sources
  ```

- Install tappas

  ```bash
  ./install.sh --skip-hailort --target-platform aarch64 --compile-num-of-cores 1
  ```

- Run tapps example

  >**Note**
  >
  >This example needs desktop environment, please follow `Install Desktop <https://github.com/siemens/meta-iot2050/wiki/Desktop>`_ to install desktop environment before running example.
  >
  >For IOT2050 SM users, you also need to install a remote desktop tool to access the device via remote desktop (the IOT2050 SM has no physical display interface).

  ```bash
  cd tappas/apps/detection/
  ./detection.sh
  ```

  ![sample](./images/sample.gif)
