suricata
========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-suricata
    : ${V:="x.y"}

    [[ "$V" == "8.0" ]] && V="8.0.z"

    PROCS=(suricata)
    INFO="suricata (8.0)"
