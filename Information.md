**THIS INFORMATION IS OUTDATED (for v1.1) AND WILL BE UPDATED BIT LATER**

## Limitations
- 4 max hdd supported
- for correct saving HDD information you need save it in separated dupe
- you can't save full hdd in one dupe more that one bank with advdupe1 or two banks with advdupe2
- file system is very slow without "wire_epxression2_unlimited" or tick/soft quota tweaks

## Sidenotes
- pc noise sound is from css, so without it you don't hear this sound
- there is no scroll in directory listing
- there is no way to restore damaged system

## Known issues
- sometimes e2 chips may crash due to tick quota or unknown function call
- keyboard input have sometimes big delay in multiplayer or not work correct
- **Wire EEPROM leads to data loss after respawn, its wiremod bug, don't use it for now**

# Specifications

## Wire Dupable HDD
- Bytes in sector: 4 (32bit) 
- Max bank size: 1MB  
- Max bank count: 4 (can be extended)  

## HDD Controller
- Max connected HDDs: 4 

## CD Drive
- Support from Mini-CD (14KB) to BDXL (1724KB) virtual wiremod discs.
- Support dial-side discs.
- Support book type changing.

## File System Table
- Max Partitions: 4  
- Max File System Size: 64MB  
- Extended Partition Tables not supported  

## WM1 File System
- Cluster size: 32 bytes - 256 KB  
- Volume name: 16 chars  
- Max file size: 4GB (?)  
- Max file name: 12 chars + 3 chars extension, long file names is not supported  
- Support file creation/modify/access time as unix stamp. 
- Fragmentation is supported.

## WCD File System
- Cluster size: 4 bytes (1 sector = 1 cluster)
- Volume name: 16 chars
- Max file size: 4GB (?)  
- Max file name: 12 chars + 3 chars extension, long file names is not supported 
- Support file creation/modify time as unix stamp.  
- Fragmentation is not supported.
- Write append is not supported.

## BIOS Error codes (beep)
- 1 long - OK  
- 7 short - BIOS ROM error  
- 1 short with different frequencies - CPU error  
- 1 long 3 short - GPU error  
- 1 long 2 short - GPU EGP limits error  
- 2 long - Keyboard error  
- 1 very long - Null Byte error  
- 2 short - bad sound card