# Procedures to Build & Run (NCAR’s Cheyenne)

## 1. Obtain Required Code and Datasets for Tutorial

[Download WRF-Chem v3.9.1 from mmm website](http://www2.mmm.ucar.edu/wrf/users/download/get_sources.html#WRF-Chem)
[Download WRFV3.9.1 from mmm website](https://www2.mmm.ucar.edu/wrf/users/downloads.html)
[Download WPSV3.9.1 from mmm website](https://www2.mmm.ucar.edu/wrf/users/downloads.html)
[Download WRFDA from mmm website](https://www2.mmm.ucar.edu/wrf/users/wrfda/downloads.html)

Checkout DART/WRF-Chem branch "**__final_wrfchem_upgrade__**" from Github repo
[https://github.com/fossell/DART_development](https://github.com/fossell/DART_development)

```
>> git clone https://github.com/fossell/DART_development/  dart_wrfchem
>> cd dart_wrfchem
>> git checkout -b final_wrfchem_upgrade  origin/final_wrfchem_upgrade
```

* Note:  $DART_DIR refers to top of DART code tree, e.g. dart_wrfchem/


## 2. Build the Required Code (build all in same top-level directory location)

### Build WRF Chem (v3.9.1)

* Helpful information links:
    * [NOAA WRF-Chem Website](https://ruc.noaa.gov/wrf/wrf-chem/)
    * [Compiling code tutorial](https://ruc.noaa.gov/wrf/wrf-chem/wrf_tutorial_exercises_v35/compiling_code.html)
    * [WRF-Chem Users Guide](https://ruc.noaa.gov/wrf/wrf-chem/Users_guide.pdf)

* Unpack WRFV3.9.1
    ```
    >>  cd WRFV3
    ```
    * Unpack WRF-Chem v3.9.1 inside WRFV3 [Creates subdirectory WRFV3/chem]

* Set the proper environment variables
    ```
    >> setenv EM_CORE  1
    >> setenv NMM_CORE 0
    >> setenv WRF_CHEM 1
    >> setenv WRF_KPP 0
    >> setenv YACC “/usr/bin/yacc -d”
    >> setenv FLEX_LIB_DIR /usr/lib64
    ```

* Load the proper modules:
    ```
    1) ncarenv/1.3   2) intel/18.0.5   3) ncarcompilers/0.5.0   4) mpt/2.19
    5) netcdf/4.6.3   6) xxdiff/4.0.1   7) mkl/2018.0.5   8) nco/4.7.9   9) ncl/6.6.2
    ```

* Configure and Compile
    ```
    >> ./configure
        [Option 24 (intel, dmpar, sgi mpt)]
    >> ./compile  em_real  >&  compile.log
         [Look for executables for successful build]
    ```

### Build WRFDA 
[See WRFDA documentation for assistance](https://www2.mmm.ucar.edu/wrf/users/wrfda/)

### Build WPS 
	[See WRF/WPS documentation for assistance](https://www2.mmm.ucar.edu/wrf/users/)

### WPS_GEOG (WPS Static dataset)
    * Link from “wrfhelp” on Cheyenne to location where all of the codes are built.  
    ```
    >> ln  -s  /glade/u/home/wrfhelp/WPS_GEOG/  GEOG_DATA
    ```
        [Tutorial script by default expects directory name “GEOG_DATA”, but can change this in the script if you want.]

### Build DART/wrf_chem
** Make sure MKL libraries are loaded [module load mkl]

    * Set up build environment (NCAR Cheyenne example)
    ```
    >> cd $DART_DIR/build_templates
    >> cp  mkmf.template.intel.linux  mkmf.template
    ```

    * Build the code
    ```
    >> cd $DART_DIR/models/wrf_chem/work
    >> ./quickbuild.csh  >& build.log &
    ```

    * Build the observation converters
    ```
    >> cd $DART_DIR/observations/obs_converters
    >> ./buildall.csh  >&  build.log &
    ```

    * Build WRF-Chem utilities
    ```
    >> cd  $DART_DIR/models/wrf_chem/run_scripts/
    >> ./buildall.csh  >&  build.log &
    ```
