libjwt
======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-libjwt
    : ${V:=x}

    [[ "$V" == "3" ]] && V=3.y.z
    [[ "$V" == "2" ]] && V=2.y.z
    [[ "$V" == "1" ]] && V=1.y.z

    PROCS=(libjwt)
    INFO="Libjwt (3 2 1)"
