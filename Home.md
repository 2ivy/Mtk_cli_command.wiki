####本文列举的当前会遇到的所有cli命令（截止到2017-09-22），后续有更新请提示我，我会更新
---

####准备工作
---
使用 `su` 或者`su7411`命令开启权限(千万不能重复使用，会导致无法开启su权限)，然后输入`cli`进入cli命令界面，再次输入`b.scm 0 mtkcli`获取最高权限。
出现如下的提示说明你权限获取正确了~

    DTV>b.scm 0 mtkcli
    Set system cli mode : 0

####根目录页
|命令|简要解释|
|:------:|:--------------------:|
|[cd](#1-1)                     |Change current directory
|do:                     |Repeat command
|alias(a):               |Add/Show current alias
|ls:                     |Recursive list all commands
|read(r):                |Memory read(word)
|write(w):               |Memory write(word)
|customer(cust):         |Get customer name
|basic_(b):              |basic command
|linuxmode(l):           |Turn on/off linux mode
|mtktool(0):             |mtktool command
|osd:                    |Osd driver
|pmx:                   |pmx command
|sif:                    |Sif command
|pwm:                    |Pwm command
|eeprom:                 |Eeprom command
|nim:                    |Nim command
|ir:                     |Ir command
|rtc(rtc):               |RTC commands
|aud:                    |Aud command
|nptv(n):                |Nptv command
|vdp:                    |Video plane command
|prescale:               |Prescale cmd
|fbm:                    |Frame buffer manager command
|dbs:                    |Dbs command
|tcon:                   |Tcon command
|ptp:                    |PTP control command
|dmx(d):                 |Demux commands
|memtest:                |Memory test
|cec:                    |HDMI CEC test
|cbus:                   |HDMI CBUS test
|pdwnc(pdwnc):           |PDWNC commands
|gpio:                   |Gpio interface
|tve:                    |Tve command
|timeprofile:            |timeprofile test
|bim:                    |BIM module test
|pcmcia(p):              |Pcmcia command
|gfx:                    |Gfx command

<span id="1-1">####cd</span>