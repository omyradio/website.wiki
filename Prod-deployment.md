# Deploy of static parts (website)

Just commit/push. Done. Since it's served from github no further needs to be done


# Deploy of liquidsoap script (radio)

Commit/push. Then

as liquidsoap:

`liquidsoap@v2202104145776149557:~$ cd liquidsoap-daemon/script/`
`liquidsoap@v2202104145776149557:~/liquidsoap-daemon/script$ git pull`

after as root:

`root@v2202104145776149557:~# systemctl restart radio_withpw-liquidsoap.service`