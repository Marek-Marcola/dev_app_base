git
===

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-git
    : ${V:=x}

    [[ "$V" == "2" ]] && V=2.y.z

    PROCS=(git)
    INFO="git (2)"
