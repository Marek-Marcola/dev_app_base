haproxy
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-haproxy
    : ${V:=x.y}

    [[ "$V" == "3.5" ]] && V=3.5.z
    [[ "$V" == "3.4" ]] && V=3.4.z

    PROCS=(haproxy)
    INFO="haproxy (3.5 3.4)"
