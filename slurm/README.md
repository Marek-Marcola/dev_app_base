slurm
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-slurm
    : ${V:=x.y}

    [[ "$V" == "26.11" ]] && V=26.11.z
    [[ "$V" == "26.05" ]] && V=26.05.z

    : ${V_MUNGE=x.y.z}
    : ${V_LIBJWT=x.y.z}
    : ${V_HDF5=x.y.z}

    PROCS=(slurm)
    INFO="Slurm (26.11 26.05)"
