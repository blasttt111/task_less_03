1. Добавил 2 дополнительных диска для VirtualBox по 5Gb
2. На каждом диске создал по 2 раздела по 2.5 Gb (`sudo fdisk /dev/sdb` `sudo fdisk /dev/sdc`)

<img width="1101" height="794" alt="image" src="https://github.com/user-attachments/assets/9d78094d-9bbe-4c7e-8dd6-d8adb9d13b98" />

3. Собираем из /dev/sdb1 и /dev/sdc2 volume group с названием tms-vg
  - (`sudo pvcreate /dev/sdb1`) и то же самое для sdc2
  - создаем VG (`sudo vgcreate tms-vg /dev/sdb1 /dev/sdc2`)
  
4. Создаем 2 logical volume data и bkp по 2Gb

  - (`sudo lvcreate -n data -L2G tms-vg`) , (`sudo lvcreate -n bkp -L2G tms-vg`)
  
  <img width="921" height="613" alt="image" src="https://github.com/user-attachments/assets/dff5b967-4ef8-43b7-abd6-57f157252607" />
 
  - создаем директории /opt/data и /opt/backups
  - устанавливаем утилиту xfsprogs
  - начинаем монтировать LV data в xfs (`sudo mkfs.xfs /dev/tms-vg/data`), далее (`sudo mount /dev/tms-vg/data /opt/data`)
  - монтируем LV bkp в ext4 (`sudo mkfs.ext4 /dev/tms-vg/bkp`), далее (`sudo mount /dev/tms-vg/bkp /opt/backups`)
  <img width="861" height="242" alt="image" src="https://github.com/user-attachments/assets/7d5c2e02-be5d-481d-a363-412c68f3b9f5" />

5. Для увеличение volume group tms-vg при помощи sdb2 используем (`sudo vgextend tms-vg /dev/sdb2`)
  - перед этим добавим sdb2 в PV (`sudo pvcreate /dev/sdb2`)

6. Для расширения LV data на весь новый свободный объем используем (`sudo lvextend -l 100%FREE dev/tms-vg/data`)
  - для увеличения ФС на разделе используем (`sudo xfs_growfs /dev/mapper/tms--vg-data`)
  <img width="878" height="726" alt="image" src="https://github.com/user-attachments/assets/88452022-2c09-415c-a1ea-912f5884ebee" />

7. Теперь работаем с оставшимся разделом /dev/sdc1
  - (`sudo pvcreate /dev/sdc1`)
  - (`sudo vgcreate reserved /dev/sdc1`)
8. Создаем произвольную LV размером со всю VG
  - (`sudo lvcreate -n example -l 100%FREE reserved`)
  <img width="681" height="417" alt="image" src="https://github.com/user-attachments/assets/567bfa86-e514-4271-9741-3082ed7f5d14" />

9. Монтируем полученный logical volume в /opt/tests 
  - (`sudo mkfs.ext4 /dev/reserved/example`)
  - (`sudo mount /dev/reserved/example /opt/tests`)
  <img width="916" height="574" alt="image" src="https://github.com/user-attachments/assets/ea23b603-9f25-4cd0-b158-99454454802c" />

10. Создаем в /opt/tests два файла file1.txt и file2.txt
11. Теперь отмонтируем logical volume из /opt/tests
  - (`sudo umount /dev/reserved/example`)
  - после перехода в директорию /opt/tests видим что файлы пропали
12. Создаем в этой директории файл bigdata.txt и монтируем logical volume обратно
  - (`sudo mount /dev/reserved/example /opt/tests`)
  - после перехода в /opt/tests видим что файл bigdata.txt пропал, но вернулись файлы file1 и file2
<img width="685" height="557" alt="image" src="https://github.com/user-attachments/assets/9be4428b-db82-438d-897f-b351ff42b64c" />
