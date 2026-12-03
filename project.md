| Máquina          | Nome       | IP         | Sistema e versão           | CPU | RAM | Discos(num: size)  |
| ---------------- | ---------- | ---------- | -------------------------- | --- | --- | ------------------ |
| rocky            | fred       | 10.10.10.3 | Rocky linux 9.8            | 2   | 2   | 1: 32              |
| openmediavault   | shaggy     | 10.10.10.4 | Debian linux 13.7          | 2   | 2   | 1: 32, 4:16        |
| windows          | velma      | 10.10.10.5 | Windows 11 Enterprise 24H2 | 2   | 8   | 1: 32              |
| desktop          | daphne     | 10.10.10.6 | Ubuntu 26.04.1 LTS         | 2   | 4   | 1: 32              |

Started by running the benchmarks and then installing chrony to sync every system to rocky(except windows cuz i cant get it to smart. 8GB windows 11 lmao).


UC1
reference raid0 and raid1 benchmarks were taken in a different day from raid5, raid6 and raid10. unusual values between the 2 sets may be due to that difference




UC2:

Healthy raid

scooby@shaggy:~$ date --iso-8601=seconds
sudo mdadm --detail /dev/md127
cat /proc/mdstat
2026-12-01T22:05:16+00:00
[sudo] password for scooby: 
/dev/md127:
           Version : 1.2
     Creation Time : Sat Nov 28 15:42:50 2026
        Raid Level : raid6
        Array Size : 33519616 (31.97 GiB 34.32 GB)
     Used Dev Size : 16759808 (15.98 GiB 17.16 GB)
      Raid Devices : 4
     Total Devices : 4
       Persistence : Superblock is persistent

     Intent Bitmap : Internal

       Update Time : Tue Dec  1 22:05:19 2026
             State : active 
    Active Devices : 4
   Working Devices : 4
    Failed Devices : 0
     Spare Devices : 0

            Layout : left-symmetric
        Chunk Size : 512K

Consistency Policy : bitmap

              Name : shaggy:0  (local to host shaggy)
              UUID : 656c956a:5329f507:532505a0:100ae346
            Events : 623

    Number   Major   Minor   RaidDevice State
       0       8       16        0      active sync   /dev/sdb
       1       8       32        1      active sync   /dev/sdc
       2       8       48        2      active sync   /dev/sdd
       3       8       64        3      active sync   /dev/sde
Personalities : [raid0] [raid1] [raid4] [raid5] [raid6] [raid10] 
md127 : active raid6 sde[3] sdb[0] sdd[2] sdc[1]
      33519616 blocks super 1.2 level 6, 512k chunk, algorithm 2 [4/4] [UUUU]
      bitmap: 1/1 pages [4KB], 65536KB chunk

unused devices: <none>
scooby@shaggy:~$ 

(i messed up the boot config and its on md127 but its already fixed)

Failed:
scooby@shaggy:~$ sudo mdadm --detail /dev/md127
/dev/md127:
           Version : 1.2
     Creation Time : Sat Nov 28 15:42:50 2026
        Raid Level : raid6
        Array Size : 33519616 (31.97 GiB 34.32 GB)
     Used Dev Size : 16759808 (15.98 GiB 17.16 GB)
      Raid Devices : 4
     Total Devices : 4
       Persistence : Superblock is persistent

     Intent Bitmap : Internal

       Update Time : Tue Dec  1 22:08:23 2026
             State : active, degraded 
    Active Devices : 3
   Working Devices : 3
    Failed Devices : 1
     Spare Devices : 0

            Layout : left-symmetric
        Chunk Size : 512K

Consistency Policy : bitmap

              Name : shaggy:0  (local to host shaggy)
              UUID : 656c956a:5329f507:532505a0:100ae346
            Events : 645

    Number   Major   Minor   RaidDevice State
       0       8       16        0      active sync   /dev/sdb
       1       8       32        1      active sync   /dev/sdc
       2       8       48        2      active sync   /dev/sdd
       -       0        0        3      removed

       3       8       64        -      faulty   /dev/sde
scooby@shaggy:~$ cat /proc/mdstat
Personalities : [raid0] [raid1] [raid4] [raid5] [raid6] [raid10] 
md127 : active raid6 sde[3](F) sdb[0] sdd[2] sdc[1]
      33519616 blocks super 1.2 level 6, 512k chunk, algorithm 2 [4/3] [UUU_]
      bitmap: 1/1 pages [4KB], 65536KB chunk

unused devices: <none>
scooby@shaggy:~$ 

After rebuild
scooby@shaggy:~$ sudo tail -n 20 /var/log/mdadm-alert.log
2026-12-01 16:49:31 RAID ALERT: Event=NewArray Array=/dev/md127 Device=unknown
2026-12-01 16:49:43 RAID ALERT: Event=TestMessage Array=/dev/md127 Device=unknown
2026-12-01 21:57:48 RAID ALERT: Event=Fail Array=/dev/md127 Device=/dev/sde
2026-12-01 22:03:48 RAID ALERT: Event=RebuildStarted Array=/dev/md127 Device=unknown
2026-12-01 22:04:48 RAID ALERT: Event=RebuildFinished Array=/dev/md127 Device=unknown
2026-12-01 22:04:48 RAID ALERT: Event=SpareActive Array=/dev/md127 Device=/dev/sde
2026-12-01 22:08:49 RAID ALERT: Event=Fail Array=/dev/md127 Device=/dev/sde
2026-12-01 22:12:49 RAID ALERT: Event=RebuildStarted Array=/dev/md127 Device=unknown
2026-12-01 22:13:49 RAID ALERT: Event=RebuildFinished Array=/dev/md127 Device=unknown
2026-12-01 22:13:49 RAID ALERT: Event=SpareActive Array=/dev/md127 Device=/dev/sde


UC2 c) array would not let me fail the 3rd disk as it would take it offline so i forced with 
echo faulty | sudo tee /sys/block/md127/md/dev-sdc/state

changing the file that tracks the disk status

scooby@shaggy:~$ cat /proc/mdstat
Personalities : [raid0] [raid1] [raid4] [raid5] [raid6] [raid10] 
md127 : broken raid6 sde[3](F) sdb[0] sdd[2](F) sdc[1](F)
      33519616 blocks super 1.2 level 6, 512k chunk, algorithm 2 [4/1] [U___]
      bitmap: 1/1 pages [4KB], 65536KB chunk

unused devices: <none>
scooby@shaggy:~$ sudo mdadm --detail /dev/md127
/dev/md127:
           Version : 1.2
     Creation Time : Sat Nov 28 15:42:50 2026
        Raid Level : raid6
        Array Size : 33519616 (31.97 GiB 34.32 GB)
     Used Dev Size : 16759808 (15.98 GiB 17.16 GB)
      Raid Devices : 4
     Total Devices : 4
       Persistence : Superblock is persistent

     Intent Bitmap : Internal

       Update Time : Tue Dec  1 22:35:32 2026
             State : clean, FAILED 
    Active Devices : 1
   Working Devices : 1
    Failed Devices : 3
     Spare Devices : 0

            Layout : left-symmetric
        Chunk Size : 512K

Consistency Policy : bitmap

              Name : shaggy:0  (local to host shaggy)
              UUID : 656c956a:5329f507:532505a0:100ae346
            Events : 1187

    Number   Major   Minor   RaidDevice State
       0       8       16        0      active sync   /dev/sdb
       1       8       32        1      faulty   /dev/sdc
       -       0        0        2      removed
       -       0        0        3      removed

       2       8       48        -      faulty   /dev/sdd
       3       8       64        -      faulty   /dev/sde
scooby@shaggy:~$ 

scooby@shaggy:~$ sudo -u ana timeout --foreground --signal=TERM --kill-after=2s 10s \
dd if=/dev/zero \
of=/srv/homes/ana/uc2-write-after-array-break.bin \
bs=4096 count=1 oflag=direct conv=fsync status=none

echo "Exit status: $?"
dd: failed to open '/srv/homes/ana/uc2-write-after-array-break.bin': Read-only file system
Exit status: 1
scooby@shaggy:~$ sudo dmesg --ctime | tail -n 40
[Tue Dec  1 19:35:35 2026] systemd-sysv-generator[26999]: Please update package to include a native systemd unit file.
[Tue Dec  1 19:35:35 2026] systemd-sysv-generator[26999]: ! This compatibility logic is deprecated, expect removal soon. !
[Tue Dec  1 19:35:35 2026] systemd-ssh-generator[26997]: Failed to query local AF_VSOCK CID: Cannot assign requested address
[Tue Dec  1 21:39:35 2026] systemd-ssh-generator[28494]: Failed to query local AF_VSOCK CID: Cannot assign requested address
[Tue Dec  1 21:39:35 2026] systemd-sysv-generator[28496]: SysV service '/etc/init.d/rrdcached' lacks a native systemd unit file, automatically generating a unit file for compatibility.
[Tue Dec  1 21:39:35 2026] systemd-sysv-generator[28496]: Please update package to include a native systemd unit file.
[Tue Dec  1 21:39:35 2026] systemd-sysv-generator[28496]: ! This compatibility logic is deprecated, expect removal soon. !
[Tue Dec  1 21:56:36 2026] md/raid:md127: Disk failure on sde, disabling device.
[Tue Dec  1 21:56:36 2026] md/raid:md127: Operation continuing on 3 devices.
[Tue Dec  1 22:01:50 2026] md: recover of RAID array md127
[Tue Dec  1 22:02:43 2026] md: md127: recover done.
[Tue Dec  1 22:06:57 2026] md/raid:md127: Disk failure on sde, disabling device.
[Tue Dec  1 22:06:57 2026] md/raid:md127: Operation continuing on 3 devices.
[Tue Dec  1 22:11:00 2026] md: recover of RAID array md127
[Tue Dec  1 22:11:41 2026] md: md127: recover done.
[Tue Dec  1 22:30:12 2026] md/raid:md127: Disk failure on sde, disabling device.
[Tue Dec  1 22:30:12 2026] md/raid:md127: Operation continuing on 3 devices.
[Tue Dec  1 22:30:17 2026] md/raid:md127: Disk failure on sdd, disabling device.
[Tue Dec  1 22:30:17 2026] md/raid:md127: Operation continuing on 2 devices.
[Tue Dec  1 22:34:22 2026] md/raid:md127: Disk failure on sdc, disabling device.
[Tue Dec  1 22:34:22 2026] md/raid:md127: Cannot continue operation (3/4 failed).
[Tue Dec  1 22:34:23 2026] EXT4-fs warning (device dm-0): ext4_end_bio:368: I/O error 10 writing to inode 1048582 starting block 4227587)
[Tue Dec  1 22:34:23 2026] Buffer I/O error on device dm-0, logical block 4227587
[Tue Dec  1 22:34:24 2026] EXT4-fs warning (device dm-0): ext4_end_bio:368: I/O error 10 writing to inode 1048582 starting block 4227587)
[Tue Dec  1 22:34:24 2026] Buffer I/O error on device dm-0, logical block 4227587
[Tue Dec  1 22:34:25 2026] EXT4-fs warning (device dm-0): ext4_end_bio:368: I/O error 10 writing to inode 1048582 starting block 4227587)
[Tue Dec  1 22:34:25 2026] Buffer I/O error on device dm-0, logical block 4227587
[Tue Dec  1 22:34:26 2026] EXT4-fs warning (device dm-0): ext4_end_bio:368: I/O error 10 writing to inode 1048582 starting block 4227587)
[Tue Dec  1 22:34:26 2026] Buffer I/O error on device dm-0, logical block 4227587
[Tue Dec  1 22:34:27 2026] EXT4-fs warning (device dm-0): ext4_end_bio:368: I/O error 10 writing to inode 1048582 starting block 4227587)
[Tue Dec  1 22:34:27 2026] Buffer I/O error on device dm-0, logical block 4227587
[Tue Dec  1 22:34:28 2026] EXT4-fs warning (device dm-0): ext4_end_bio:368: I/O error 10 writing to inode 1048582 starting block 4227587)
[Tue Dec  1 22:34:28 2026] Buffer I/O error on device dm-0, logical block 4227587
[Tue Dec  1 22:34:28 2026] Aborting journal on device dm-0-8.
[Tue Dec  1 22:34:28 2026] Buffer I/O error on dev dm-0, logical block 3702784, lost sync page write
[Tue Dec  1 22:34:28 2026] JBD2: I/O error when updating journal superblock for dm-0-8.
[Tue Dec  1 22:34:29 2026] EXT4-fs error (device dm-0): ext4_journal_check_start:86: comm nfsd: Detected aborted journal
[Tue Dec  1 22:34:29 2026] Buffer I/O error on dev dm-0, logical block 0, lost sync page write
[Tue Dec  1 22:34:29 2026] EXT4-fs (dm-0): I/O error while writing superblock
[Tue Dec  1 22:34:29 2026] EXT4-fs (dm-0): Remounting filesystem read-only
scooby@shaggy:~$ sudo journalctl -k --since "5 minutes ago" --no-pager
-- No entries --
scooby@shaggy:~$ 


"When three of the four RAID6 members were marked as failed, mdadm could no longer continue array operation. The underlying block device began returning I/O errors. EXT4 subsequently aborted its journal and automatically remounted the filesystem as read-only to protect data consistency. Although existing NFS mounts remained visible, new write operations failed with "Read-only file system"."


