``disklist.pl [-i:<class> <entity>]* [-fs:<fstype>]* [-disk:<disktype>]* [-multi[:<multitype>] [-o:<otype>] [-c:<columns>]* [-all] [-long] [-short] [-smartctl] [-h]``
   ``version 1.1``

   ``List informations of detected disks from a single command by grabbing and merging theses informations from multiples standard FreeBSD tools:``
            ``> geom disk list``
            ``> gpart list``
            ``> gmultipath list``
            ``> zpool status``
            ``> sas2ircu list``
                 ``> sas2ircu # display``
            ``> sas3ircu list``
                 ``> sas3ircu # display``
            ``> smartctl -A <device>``

   ``This program comes with ABSOLUTELY NO WARRANTY.``
   ``This is free software, and you are welcome to redistribute it under certain conditions (cf. GNU Lesser General Public Licence v3)``

   ``Arguments are followings:``

   ``-i:<class> <entity>``
          ``Filter devices/partitions that matches the specified <entity> on the corresponding <class>``
          ``Classes are:``
             ``dev       : Filter on a device name             (exemple: -i:dev ada0)``
             ``zpool     : Filter on a ZFS pool name           (exemple: -i:zpool tank)``
             ``part      : Filter on a partition name          (exemple: -i:part ada0p1)``
             ``gptid     : Filter on a glabel name             (exemple: -i:gptid gptid/fe38f700-829a-11e7-810a-00074304a2f0)``
             ``serial    : Filter on a Disk Serial number      (exemple: -i:serial YFJ4G2BD)``
             ``multipath : Filter on a SAS multipath disk name (exemple: -i:multipath multipath/disk1)``
             ``enclosure : Filter on a SAS enclosure location  (exemple: -i:enclosure 1#6), you can specify <enclosure> or <enclosure>#<slot>``

          ``This argument can be set multiples times for specifying multiples filters.``

          ``Be careful, evaluation are done with this logical form :``
                     ``( device_predicate1 OR device_predicate2 OR ... ) AND ( partition_predicate1 OR partition_predicate2 .... )``

                      ``devices    predicates are : dev, multipath, serial, enclosure``
                      ``partitions predicates are : zpool, part, gptid``

   ``-fs:<fstype>``
          ``Filter devices/partitions that have a partition that match the specified file system type``
          ``FileSystem types are:``
             ``none      : The disk must not be partitioned.                                 (exemple: -fs:none)``
             ``all       : Accept any               partition type and disk not partitioned. (exemple: -fs:all)``
             ``any       : Accept any               partition type.                          (exemple: -fs:any)``
             ``zfs       : Accept only freebsd-zfs  partition type.                          (exemple: -fs:zfs)``
             ``swap      : Accept only freebsd-swap partition type.                          (exemple: -fs:swap)``
             ``boot      : Accept only bios-boot    partition type.                          (exemple: -fs:boot)``
             ``unknown   : Accept only unknown      partition type.                          (exemple: -fs:unknown)``

          ``This argument can be set multiples times for specifying a list of fs type``
          ``By default this command use theses options : -fs:zfs -fs:none``

   ``-disk:<disktype>``
          ``Filter devices/partitions that match the specified disk type``
          ``Disk types are:``
             ``sdd       : Solid State Drive       (exemple: -disk:ssd)``
             ``hdd       : Spindle Drive           (exemple: -disk:hdd)``
             ``nvme      : NVME Solid State Drive  (exemple: -disk:nvme)``
             ``nvram     : NVRAM Drive             (exemple: -disk:nvram)``
             ``unknown   : Untyped Drive           (exemple: -disk:unknown)``

          ``This argument can be set multiples times for specifying a list of disk type``

   ``-multi[:<mode>]``
          ``Filter devices/partitions that use SAS multipath and optionaly match the multipath mode (ACTIVE or PASSIVE)``
          ``Multipath modes are:``
             ``none      : The disk device must not use SAS multipath                           (exemple: -multi:none)``
             ``active    : The disk device must     use SAS multipath and be the ACTIVE  device (exemple: -multi:active)``
             ``passive   : The disk device must     use SAS multipath and be the PASSIVE device (exemple: -multi:passive)``

          ``If no Multipath mode is specified, the disk device must use SAS multipath, whatever the mode of the device.``

   ``-o:<otype>``
          ``Output format to use for reporting devices.``
          ``Output formats are:``
             ``col       : Each devices are reported in a dedicated row.  Informations are padded with whitespace into columns and columns are separated by 2 whitespaces.``
             ``csv       : Each devices are reported in a dedicated row.  Columns are separated by a semi-colon accordingly to CSV format without any padding.``
             ``list      : Each devices are reported in   multiples rows. Each informations are dedicated on a row using the format "property: value".``

         ``If ommited, this command consider -o:col``

   ``-c:<columns>``
          ``Specify a serie of columns to report represented by <columns>. Each columns have a symbol identifier.``
          ``The appearence order of a symbol identifier determine the appearance order of the column in the report output.``
          ``Columns identifiers are:``
             ``p         : Partition name                 (exemple: ada0p1)``
             ``P         : Partition type.                (exemple: freebsd-zfs)``
             ``l         : Partition label (gptid).       (exemple: gptid/fe38f700-829a-11e7-810a-00074304a2f0)``
             ``z         : ZFS pool name                  (exemple: tank)``
             ``Z         : Partition location on the pool (exemple: tank/mirror-0)``

             ``d         : device code                    (exemple: ada0)``
             ``t         : device sectorsize in Bytes     (exemple: 512)``

             ``D         : Disk Description               (exemple: HITACHI HUS72302CLAR2000)``
             ``U         : Disk size in Gb                (exemple: 2000)``
             ``T         : Disk type                      (exemple: SSD)``
             ``S         : Disk Serial Number             (exemple: YFJ4G2BD)``
             ``R         : Disk Rotational Rate           (exemple: 7200)``
             ``H         : Disk Temperature (smartctl)    (exemple: 43°)``

             ``e         : Controller/Enclosure location  (exemple: SAS3008(0):1#6)``

             ``m         : SAS Multipath device           (exemple: multipath/disk1)``
             ``o         : SAS Multipath device mode      (exemple: ACTIVE or PASSIVE)``
             ``s         : SAS Multipath state            (exemple: OPTIMAL)``

          ``Columns using "smartctl" will be reported only if the -smartctl switch is used.``

          ``You can use -short, -long or -all switches in addition for setting a columns profil + specified columns.``
          ``In this case, the column order is the columns from the profil and after specified columns.``
          ``If a column identifier appear more than one time, the column will be reported the same number of time.``

    ``-all``
          ``Reports all columns. It's equivalent to -c:pPlzZdtDUTSRHemos``
          ``Can be used in conjunction than -c: switch to add some columns to the -all profile.``

    ``-long``
          ``Reports with most of columns (but omit fews). It's equivalent to -c:plzdDUTSRH``
          ``It's the default layout of columns if the user didn't specify it.``
          ``Can be used in conjunction than -c: switch to add some columns to the -long profile.``

    ``-short``
          ``Reports with a base of columns. It's equivalent to -c:pzdDUT``
          ``Can be used in conjunction than -c: switch to add some columns to the -long profile.``

    ``-smartctl``
          ``Allow the use of "smartctl" commands for providing some disk informations``
          ``Without this switch used, columns that need smartctl will be missing on output``
    ``-h``
          ``Print this help.``
