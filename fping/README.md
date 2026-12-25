fping
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-fping
    : ${V:=x}

    [[ "$V" == "5" ]] && V=5.y

    PROCS=(fping)
    INFO="fping (5)"
