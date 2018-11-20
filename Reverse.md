# Pure Luck !

Je commence par faire un `file`
pure-luck.out: ELF 32-bit LSB executable, Intel 80386, version 1 (GNU/Linux), statically linked, no section header
Je regarde sa conception avec `binwalk` et je constate qu'il est packé avec UPX.

Je le depack avec `upx -d`
en refaisant un `binwalk` je vois beaucoup plus de data.

Je le lance avec radare2
`r2 pureluck.out`

aaa

pdf


* 0x080488f7      c645dc66       mov byte [local_24h], 0x66  ; 'f' ; 102
* 0x080488fb      c645dd6c       mov byte [local_23h], 0x6c  ; 'l' ; 108
* 0x080488ff      c645de61       mov byte [local_22h], 0x61  ; 'a' ; 97
* 0x08048903      c645df67       mov byte [local_21h], 0x67  ; 'g' ; 103
* 0x08048907      c645e07b       mov byte [local_20h], 0x7b  ; '{' ; 123
* 0x0804890b      c645e155       mov byte [local_1fh], 0x55  ; 'U' ; 85
* 0x0804890f      c645e250       mov byte [local_1eh], 0x50  ; 'P' ; 80
* 0x08048913      c645e358       mov byte [local_1dh], 0x58  ; 'X' ; 88
* 0x08048917      c645e45f       mov byte [local_1ch], 0x5f  ; '_' ; 95
* 0x0804891b      c645e569       mov byte [local_1bh], 0x69  ; 'i' ; 105
* 0x0804891f      c645e673       mov byte [local_1ah], 0x73  ; 's' ; 115
* 0x08048923      c645e75f       mov byte [local_19h], 0x5f  ; '_' ; 95
* 0x08048927      c645e873       mov byte [local_18h], 0x73  ; 's' ; 115
* 0x0804892b      c645e96f       mov byte [local_17h], 0x6f  ; 'o' ; 111
* 0x0804892f      c645ea5f       mov byte [local_16h], 0x5f  ; '_' ; 95
* 0x08048933      c645eb65       mov byte [local_15h], 0x65  ; 'e' ; 101
* 0x08048937      c645ec61       mov byte [local_14h], 0x61  ; 'a' ; 97
* 0x0804893b      c645ed61       mov byte [local_13h], 0x61  ; 'a' ; 97
* 0x0804893f      c645ee61       mov byte [local_12h], 0x61  ; 'a' ; 97
* 0x08048943      c645ef61       mov byte [local_11h], 0x61  ; 'a' ; 97
* 0x08048947      c645f073       mov byte [local_10h], 0x73  ; 's' ; 115
* 0x0804894b      c645f179       mov byte [local_fh], 0x79   ; 'y' ; 121
* 0x0804894f      c645f279       mov byte [local_eh], 0x79   ; 'y' ; 121
* 0x08048953      c645f37d       mov byte [local_dh], 0x7d   ; '}' ; 125


a = [102, 108, 97, 103, 123, 85, 80, 88, 95, 105, 115, 95, 115, 111, 95, 101, 97, 97, 97, 97, 115, 121, 121, 125]
print("".join(map(chr, a)))
flag{UPX_is_so_eaaaasyy}