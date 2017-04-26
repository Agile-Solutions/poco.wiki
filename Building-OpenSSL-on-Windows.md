In order to build OpenSSL on Windows for AgileClient and AgileServer, follow these steps:

# Set Up Prerequisites

Download and install the following software packages:

* [7-Zip](http://www.7-zip.org/) to unpack the OpenSSL source code archive (.tar.gz)
* Perl ([ActiveState](https://www.activestate.com/activeperl/downloads)) in order to build OpenSSL

# Get OpenSSL Sources

* Get the OpenSSL sources from the [OpenSSL Downloads Page](https://www.openssl.org/source/).
* Unpack the source code package (openssl-1.0.2k.tar.gz) using 7-zip. This is a two-step process. First,
  expand the GZip-compressed _.tar.gz_, then unpack the _openssl-1.0.2k.tar_ file, resulting in a directory named
  _openssl-1.0.2k_.

# Build OpenSSL Static Libraries

Launch a _VS2015 x86 Native Tools Command Prompt_ and _cd_ into the _openssl-1.0.2k_ directory. Then run the following commands:

## Configure OpenSSL

```
> perl Configure VC-WIN32 no-asm --prefix=C:\OpenSSL-Win32
> ms\do_ms
```

## Build OpenSSL Libraries

```
> nmake -f ms\nt.mak 
```

## Install OpenSSL Libraries

```
> nmake -f ms\nt.mak install
```
