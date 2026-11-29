# Algorithmic performance audit

## Summary

Audited baseline `0d0f7147e91d6d2f1b0962b39a212b5b311cc6a5` on 2026-11-29.
All 8 C# files (283 lines) and the project/configuration files were inspected.
No meaningful, behavior-preserving algorithmic optimization was confirmed.
This is a report-only change: no application code, dependencies, or build settings changed.
No speedup is claimed.

## Recon and baseline

- Project: MetaLab, C#, SDK-style `MetaLab.csproj`, .NET 10 Windows Forms,
  `net10.0-windows`, x86, with WPF imaging references (`PresentationCore`,
  `WindowsBase`). Nullable analysis and implicit usings are enabled.
- No README, CONTRIBUTING, architecture/build documentation, CI workflows,
  solution, test project, benchmark, or explicit style configuration is tracked.
  Existing source uses file-scoped namespaces and ordinary framework collections.
- Entry point: `Program.Main` starts an STA WinForms message loop with `MainForm`.
  `Form1` is unused by that entry point.
- Intended build: `dotnet build MetaLab.csproj` on a Windows .NET 10 SDK host.
  Run the resulting x86 Windows executable with compatible `MetadataSys.dll`
  and `WLMFReadWrite.dll` available. Neither native DLL nor its implementation
  is in the repository. There is no documented test or benchmark command.
- Used the existing non-default branch `arena/46aedcbc-metadata-editor` as required
  by the workspace, rather than creating or switching branches.
- Audit host: Linux x86_64. `dotnet --info`,
  `dotnet build MetaLab.csproj -p:EnableWindowsTargeting=true`, and
  `dotnet test MetaLab.csproj -p:EnableWindowsTargeting=true` were attempted;
  each exited 127 with `dotnet: command not found`.
  No C# compiler or Mono executable was found either.
- Baseline build/test status is **blocked**, not passing or a demonstrated source
  failure. There is no existing test suite to execute. Cross-targeting would not
  make the Windows GUI/native libraries executable on this Linux host.

## Project Profile

### Execution model and budget

All application work is synchronous on the STA UI thread; no application workers,
async operations, locks, timers, or recurring frame/tick loops are present.
Startup calls `InitControls` -> `PopulateFileList`, then `LoadEngineStatus` ->
`EngineProbe.ProbeMetadataSys` -> a native probe.

The repeated entry points are user events:

- `FileList_SelectedIndexChanged` -> `ImageMetadataEditor.Load` or
  `VideoMetadataEditor.Load` -> metadata binding/grid assignment.
- `BtnSave_Click` -> row collection -> `ImageMetadataEditor.Save` or
  `VideoMetadataEditor.Save` -> status-label update.

Responsiveness and startup latency matter; no hard deadline or frame budget is
specified. Native I/O, image decoding/encoding, and control work are plausible
latency sources, not measured bottlenecks.

### Constraints respected

- **Memory:** managed allocation, image buffers, and unmanaged video buffers are
  already used. No fixed-pool/no-allocation rule is evident. x86 constrains address
  space, so caching decoded images or whole directories needs a memory budget.
- **Concurrency:** controls belong to the UI thread; introducing background work
  would require synchronization, cancellation, and changed event/error timing.
- **Ordering/determinism:** preserve directory enumeration order, dictionary
  enumeration order, duplicate-key overwrite behavior, grid row order, and the
  sequential order of metadata queries/updates. No replay/lockstep requirement
  is evident; this does not justify changing observable order.
- **Numerics:** no floating-point aggregation or numerical hot path exists.
- **Interop/API:** public static editor methods, x86 StdCall declarations,
  decorated native entry points, string marshalling, buffer lifetime, and byte
  serialization must remain stable. Native implementation costs are unknown.
- **Error/output semantics:** existing caught query errors, return paths, native
  status handling, and image encoding/file-write behavior must not change as an
  incidental optimization.
- **Toolchain/dependencies:** one Windows target, no package references, no stated
  binary-size or power constraints. No dependencies or language features added.

### Data scale assumptions (not telemetry)

Let F be all files in the current directory, M the supported media subset,
K the displayed metadata entries, R the grid rows, B the serialized metadata
length, and P the decoded pixel count. The application imposes no explicit caps.
Planning ranges are tens to thousands of files (potentially tens of thousands
in a large folder), tens to hundreds of metadata entries (possibly thousands),
and megapixel images. These are workload hypotheses, not repository fixtures or
measured user data. Each selection/save handles one file, not an entire batch.

## Ranked Hot Path List and findings

Rank is based on synchronous UI reachability and potential data volume, **not a
profile**. Complexity below describes visible managed work; framework/native
costs are not silently treated as constant.

| Rank | Location | Frequency / scale | Finding and complexity | Decision |
| --- | --- | --- | --- | --- |
| 1 | `Engine/ImageMetadataEditor.cs:10-38`, `Load` / `Save` | Each image selection/save; K keys and P pixels | **CONFIRMED:** one decoder per call, one pass over keys/updates, one encode per save. Managed iteration is O(K + total key/value length), plus opaque query, codec, and I/O costs. **SPECULATIVE:** image codec work dominates or repeated selections justify caching. | No nested managed scan to remove. Caching risks stale file data, memory growth, changed error timing, and save semantics; no change. |
| 2 | `MainForm.cs:57-69`, `FileList_SelectedIndexChanged` | Each selection notification; K entries | **CONFIRMED:** one metadata load and one binding-source insertion per entry; no explicit per-entry scan. **SPECULATIVE:** framework insertion/notification or grid binding hides repeated traversal, or repeated events reload identical data. | Framework internals and event traces not profiled. Source is not bound to the grid until after the insertion loop. No unsupported O(K²) claim or notification/caching change. |
| 3 | `MainForm.cs:46-54`, `PopulateFileList` | Once per form construction; F files, M matches | **CONFIRMED:** one directory enumeration and one extension check per file; visible string work is linear in path text, with O(F) materialized path storage plus controls. **SPECULATIVE:** per-item ListView insertion causes super-linear native layout/notification work. | No confirmed super-linear application algorithm. Streaming/batching might affect enumeration/error timing or control behavior; needs a large-folder Windows trace first. |
| 4 | `MainForm.cs:72-86`, `BtnSave_Click` | Each save click; R rows | **CONFIRMED:** one row pass and expected O(1) dictionary updates (plus string processing), then one editor call. | Already expected O(R + text length) managed collection work; no repeated matching or membership scan. |
| 5 | `Engine/VideoMetadataEditor.cs:10-45`, `Load` / `Save` | Each video selection/save; B bytes/characters, K entries | **CONFIRMED:** load scans/splits the returned string, and save already uses `StringBuilder`, one UTF-8 encoding, and one bulk native copy. Managed serialization/parsing is expected O(B + K), not O(K²) growing-string concatenation. **SPECULATIVE:** native open/property calls dominate. | Bulk property get/set is already used; native source/profiling unavailable. Additional buffer passes are linear and do not establish a meaningful optimization. |
| 6 | `MainForm.cs:89-93`, `Engine/EngineProbe.cs:10-13` | Once at startup; one call | **CONFIRMED:** one native probe and one status format operation. **SPECULATIVE:** native DLL startup cost is high. | No repeated application work; native implementation unavailable. |

No all-pairs matching, repeated sequence membership scans, sorting inside loops,
recursive recomputation, or growing-string concatenation was found in the
reachable application code. Dictionary bounds are expected/amortized bounds,
not guarantees against adversarial hash collisions. Per-key imaging API calls
cannot safely be called an N+1 defect without establishing a semantically
equivalent bulk API and material cost.

## Changes and verification

| File/function | Before | After | Why hot | Verified how |
| --- | --- | --- | --- | --- |
| Application code | Unchanged | Unchanged | See ranked paths above | Static call-path/loop review only; execution blocked |
| `PERFORMANCE_AUDIT.md` | Absent | Audit report | Not a runtime path | Documentation-only diff and whitespace checks |

**Measured results:** none. No executable benchmark was run and no speedup is
claimed. Inventing timings or benchmarking a substitute algorithm would not
validate this Windows application's actual workload.

**Derived-only:** the visible linear passes and expected dictionary costs in the
table above; these are not before/after performance improvements. No framework,
codec, disk, or native-call timings/complexities were established.

There are no code changes needing equivalence tests. No existing tests were
removed, and no tests were added to imply unexercised native/UI coverage. The
baseline build remains unverified; this report adds no source-level warnings.

## Behavior preservation and not changed

Ordering, determinism, numeric results, public APIs/ABI, allocation lifetimes,
serialization, exceptions, and file output remain identical because executable
code is untouched. No intentional behavioral deviations exist.

All **SPECULATIVE** candidates above were left unchanged. No optimization was
attempted and reverted. Two additional confirmed observations were deliberately
not treated as performance fixes:

- `Marshal.PtrToStringUTF8(propsPtr)` stops at the first NUL, so the following
  NUL split cannot recover subsequent properties from the comment's list format.
  Changing that requires a native buffer contract and is a correctness/protocol
  change; removing the split alone is a small linear-pass saving without evidence
  of material benefit.
- Saving an image decodes it again and always chooses `JpegBitmapEncoder`.
  Reusing a previously loaded image or selecting an encoder by extension would
  affect external-file freshness, resource lifetime, or output format. Neither
  is an equivalent algorithmic optimization established by this audit.

Stop condition: all reachable application paths have been reviewed; remaining
performance candidates are speculative or lack material demonstrated benefit.
A small, honest report is preferable to speculative application edits.

## Follow-ups

1. On Windows with the .NET 10 SDK and compatible native DLLs, establish a build
   and smoke-test baseline; record SDK/OS/DLL versions and any existing warnings.
2. Profile selection/save and startup separately, using representative folders,
   metadata counts, image dimensions, and native formats. Record actual latency,
   allocations, event frequency, and codec/native versus UI time.
3. If ListView/binding costs are material, test batching against original order,
   selection/notification behavior, exception timing, empty/single/large inputs,
   and actual framework versions before proposing a targeted change.
4. Discuss native buffer contracts, image output format, and safe resource/error
   handling in separate correctness work. Do not combine those with a perf patch.
5. Add Windows execution/CI and native integration fixtures before considering
   cross-event caching or asynchronous loading; either deserves its own design.
