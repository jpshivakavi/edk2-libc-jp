StdLib patches for Python 3.12.13 UEFI (local apply)
=====================================================

These patches are staged for local/firmware builds. They are not yet applied
as permanent StdLib tree changes; that landing is planned after the remaining
Python 3.12.13 AppPkg PRs.

Apply from the edk2-libc repository root (ignore whitespace if needed):

  git apply --ignore-whitespace AppPkg/Applications/Python/Python-3.12.13/patches/0001-Implement-minimal-emulation-of-pipe-functionality.patch
  git apply --ignore-whitespace AppPkg/Applications/Python/Python-3.12.13/patches/0002-Fix-ioctl-vararg-handling-for-Console-and-Shell-devi.patch

Included:
  0001  Minimal pipe() emulation (upipe / fdstat) — required to link Python 3.12 UEFI
  0002  ioctl vararg / VA_LIST handling for Console and Shell — GCC EFIAPI correctness

Omitted from this set (not required for Python 3.12 build/link):
  former ANSI escape-code console support
  former explicit BufCnt = 0 (redundant with C static zero-init)
