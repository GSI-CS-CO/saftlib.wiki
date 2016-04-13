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

## Known problems

### Compilation: Fatal format file error; I'm stymied

(La)TeX applications often fail with this error when you’ve been playing with the configuration, or have just installed a new version. 

Solution: `fmtutil --all; make clean; make`

Resources:
* http://www.tex.ac.uk/FAQ-formatstymy.html