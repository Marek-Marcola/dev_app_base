lua
===

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-lua
    : ${V:=x.y}

    [[ "$V" == "5.5" ]] && V=5.5.z
    [[ "$V" == "5.4" ]] && V=5.4.z

    PROCS=(lua)
    INFO="Lua (5.5 5.4)"
