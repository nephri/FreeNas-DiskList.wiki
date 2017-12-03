    disklist.pl [-i:<class> <entity>] [-fs:<fstype>] [-disk:<disktype>] [-multi[:<multitype>]] [-o:<otype>] [-c:<columns>] [-all] [-long] [-short] [-h]
    
       List informations of detected disks from a single command by grabbing and merging theses informations from multiples standard FreeBSD tools:
                > geom disk list`
                > gmultipath status
                > zpool status
                > glabel status
                > sas2ircu list
                     > sas2ircu # display
                > sas3ircu list
                     > sas3ircu # display
                > nvmecontrol devlist
    
       This program comes with ABSOLUTELY NO WARRANTY.
       This is free software, and you are welcome to redistribute it under certain conditions (cf. GNU Lesser General Public Licence v3)
    
       Arguments are followings:
    
       -i:<class> <entity>
              Filter devices/partitions that matches the specified <entity> on the corresponding <class>
              Classes are:
                 dev       : Filter on a device name             (exemple: -i:dev ada0)
                 zpool     : Filter on a ZFS pool name           (exemple: -i:zpool tank)
                 part      : Filter on a partition name          (exemple: -i:part ada0p1)
                 gptid     : Filter on a glabel name             (exemple: -i:gptid gptid/fe38f700-829a-11e7-810a-00074304a2f0)
                 serial    : Filter on a Disk Serial number      (exemple: -i:serial YFJ4G2BD)
                 multipath : Filter on a SAS multipath disk name (exemple: -i:multipath multipath/disk1)
    
       -fs:<fstype>
              Filter devices/partitions that have a partition that match the specified file system type
              FileSystem types are:
                 none      : The disk must not be used inside a ZFS pool.   (exemple: -fs:none)
                 zfs       : The disk must     be used inside a ZFS pool.   (exemple: -fs:zfs)
    
       -disk:<disktype>
              Filter devices/partitions that match the specified disk type
              Disk types are:
                 sdd       : Solid State Drive       (exemple: -disk:ssd)
                 hdd       : Spindle Drive           (exemple: -disk:hdd)
                 nvme      : NVME Solid State Drive  (exemple: -disk:nvme)
                 unknown   : Untyped Drive           (exemple: -disk:unknown)
    
       -multi[:<mode>]
              Filter devices/partitions that use SAS multipath and optionaly match the multipath mode (ACTIVE or PASSIVE)
              Multipath modes are:
                 none      : The disk device must not use SAS multipath                           (exemple: -multi:none)
                 active    : The disk device must     use SAS multipath and be the ACTIVE  device (exemple: -multi:active)
                 passive   : The disk device must     use SAS multipath and be the PASSIVE device (exemple: -multi:passive)
    
              If no Multipath mode is specified, the disk device must use SAS multipath, whatever the mode of the device.
    
       -o:<otype>
              Output format to use for reporting devices.
              Output formats are:
                 col       : Each devices are reported in a dedicated row.  Informations are padded with whitespace into columns and columns are separated by 2 whitespaces.
                 csv       : Each devices are reported in a dedicated row.  Columns are separated by a semi-colon accordingly to CSV format without any padding.
                 list      : Each devices are reported in   multiples rows. Each informations are dedicated on a row using the format "property: value".
    
             If ommited, this command consider -o:col
    
       -c:<columns>
              Specify a serie of columns to report represented by <columns>. Each columns have a symbol identifier.
              The appearence order of a symbol identifier determine the appearance order of the column in the report output.
              Columns identifiers are:
                 p         : Partition name                 (exemple: ada0p1)
                 l         : Partition label (gptid).       (exemple: gptid/fe38f700-829a-11e7-810a-00074304a2f0)
                 z         : ZFS pool name                  (exemple: tank)
    
                 d         : device code                    (exemple: ada0)
                 t         : device sectorsize in Bytes     (exemple: 512)
    
                 D         : Disk Description               (exemple: HITACHI HUS72302CLAR2000)
                 U         : Disk size in Gb                (exemple: 2000)
                 T         : Disk type                      (exemple: SSD)
                 S         : Disk Serial Number             (exemple: YFJ4G2BD)
                 R         : Disk Rotational Rate           (exemple: 7200)
    
                 e         : Controller/Enclosure location  (exemple: SAS3008(0):1#6)

                 m         : SAS Multipath device           (exemple: multipath/disk1)
                 o         : SAS Multipath device mode      (exemple: ACTIVE or PASSIVE)
    
        -all
              Reports all columns. It's equivalent to -c:plzdtDUTSRemo
    
        -long
              Reports with most of columns (but omit fews). It's equivalent to -c:pzdDUSR
              It's the default layout of columns if the user didn't specify it.
    
        -short
              Reports with a base of columns. It's equivalent to -c:pzdDU
    
        -h
              Print this help.
