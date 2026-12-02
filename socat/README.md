socat
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-socat
    : ${V:=x.y}

    [[ "$V" == "1.8" ]] && V=1.8.z

    PROCS=(socat)
    INFO="Socat (1.8)"
