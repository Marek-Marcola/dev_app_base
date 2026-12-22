libfastjson
===========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-libfastjson
    : ${V:=x.y}

    [[ "$V" = "1.26" ]] && V="1.26zz.z"

    PROCS=(libfastjson)
    INFO="libfastjson (1.26)"
