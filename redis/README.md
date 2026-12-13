redis
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-redis
    : ${V:=x}

    [[ "$V" == "8" ]] && V=8.y.z

    PROCS=(redis)
    INFO="Redis (8)"
