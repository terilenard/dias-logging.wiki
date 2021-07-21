# Setup Virtual TPM
The current wiki page describes how to setup the _IBM's TPM 2.0 TSS_ virtual TPM together with the TPM2 Software Stack (TSS), and the TPM tools associated with it. Besides the required dependencies, the commands presented here, that configure and build repositories, were obtain from the installation guide present in the respective repository. In addition to this, service configurations are also offered.

The following guide was tested on a Raspberry Pi 3, running Raspbian OS, with kernel 5.10.17.

## Step 1: Install tpm2-tss

The following commands, that configure and build the _tpm2-tss_ library originate from [here](https://github.com/tpm2-software/tpm2-tss/blob/master/INSTALL.md).

Install the dependencies:

`
sudo apt -y install autoconf-archive libcmocka0 libcmocka-dev procps iproute2 build-essential git pkg-config gcc libtool automake libssl-dev uthash-dev autoconf doxygen libjson-c-dev libini-config-dev libcurl4-openssl-dev
`

Clone the repository:

`
git clone https://github.com/tpm2-software/tpm2-tss.git
`

`
cd tpm2-tss.git
`

If a different configuration is wanted for the library, please consult the [official installation guide](https://github.com/tpm2-software/tpm2-tss/blob/master/INSTALL.md) for additional parameters than the default ones.

`
./bootstrap
`

`
./configure
`

Compile:

`
make -j4
`

`
sudo make install
`

Post install, as recommended in the install guide:

> It may be necessary to run ldconfig (as root) to update the run-time bindings before executing a program that links against libsapi or a TCTI library:

`
sudo ldconfig
`