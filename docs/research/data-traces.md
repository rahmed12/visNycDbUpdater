# What can Windows, the browser and the GPU leave behind?

Research for [issue #4](https://github.com/rahmed12/visNycDbUpdater/issues/4). Sources read December 2026. This lists facts and options; it does not decide what the app promises.

**How to read it.** Linked claims come from the linked source. "Inference" means we reasoned from a source. **Unverified** means no primary source settled it. Nothing here was run on a Windows machine.

## Short answer

"We never deliberately write patient data to disk" is achievable. "No patient data can ever reach the disk" is not, on an ordinary Windows PC.

- The app can lock and wipe only the buffers it allocates itself. The document parser, UI, browser, AI engine and GPU driver all hold other copies.
- `VirtualLock` does keep locked pages out of the page file. It does not cover hibernation, crash dumps, or any copy in unlocked memory.
- The largest leftovers are hibernation, the page file (for memory we do not own) and browser crash dumps. Turning hibernation off removes the first. BitLocker on the Windows drive protects all three at rest, but does not stop them being written.
- The user's original Intake Form is itself on disk, and Windows Search may have indexed its text.

### The four claims tested

| Claim | Verdict |
|---|---|
| `VirtualLock` guarantees data never reaches the page file | **True only for the locked pages, while locked.** The call can fail, the default limit is small, and hibernation is separate. |
| Rust never silently copies memory | **False.** Moves can copy bytes, and a growing `Vec` or `String` can leave the old buffer behind. |
| `zeroize`, `memsec` and `secrets` fully cover wiping | **False.** They wipe the buffer they are given, not earlier copies. `memsec`'s allocator and `secrets`' heap types also hide a failed lock. |
| `SetErrorMode(SEM_NOGPFAULTERRORBOX)` alone stops crash dumps | **Not enough.** It suppresses Windows Error Reporting for the process, but not WebView2's own crash dumps, manual dumps or system crash dumps. |

## Where each trace belongs

Some traces appear twice because the app can prevent only part of them.

### The app can prevent it

| Trace | What the app does | What that leaves |
|---|---|---|
| Our own buffers in the page file | Fixed-size buffers, `VirtualLock`, check the result, raise the working-set minimum | Copies made outside those buffers |
| Our own buffers after use | Wipe with `zeroize` before unlocking and freeing | Stack, registers, earlier copies |
| Windows Error Reporting for our own process | `SEM_NOGPFAULTERRORBOX` at startup, plus the backups in [Crash dumps](#3-crash-dumps) | Browser, manual and system dumps |
| Patient text in our logs and panic messages | Never log it; silence or redirect the AI engine's log | None, if tested |
| Temp files made by our code | Parse from memory; never extract to disk | Libraries must be checked too |
| Recent-file entry from our file picker | `FOS_DONTADDTORECENT` | Entries made by other apps |
| Clipboard history and sync, for our own Copy button | Set the exclusion formats, or offer no Copy button | Copies the user makes elsewhere |
| Recall and ordinary screenshots of our window | `SetWindowDisplayAffinity` | Not a security guarantee; cameras |
| Browser autofill and saved passwords | Turn both off | Crash dumps, paging |
| Leftover browser profile | InPrivate, a fresh profile folder, deleted after the browser exits | Deletion is not secure erasure |

### A machine setting can prevent or reduce it

| Trace | Setting | Effect |
|---|---|---|
| Hibernation, hybrid sleep, fast startup | `powercfg /hibernate off` | Prevents it |
| Page file, hibernation file and crash dumps read from a stolen or offline disk | BitLocker on the Windows drive | Protects at rest; the files are still written |
| Page file contents | `fsutil behavior set encryptpagingfile 1`, or clear the page file at shutdown | Reduces it |
| Windows Error Reporting for all programs | "Disable Windows Error Reporting" policy; no `LocalDumps` key | Reduces it |
| Full-memory system crash dump | Choose a smaller dump type, or none | Reduces it |
| Recall | "Turn off saving snapshots for Recall" policy | Prevents it, deletes old snapshots |
| Clipboard history and sync | `AllowClipboardHistory` = 0, `AllowCrossDeviceClipboard` = 0 | Prevents both |
| Text of the original form in the search index | Exclude the folder from Windows Search | Prevents new indexing |

### It can only be disclosed

| Trace | Why |
|---|---|
| Browser process memory: page text, field values, login | It belongs to the browser; we cannot lock or reliably wipe it |
| AI engine copies: prompt, tokens, cache, output text | Many internal buffers; clearing is partial |
| GPU memory, driver staging buffers, spill to system RAM | Controlled by the driver and Windows |
| Stack, registers and temporary copies in Rust and libraries | No Rust crate covers these |
| Text in the UI toolkit, input method and screen compositor | Same reason (inference) |
| Memory read by an administrator, malware or a debugger | Locking does not restrict reading |
| Phone photos and capture tools that ignore display affinity | Outside the app |
| The original Intake Form, its backups, cloud copies and the editor's recovery files | The user's own files, which the app must not touch |
| Anything the Portal stores | Outside the machine |

## Details

### 1. Paging and VirtualLock

- Microsoft states that locked pages are ["guaranteed not to be written to the pagefile while they are locked"](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtuallock).
- An often-quoted 2007 Microsoft post says the opposite. Its author [corrected it in 2014](https://devblogs.microsoft.com/oldnewthing/20140207-00/?p=1833): pages stay locked even when all threads are blocked. The author was unsure whether staying locked while an app is *suspended* is contractual.
- **The limit is small.** A process can lock about [its minimum working set, less a small overhead](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtuallock). The default minimum is [50 pages, about 200 KB](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-setprocessworkingsetsizeex). The app must raise it first and treat a failed lock as an error.
- **Locks do not nest.** There is [no lock count](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtuallock), and locking works on whole pages. Two secrets on one page share a lock, so unlocking one unlocks both (inference). Give each buffer its own pages.
- Wipe before unlocking. After unlock the guarantee ends.
- Locking does not stop another process [reading the memory](https://devblogs.microsoft.com/oldnewthing/20071106-00/?p=24573).
- `CryptProtectMemory` can keep idle data [encrypted in case it is paged out](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectmemory), but the data is plaintext whenever it is in use.

Machine settings:

- `fsutil behavior set encryptpagingfile 1` [encrypts the page file](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-behavior) after a restart.
- The [clear-page-file policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-localpoliciessecurityoptions#shutdown_clearvirtualmemorypagefile) wipes it on a *clean shutdown* only. It does not help after a power cut.

### 2. Hibernation, hybrid sleep and fast startup

- Hibernation writes [all the contents of memory](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states) to a file on the system drive. Microsoft's Raymond Chen confirms that [hibernation remains a concern for locked memory](https://devblogs.microsoft.com/oldnewthing/20071106-00/?p=24573).
- Hybrid sleep [also writes a hibernation file](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states), so choosing "Sleep" can write memory to disk.
- Fast startup is [the default kind of shutdown](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states). It logs the user off first, then saves the kernel session. Our app's memory should be gone by then, but driver or kernel leftovers cannot be ruled out (inference).
- **What the app can do:** wipe when Windows announces a suspend. It gets [about two seconds](https://learn.microsoft.com/en-us/windows/win32/power/pbt-apmsuspend). It can stop *idle* sleep, but [not a sleep the user starts](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setthreadexecutionstate). Wiping on suspend also ends the user's session, which is a product choice.
- **What a setting can do:** [`powercfg /hibernate off`](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options). It removes this risk for every process at once, and [hybrid sleep stops working too](https://learn.microsoft.com/en-us/troubleshoot/windows-client/setup-upgrade-and-drivers/disable-and-re-enable-hibernation). Fast startup uses the same file, so it stops as well (inference).
- **BitLocker** secures the page file, crash dumps and hibernation file [on an encrypted Windows drive](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/countermeasures). It does not protect them from someone using the unlocked machine (inference).

### 3. Crash dumps

There are four separate routes, and one switch does not cover them all.

**a. Windows Error Reporting (WER), our process**

- With `SEM_NOGPFAULTERRORBOX`, ["the system does not invoke Windows Error Reporting"](https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-seterrormode), and child processes inherit the setting. Raymond Chen explains that it [also disables just-in-time debugging](https://devblogs.microsoft.com/oldnewthing/20230227-00/?p=107875).
- **Unverified:** `LocalDumps` files are described as [independent of the rest of WER, usable even if WER is disabled](https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps). No source says how that interacts with this flag. `LocalDumps` is off by default and needs administrator rights to turn on.
- **Unverified:** Rust aborts through [`__fastfail`](https://github.com/rust-lang/rust/blob/main/library/std/src/sys/pal/windows/mod.rs), which [skips exception handlers and is reported to WER](https://learn.microsoft.com/en-us/cpp/intrinsics/fastfail). No source says whether the flag covers this path. Test it.
- Backups: [`WerAddExcludedApplication`](https://learn.microsoft.com/en-us/windows/win32/api/werapi/nf-werapi-weraddexcludedapplication) excludes a program by name. [`WerSetFlags` with `NOHEAP`](https://learn.microsoft.com/en-us/windows/win32/api/werapi/nf-werapi-wersetflags) leaves heap data out. [`WerRegisterExcludedMemoryBlock`](https://learn.microsoft.com/en-us/windows/win32/api/werapi/nf-werapi-werregisterexcludedmemoryblock) leaves out chosen blocks, though Microsoft presents it as a size saver, not a privacy control.

**b. The embedded browser's own crash reporter**

- WebView2 writes [a minidump file whenever one of its processes crashes](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2environment11), in a folder the app can look up.
- [`IsCustomCrashReportingEnabled`](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2environmentoptions3) stops crash data being *sent to Microsoft*. It is not documented to stop the local file.
- Chromium's crash reporter, Crashpad, runs as a separate handler and captures [every thread's stack and some memory they point to](https://chromium.googlesource.com/crashpad/crashpad/+/HEAD/doc/overview_design.md). A dump could therefore hold page text (inference).
- The app can delete that folder's contents at New Patient and at startup. That is cleanup, not prevention. No supported off switch was found (**unverified** that none exists).

**c. Dumps a person makes.** Windows 11 Task Manager can [write a memory dump of a running process](https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps). Disclose only.

**d. System crashes.** A [complete memory dump](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/complete-memory-dump) holds all physical memory Windows uses. The [automatic](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/automatic-memory-dump) type holds what a kernel dump holds. The type is [a machine setting](https://learn.microsoft.com/en-us/windows/win32/debug/configuring-automatic-debugging).

### 4. Rust and the wiping crates

**Rust does copy memory.**

- The standard library says a copy and a move ["can result in bits being copied in memory"](https://doc.rust-lang.org/std/marker/trait.Copy.html). The old bytes are not wiped.
- It also says not to rely on `Vec` for [data "to be erased for security purposes"](https://doc.rust-lang.org/std/vec/struct.Vec.html#guarantees): a dropped buffer may simply be reused.
- Having no garbage collector removes one source of copies, not all of them.
- **Wiping on drop needs drop to run.** Destructors [do not run](https://doc.rust-lang.org/reference/destructors.html#process-termination-without-unwinding) on `process::exit`, on abort, or on a panic when the build uses `panic = "abort"`. A killed process does not wipe either (inference).

**What each crate covers**

| Crate | Does | Does not |
|---|---|---|
| [`zeroize` 1.9.2](https://docs.rs/zeroize/1.9.2/zeroize/) | Wipes a value in a way the compiler will not remove; wipes a `Vec`'s full capacity | Undo earlier reallocations; clear registers; lock memory (out of scope by its own docs). `zeroize_stack` is "best effort" |
| [`memsec` 0.7.0](https://docs.rs/crate/memsec/0.7.0/source/src/) | Wraps `VirtualLock`; guarded allocations | Report a failed lock from `malloc`: the [result is ignored](https://docs.rs/crate/memsec/0.7.0/source/src/alloc/mod.rs) |
| [`secrets` 1.3.0](https://docs.rs/crate/secrets/1.3.0/source/src/) | Locks, guards and wipes through libsodium | Report a failed lock for `SecretBox`/`SecretVec`: libsodium [ignores it](https://github.com/jedisct1/libsodium/blob/master/src/libsodium/sodium/utils.c). Protect copies made after dereferencing |

Corrections to common descriptions:

- `memsec::memzero` does not call `SecureZeroMemory`. It is [its own write loop](https://docs.rs/crate/memsec/0.7.0/source/src/lib.rs) using ordinary writes and `inline(never)`.
- `memsec` was last released in June 2024.
- `secrets` calls its Windows support ["preliminary"](https://docs.rs/crate/secrets/1.3.0/source/CHANGELOG.md), needs libsodium, and [turns off core dumps on Unix only](https://docs.rs/crate/secrets/1.3.0/source/src/ffi/sodium.rs).
- Its stack type, `Secret`, does [panic if locking fails](https://docs.rs/crate/secrets/1.3.0/source/src/secret.rs).

**A workable pattern (inference):** allocate whole pages once at a fixed size, raise the working-set minimum, call `VirtualLock` directly and stop on failure, pass only references, and wipe with `zeroize` before unlocking. Do not grow the buffer.

### 5. Reading ODT, PDF and text files in memory

- An ODT is a ZIP package holding compressed XML, so reading one makes several plaintext copies: decompressor window, XML text, and extracted strings (inference).
- Common Rust parsers use ordinary buffers. `lopdf` 0.48.0 reads the file into a [growable `Vec`](https://docs.rs/crate/lopdf/0.48.0/source/src/reader.rs) and builds page text in a [growable `String`](https://docs.rs/crate/lopdf/0.48.0/source/src/parser_aux.rs). It has no wiping.
- `lopdf` 0.48.0 and `zip` 9.10.1 refer to temp files only in tests and development dependencies, by a text search of their source. Repeat that check for whichever libraries are chosen.
- Copying the result into a locked buffer afterwards does not clean up the parser's copies.
- **Options:** disclose it; run the parser in a short-lived helper process; or use a global allocator that wipes on free. When a process ends its memory is released, and Windows gives [zeroed pages](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc) to the next owner. None of these stops paging while the parser runs.

### 6. Embedded browser

- Page text, typed answers and the login sit in the browser's own processes. WebView2 uses [the same multi-process model as Edge](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/process-model). Our locks do not reach them (inference), so they can be paged or hibernated.
- WebView2 keeps cookies, permissions and cached files in a [user data folder](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/user-data-folder). It is not removed automatically for Win32 apps, and can be deleted only after the browser processes exit.
- [InPrivate mode](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2controlleroptions) is available. Chromium says its equivalent stores no [new history, cookies or other state in non-volatile storage](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/security/faq.md). **Unverified:** the WebView2 pages read here do not list what InPrivate still writes.
- Chromium can [move large blobs from memory to disk](https://chromium.googlesource.com/chromium/src/+/HEAD/storage/browser/blob/README.md). That matters if the Portal handles large files. InPrivate behaviour for this was not checked.
- General autofill [is on by default](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2settings4) and saves names and addresses. Turn it and password saving off.
- Files the user downloads or prints from the Portal are ordinary files, outside this protection.
- Issue #2 compares browser engines. The memory, paging and crash questions apply to any of them.

### 7. AI engine and GPU

- **GPU memory can move to system RAM.** Windows can [shift some allocations from video to system memory](https://learn.microsoft.com/en-us/windows/win32/direct3d12/residency) under pressure, and evicted heaps can be paged out to disk. NVIDIA says CUDA allocations on Windows can [spill into system memory](https://docs.nvidia.com/dgx/dgx-station-windows-guide/latest/coherency.html). That guide covers a different NVIDIA machine, so applying it to a 10 GB consumer card is inference.
- Staying well under the 10 GB limit lowers that risk. It does not remove it, because other programs use the GPU too.
- **Other programs.** Direct3D 12 documentation says memory coming from other processes [must be zeroed for process isolation](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/ne-d3d12-d3d12_heap_flags). **Unverified:** no equivalent NVIDIA statement was found for CUDA on Windows, nor any statement on *when* memory is cleared after a process exits.
- **Clearing the model's memory.** In llama.cpp, for example, [`llama_memory_clear`](https://github.com/ggml-org/llama.cpp/blob/master/include/llama.h) clears the cache data only when its `data` argument is true. It does not claim to cover other buffers. Ending the AI process at New Patient is the stronger reset (inference), at the cost of reloading the model.
- llama.cpp's `mlock` option concerns model memory; do not treat it as protection for prompts (inference).
- llama.cpp logs [to stderr unless told otherwise](https://github.com/ggml-org/llama.cpp/blob/master/include/llama.h). Redirect it, and never use its save-state functions.
- CUDA keeps an [on-disk cache of compiled GPU code](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html). It is described as holding code, not data.

### 8. Clipboard, Recall and screenshots

- Windows can [keep clipboard history and sync it between devices](https://learn.microsoft.com/en-us/windows/win32/dataxchg/clipboard-formats#cloud-clipboard-and-clipboard-history-formats). An app opts its own copies out with `ExcludeClipboardContentFromMonitorProcessing`. Text copied inside the browser or a word processor does not get that marker from us.
- Policies can turn off [history](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience#allowclipboardhistory) and [sync](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy#allowcrossdeviceclipboard).
- Recall is [opt-in and needs a Copilot+ PC](https://learn.microsoft.com/en-us/windows/client-management/manage-recall). When on, it saves screen snapshots to disk. Its sensitive-information filter is on by default, but should not be relied on to recognise every patient detail (inference).
- Microsoft names [`SetWindowDisplayAffinity` with `WDA_MONITOR`](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/recall/) as the way for an app to stay out of Recall. The window then appears blank in captures.
- It is set on [a top-level window of our own process](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity), and Microsoft says it is not a security guarantee. Test that it covers the embedded browser area. It also blocks legitimate screen sharing and support screenshots.

### 9. Temp files, recent files and search

- The standard file dialog [adds the file to recent items](https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-shaddtorecentdocs) on the app's behalf. [`FOS_DONTADDTORECENT`](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/ne-shobjidl_core-_fileopendialogoptions) stops that. It matters because a file name may contain a patient's name. **Unverified:** whether the dialog's separate last-used-folder memory is also suppressed.
- Marking a file temporary only [tells Windows to avoid writing it if there is enough cache](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea). It is not a RAM-only file.
- Windows Search [indexes file contents](https://learn.microsoft.com/en-us/windows/win32/search/-search-indexing-process-overview), so the original form's text may already be in its index, before our app opens it.

## Checks to run on a real Windows 10/11 machine

1. Crash the app by access violation, panic and abort, with `LocalDumps` on and off. Look for dump files.
2. Crash each WebView2 process and search its dump for a planted made-up name.
3. Run one full session with InPrivate on, then search the profile folder and `%TEMP%` for that name.
4. Lock buffers of realistic size and confirm `VirtualLock` succeeds after raising the working set.
5. Capture the window with display affinity on, including the browser area.
6. Search the app's and AI process's memory after New Patient for the planted name.
