```asm
; LIKE GREEN GRAPES ALSO HAS 47 
_G:
    mov byte [_os_temp_charin], 0x47
    mov al, 0x47
    call disincluded_endl_printf
    call append
    ret
```
