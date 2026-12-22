libestr
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-libestr
    : ${V:=x.y}

    [[ "$V" = "0.1" ]] && V="0.1.z"

    PROCS=(libestr)
    INFO="libestr (0.1)"
