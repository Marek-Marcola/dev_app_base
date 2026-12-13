git
===

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-git
    : ${V:=x.y}

    [[ "$V" == "2.56" ]] && V=2.56.z

    PROCS=(git)
    INFO="Git (2.56)"
