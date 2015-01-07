Use Valgrind:

``valgrind --tool=callgrind --dump-instr=yes --trace-jump=yes --dsymutil=yes [executable name]``

which will output a file called ``callgrind.out.*``  which can be opened with

``qcachegrind callgrind.out.*`` (os/x)

``kcachegrind callgrind.out.*`` (Linux, I think)