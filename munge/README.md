munge
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-munge
    : ${V:=x.y}

    [[ "$V" == "0.5" ]] && V=0.5.z

    PROCS=(munge)
    INFO="Munge (0.5)"
