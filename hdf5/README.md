hdf5
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-hdf5
    : ${V:=x.y}

    [[ "$V" == "2.3"  ]] && V=2.3.z
    [[ "$V" == "2.2"  ]] && V=2.2.z
    [[ "$V" == "1.14" ]] && V=1.14.z

    PROCS=(hdf5)
    INFO="HDF5 (2.3 2.2 1.14)"
