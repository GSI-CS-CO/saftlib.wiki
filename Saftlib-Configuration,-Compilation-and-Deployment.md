# Saftlib Configuration, Compilation and Deployment

## Configuration

**Getting Interface documentation**

You need to have installed the following packages (debian) before you configure Saftlib:

* docbook-utils
* libglib2.0-dev

## Compilation

1. Check out saftlib (git clone https://github.com/GSI-CS-CO/saftlib.git)
2. Go to the project directory: `cd saftlib`
3. Run autogen: `./autogen.sh`
4. Run configure: `/configure` (important arguments may be: --prefix=/usr --sysconfdir=/etc)

## Install locally

1. Install: `make install`

## Deployment

1. Create a tar-ball for your target system: `make dist`

## Start saftlib

1. Example: `sudo /usr/sbin/saftd exploder5a:dev/wbm0` (in case you used the shown configure arguments)