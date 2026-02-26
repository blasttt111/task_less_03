выполнил настройку моста в VirtualBox

получил адрес машины 192.168.0.198

пинганул этот адрес в Powershell, выполнил команду sudo apt install openssh-server, запустил ssh сервер sudo systemctl start ssh

получил ошибку при подключении через SSH, выполнил команду sudo lsof -i -n -P | grep LISTEN и проверил что порт 22 имеет статус (LISTEN)

переустановил сервис ssh сервера и подключился к виртуальной машине из PowerShell смотри png0

sudo apt install -y tree
проверил путь до утилиты при помощи which tree, /usr/bin/tree
далее проверил ее установку при помощи ls -l /usr/bin/tree, получил -rwxr-xr-x 1 root root 85400 Oct 27 13:50 /usr/bin/tree

вывел корневое дерево каталогов при помощи tree -L 1 / 
смотри png1

перешел в домашнюю директорию при помощи cd /home/admin
создал директорию dvps-tasks а в ней linux_01 при помощи mkdir, создал файл nano text-00 и скопировал текст из задания

при помощи команды pwd выяснил в какой я директории
вывел содержимое директории при помощи ls, и еще попробовал tree -L 1 ~/dvps-tasks/linux_01
смотри png2

перешел в корень cd /, оттуда в домашний каталог cd /home/admin

перешел в /var/log и вывел содержимое при помощи ls -a

Начал переходить по всем перечисленным директориям
/tmp
/usr/share
/etc/ssh
/usr/bin
/home/admin
смотри png3
