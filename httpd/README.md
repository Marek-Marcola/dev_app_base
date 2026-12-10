httpd
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-httpd
    : ${V:=x.y}

    [[ "$V" == "2.4" ]] && V=2.4.z

    PROCS=(httpd)

    V_APR=x.y.z
    V_APR_UTIL=x.y.z
    V_MOD_FCGID=x.y.z
