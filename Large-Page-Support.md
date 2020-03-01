If you allocate large amounts of contiguous memory it may beneficial to use larger [pages](https://en.wikipedia.org/wiki/Page_(computer_memory)) to consume fewer page table entries and reduce pressure on the TLB. For example a page size of 2 MiB uses 500 times fewer page table entries than the default page size of 4 KiB.

Large pages differ by operating system but is usually supported through `mmap`.

## Linux

Linux supports large pages through [HugeTLB Pages](https://www.kernel.org/doc/html/latest/admin-guide/mm/hugetlbpage.html)

* [Huge pages part 2: Interfaces](https://lwn.net/Articles/375096/)
* [Huge pages part 3: Administration](https://lwn.net/Articles/376606/)
* [Hugepages und the Debian Wiki](https://wiki.debian.org/Hugepages)

## macOS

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