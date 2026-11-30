httpd
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-httpd
    : ${V:=x.y}

    [[ "$V" == "2.4" ]] && V=2.4.z

    PROCS=(httpd)

    VER_APR=x.y.z
    VER_APR_UTIL=x.y.z
    VER_MOD_FCGID=x.y.z
