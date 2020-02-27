
## Superpage Support

macOS calls their large pages "superpages", it should work out of the box.

```java
int size = 2 * 1024 * 1024;
int flags = MmapFlagsMacOs.MAP_SHARED | MmapFlagsMacOs.MAP_ANONYMOUS | MmapFlagsMacOs.VM_FLAGS_SUPERPAGE_SIZE_2MB;
ByteBuffer buffer = Mman.mmap(size, flags);

try {
  // use buffer
} finally {
  Mman.munmap(buffer);
}
```