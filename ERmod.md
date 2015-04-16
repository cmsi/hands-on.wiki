

## インストール
```
mpif90 -DHAVE_CONFIG_H -I.    -DVMDPLUGINS -DFFTW -g -autodouble -Dtrjctry -O -c -o ermod-mpiproc.o `test -f 'mpiproc.F90' || echo './'`mpiproc.F90
mpiproc.F90(82): error #6645: The name of the module procedure conflicts with a name in the encompassing scoping unit.   [MPI_INFO]
  subroutine mpi_info                                              ! MPI
-------------^
mpiproc.F90(62): error #6406: Conflicting attributes or multiple declaration of name.   [MPI_INFO]
       call mpi_info
------------^
compilation aborted for mpiproc.F90 (code 1)
```
