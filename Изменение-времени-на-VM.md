Host - W10
guest - W7

1 на Host открываем терминал "Win+C";

2 переходим в каталог установки VB (cd C:\Program Files\Oracle\VirtualBox);

3 вводим команду 
_VBoxManage.exe setextradata "VM name" "VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled" 1_

где "VM name" имя виртуальной машины

4 перезагрузить  guest 
