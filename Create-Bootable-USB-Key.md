**Open a command line**
* diskpart
* list disk (to find your USB disk number)
* select disk [number of your USB disk]
* clean
* create partition primary
* select partition 1
* active
* format fs=ntfs (or fs=fat32)
* assign
* exit

**xcopy [your CD letter with SRD disk]:\*.* /s/e/f [your USB disk letter]:\**