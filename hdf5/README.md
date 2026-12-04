hdf5
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-hdf5
    : ${V:=x.y}

    [[ "$V" == "1.14" ]] && V=1.14.z

    PROCS=(hdf5)
    INFO="HDF5 (1.14)"
