liblognorm
==========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-liblognorm
    : ${V:=x.y}

    [[ "$V" = "2.1" ]] && V="2.1.z"

    : ${V_LIBESTR:=x.y.z}
    : ${V_LIBFASTJSON:=x.y.z}

    PROCS=(liblognorm)
    INFO="liblognorm (2.1)"
