**Действия на server1**

Выключить машину:

`virsh shutdown vm1`

Сделать дамп конфигурации машины:

`virsh dumpxml vm1 > ~/vm1.xml`


Скопировать данные на другой хост

**Действия на server2**

Импортировать конфиг:

`virsh define /path/to/folder/vm1.xml`

Запустить виртуалную машину:

`virsh start vm1`

**Удаление виртуальной машины KVM**

`virsh undefine vm1`

Удалить диск:

`virsh vol-delete --pool default vm1`

Убедиться, что файл образа так же удален:

`rm /var/lib/libvirt/images/vm1.qcow2`
