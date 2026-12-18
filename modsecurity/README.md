modsecurity
===========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-modsecurity
    : ${V:=x.y}

    [[ "$V" == "3.0" ]] && V=3.0.z

    : ${V_LIBINJECTION:=x.y.z}

    PROCS=(modsecurity)
    INFO="modsecurity (3.0)"
