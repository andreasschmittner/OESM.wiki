
***
## Welcome to the wiki for the Open Earth System Model (OESM)!

Here, we intended to guide users through basic model set-up, editing the parameters for a run, and an overview of the internal workings of the Earth System Model (ESM), the Ice Sheet Model (ISM), and coupler.

## Download Code and Input Data

Start with cloning OESM:
```sh
git clone https://github.com/andreasschmittner/OESM.git
cd OESM
```
Download [input data](https://zenodo.org/records/17497074) required by the ice sheet model.
```
wget https://zenodo.org/records/17497074/files/Data.tar.gz
```

unzip and untar
```
gunzip Data.tar.gz
tar -xvf Data.tar
```

Link data files to ice model
```
cd oesm_11_template022/pim
ln -s ../../Data/Data_* .
cd ../..
```

## Create new run

To start a new run, create a new directory by copying over a template folder (e.g. oesm_11_template022). The "11" denote input parameters to the coupler indicating that the coupling is fully two-way with ice sheet topography and freshwater fluxes provided to the climate model. "00" would indicate one-way coupling in which the ice model does not impact the climate model. 
```
cp -r oesm_11_template022 my_first_oesm_run
cd my_first_oesm_run
```
The template contains all of the ESM code in the */uvic* folder and the ISM in the */pim* folder. We recommend to copy a template instead of a model which has already been run, since a folder with a completed model run will contain ~100s of GB of output files, which you would need to remove before starting a new run.

When you create a run, or restart an existing run, you need to reset the restart files. Restart files are snapshots of the ESM and ISM which provide the initial conditions. These files are created at the end of a model run, and can be used to either continue that run (no copying needed) or to start an entirely new run from an existing benchmark. 

The coupled model needs two files to successfully restart, `restart.nc` (for UVic), and `restartin` (for the ISM). `restart.nc` sets the initial conditions for UVic, while `restartin` sets the initial conditions for the ISM. 

The restart files needs to be unzipped since they exceed github file size limits.
```sh
cd /uvic/data
gunzip restart.nc.gz  
cd ../../pim/ais
gunzip restartin.gz
```

## ISM

When performing a coupled run, you need to make sure that your ice model executable (`ais.exe`) in `pim/ais` is up to date. If the ice model hasn't been modified (either in the `make_ais` instructions or in the model code itself), you are good to go. 

However, if you have modified either [`make_ais`](https://github.com/andreasschmittner/OESM/wiki/ISM-Makefile-(make_ais)) or the code files (in our template, found in `/Code_em021623`), you need to recompile the ice model. Once you have made all of your changes, run:

```sh
gmake -f make_ais
```

which will create a new ais.exe in the `/ais` directory unless there are compilation errors. If there are compilation errors you'll need to fix those before recompiling. It is good practice to check if the executable was created e.g. using `ls -ltr ais` (ais.exe should have a current date and time).

## ESM

To compile a new version of UVic, required when you make any changes to mk.in, run the command:

```sh
mk e
```
in the `/uvic` directory.

------------
The original of this wiki page was created by [Schmitty Thompson](https://github.com/sb-thompson).
