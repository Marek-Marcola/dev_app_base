dante
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-dante
    : ${V:=x.y}

    [[ "$V" == "1.4" ]] && V=1.4.z

    PROCS=(dante)
    INFO="dante (1.4)"
