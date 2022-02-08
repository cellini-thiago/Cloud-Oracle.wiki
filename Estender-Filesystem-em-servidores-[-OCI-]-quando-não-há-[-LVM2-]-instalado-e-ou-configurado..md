* **PROCEDIMENTO PARA ESTENDER UM FILESYSTEM EM SERVIDORES [ OCI ] , QUANDO NÃO HÁ [ LVM2 ] INSTALADO/CONFIGURADO.**

##### 1. SOLICITAR O(s) DISCO(s) PARA CLOUD RESOURCES, APÓS O(s) DISCO(s) SER(em) APRESENTADO(s) NO SERVIDOR, SEGUIR PASSOS ABAIXO:
##### 2. PROCEDER COM OS COMANDOS ABAIXO PARA [ RESCAN ] E [ EXPANSÃO ] DO DISCO:
<pre><code>-bash-4.2# dd iflag=direct if=/dev/oracleoci/oraclevdc of=/dev/null count=1
1+0 records in
1+0 records out
512 bytes (512 B) copied, 0.000739324 s, 693 kB/s
-bash-4.2# echo "1" | tee /sys/class/block/`readlink /dev/oracleoci/oraclevdc | cut -d'/' -f 2`/device/rescan</code></pre>

##### 3. VERIFICAR O FILESYSTEM A SER ESTENDIDO:
<pre><code>-bash-4.2# df -hTP /u02/trails
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/sdb1      ext4  1.4T  1.3T   96G  93% /u02/trails</code></pre>

##### 4. VERIFICAR SE O(s) DISCO(s) FORAM ALOCADOS OU SE O DEVICE FOI ESTENDIDO:
<pre><code>-bash-4.2# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sdb      8:16   0    6T  0 disk
└─sdb1   8:17   0  1.4T  0 part /u02/trails</code></pre>
* VISTO QUE O DEVICE **[ SDB ]** FOI ESTENDIDO PARA MAIS **[ 4.6TB ]**, TOTALIZANDO O MESMO EM **[ 6TB ]**.

##### 5. DESMONTAR O FILESYSTEM A SER ESTENDIDO, EM NOSSO EXEMPLO O FILESYSTEM SERÁ O [ /u02/trails ]:
<pre><code>-bash-4.2# umount /u02/trails</code></pre>

##### 6. SEGUIR PASSOS ABAIXO PARA ESTENDER O DEVICE [ SDB1 ]:
<pre><code>-bash-4.2# parted /dev/sdb
GNU Parted 3.1
Using /dev/sdb
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) print
Model: ORACLE BlockVolume (scsi)
Disk /dev/sdb: 6597GB
Sector size (logical/physical): 512B/4096B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system  Name  Flags
 1      1049kB  1542GB  1542GB  ext4         OGG

(parted) unit s
(parted) print
Model: ORACLE BlockVolume (scsi)
Disk /dev/sdb: 12884901888s
Sector size (logical/physical): 512B/4096B
Partition Table: gpt
Disk Flags:

Number  Start  End          Size         File system  Name  Flags
 1      2048s  3011508223s  3011506176s  ext4         OGG

(parted) rm 1
(parted) mkpart
Partition name?  []? OGG
File system type?  [ext2]? ext4
Start? 2048s
End? 100%

(parted) print
Model: ORACLE BlockVolume (scsi)
Disk /dev/sdb: 12884901888s
Sector size (logical/physical): 512B/4096B
Partition Table: gpt
Disk Flags:

Number  Start  End           Size          File system  Name  Flags
 1      2048s  12884899839s  12884897792s  ext4         OGG

(parted) quit</code></pre>

##### 7. VALIDAR SE O DEVICE [ SDB1 ] FOI ESTENDIDO:
<pre><code>-bash-4.2# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sdb      8:16   0    6T  0 disk
└─sdb1   8:17   0    6T  0 part /u02/trails</code></pre>
* DEVICE **[ SDB1 ]** ESTENDIDO COM ÊXITO.

##### 8. EXECUTAR [ resize2fs ] NO DEVICE PARTICIONADO - [ /dev/sdb1 ]:
<pre><code>-bash-4.2# resize2fs /dev/sdb1
resize2fs 1.45.4 (23-Sep-2019)
Filesystem at /dev/sdb1 is mounted on /u02/trails; on-line resizing required
old_desc_blocks = 90, new_desc_blocks = 384
The filesystem on /dev/sdb1 is now 1610612224 (4k) blocks long.</code></pre>

##### 9. MONTAR O FILESYSTEM [ /u02/trails ]:
<pre><code>-bash-4.2# mount /u02/trails</code></pre>

##### 10. VALIDAR SE O FILESYSTEM [ /u02/trails ] FOI ESTENDIDO:
<pre><code>-bash-4.2# df -hTP /u02/trails
/dev/sdb1      ext4      6.0T  1.3T  4.5T  22% /u02/trails</code></pre>
* **FILESYSTEM ESTENDIDO PARA 6TB.**

> SEGUE ABAIXO LINKS PARA MAIORES DUVIDAS:

**After the volume is provisioned, you need to run the following rescan commands.**
* [https://docs.cloud.oracle.com/Content/Block/Tasks/rescanningdisk.htm](https://docs.cloud.oracle.com/Content/Block/Tasks/rescanningdisk.htm)

**After you've run the volume rescan commands, you need to extend the partition for the volume resize to take effect.**
* [https://docs.oracle.com/pt-br/iaas/Content/Block/Tasks/extendingblockpartition.htm](https://docs.oracle.com/pt-br/iaas/Content/Block/Tasks/extendingblockpartition.htm)

##### Done!