Magic2Snes provide you with a memory object to read the memory from the USB2Snes.

There are some things you need to be aware of when working with the USB2Snes memory comparing to an emulator. First, it's not very free to read the memory from the USB2SNes, reading the whole WRAM can take 200-400 ms. You cannot access everything from the SNES (like registers). USB2Snes have actually a limited space to store memory so some roms with special chip can make some memory value not usable. 


There is no write function yet to not encourage people to write applications to cheat easily.

# Functions

## setRomMapping(MappingName)

Allow you to set the ROM mapping used, if you only read the WRAM it should not really matter. By default, it uses "LoROM" you can only set it to "HiROM" or "LoROM" for now.

## read functions

### readByte(address) readWord(address) readLong(address)

Read the address specified as a signed integer. A byte is one byte, a word is 2 bytes, a long is 3 bytes.

### readUnsignedByte(address) readUnsignedWord(address) readUnsignedLong(address)

Same as their readByte/Word/Long but give you an unsigned value instead

### readSignedByte(address) readSignedWord(address) readSignedLong(address)

Same as ReadByte/Word/Long. Just for convenience if you want to be sure how you read the value.

### readRange(address, size)

Read a range and return an array with the values

# Caching

Since reading the memory from the USB2Snes is quite 'slow', If you need to read a whole section of memory, the memory module allows you to define caches. After defining caches, every time you do a read in one of the cached range the read functions will return the value from the cache instead of doing a request to the SNES. You will need to explicitly refresh the cache everytime you need it.

An example of the use of this mechanism is in the smtileviewver script [smtileviewers.qml](https://github.com/Skarsnik/Magic2snes/blob/master/examples/smtileviewers.qml#L428) where map info is only refreshed when the room is loaded.

## Functions

### addNewCacheRange(name, address, size)

Add a new range. You can easily define all your cache range in the `init` signal of the USB2Snes object in your script

### refreshCashe(name)

refresh the specified cache. Or every cache if you don't specify a name.

## Example

```
//Define a cache called enemyinfo
memory.addNewCacheRange("enemyinfo", 0x7E0000, 200)
memory.readByte(0x7E0000) // Will request the console for $7E0000
memory.readByte(0x7E0020) // Will request the console for $7E0020

memory.refreshCache("enemyinfo") // Perform the actual read of the range
memory.readByte(0x7E0000) // This time will read from cached memory
...
memory.readByte(0x7E00020) // Again will read the value from the cached memory
memory.readByte(0x7E01500) // Not in a cache, so will request the console
```

## Implicit ROM Caching

Everytime you read a ROM address, Magic2Snes keep a cache of the whole bank since very few things will write into the ROM


