Installation _should_ be relatively simple. The only things you need to change in the Makefile are:

1. The location of your binary directory (the bindir variable)
2. Your usual linear algebra subroutines. Add these to the LINAL variables. The coupling.f90 file just needs access to matrix multiplication routines. 

Then, just type 'make' in the src subdirectory and you're good to go.