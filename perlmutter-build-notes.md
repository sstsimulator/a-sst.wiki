# SST on Perlmutter

For whatever reason, the `module` command only exists inside of a `bash` shell...
See [^1] for more info on configuring the Cray MPICH compilers properly.

```
export CRAY_ACCEL_TARGET=nvidia80
export MPICH_GPU_SUPPORT_ENABLED=1
module load cudatoolkit

# SST Core
tar -xzvf sstcore-12.1.0.tar.gz
cd sstcore-12.1.0
mkdir build
cd build
../configure --prefix=$HOME/install CC=`which cc` CXX=`which CC` MPICC=`which cc` MPICXX=`which CC`
make && make install
<configure path>
sst-test-core

# SST Elements
tar -xzvf sstelements-12.1.0.tar.gz 
cd sst-elements-library-12.1.0/
mkdir build
cd build
../configure --prefix=/global/homes/j/jmlapre/install CC=`which cc` CXX=`which CC` MPICC=`which cc` MPICXX=`which CC`
make && make install
sst-test-elements
```

[^1]: See https://docs.nersc.gov/development/programming-models/mpi/cray-mpich/
