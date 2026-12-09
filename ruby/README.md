ruby
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-ruby
    : ${V:=x.y}
    : ${D:=/opt/local}

    [[ "$V" == "4.0" ]] && V=4.0.z
    [[ "$V" == "3.4" ]] && V=3.4.z
    [[ "$V" == "3.3" ]] && V=3.3.z
    [[ "$V" == "3.2" ]] && V=3.2.z

    PROCS=(ruby)
    INFO="Ruby (4.0 3.4 3.3 3.2)"
