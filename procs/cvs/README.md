cvs
===

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-cvs
    : ${V:=x.y}

    [[ "$V" == "1.12" ]] && V=1.12.z
    [[ "$V" == "1.11" ]] && V=1.11.z

    PROCS=(cvs)
    INFO="CVS (1.12 1.11)"
