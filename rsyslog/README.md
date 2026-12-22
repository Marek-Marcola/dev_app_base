rsyslog
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-rsyslog
    : ${V:=x.y}

    [[ "$V" = "8.26" ]] && V="8.26zz.z"

    : ${V_LIBESTR:=x.y.z}
    : ${V_LIBFASTJSON:=x.y.z}
    : ${V_LIBLOGNORM:=x.y.z}

    PROCS=(rsyslog)
    INFO="rsyslog (8.26)"
