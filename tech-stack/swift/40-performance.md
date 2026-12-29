<a id="readme-top"></a>

## Performance

A gate checks ticket numbers against a guest list. Should we
search an array each time or build a set? The answer depends on
how many guests we check before replacing the list.

### Comparing two implementations

`Gate.swift`

```swift
let guests = Array(0..<10_000)
let arrivals = Array(9_500..<10_500)

func admitted(_ accepts: (Int) -> Bool) -> Int {
    arrivals.count(where: accepts)
}

let clock = ContinuousClock()
let start = clock.now
let scanned = admitted(guests.contains)
let afterScan = clock.now
let index = Set(guests)
let afterBuild = clock.now
let indexed = admitted(index.contains)
let end = clock.now

precondition(scanned == indexed)
print(scanned, indexed) // => 500 500

if CommandLine.arguments.contains("--time") {
    print("Scan", start.duration(to: afterScan))
    print("Build", afterScan.duration(to: afterBuild))
    print("Lookup", afterBuild.duration(to: end))
}
```

```sh
swiftc -language-mode 6 -O Gate.swift -o gate
./gate
./gate --time
```

The optional flag adds three machine-dependent durations. Input
construction and printing stay outside the timed intervals.
`ContinuousClock` is a monotonic clock suitable for elapsed time.

| For `n` guests and `m` arrivals | Array | Set |
|---|---|---|
| Extra preparation | None | Expected O(n) to construct |
| Membership checks | O(m × n) worst case | Expected O(m) with good hashing |
| Extra storage | Constant | O(n) for the index |

These estimates assume constant-cost integer comparisons and
hashing. With one check, building the set may cost more than a
scan. If many batches reuse the same guest list, divide the build
cost across batches. A set loses duplicate counts. Use a
[dictionary](./9-sets-and-dictionaries.md) if admissions consume individual tickets.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Finding the expensive step

| Symptom | What to investigate |
|---|---|
| Repeated allocations in a loop | Repeated concatenation, temporary arrays, [capacity and snapshots](./28-copy-on-write.md#keeping-copies-inexpensive) |
| Memory stays high after parsing | A [substring](./7-strings-and-unicode.md#indices-and-substrings), [slice](./8-arrays-and-slices.md#working-with-a-slice), cache or [capture cycle](./27-automatic-reference-counting.md#closures-that-capture-their-owner) keeping storage alive |
| Time in retain and release operations | Reference-heavy elements, escaping closures or unnecessary sharing |
| Many tiny indirect calls | [Overrides](./20-inheritance-and-type-casting.md#overriding-behavior), [witnesses](./21-protocols-and-extensions.md#which-implementation-runs) and [existential containers](./24-opaque-types-and-existentials.md#storing-different-types) |
| Work grows faster than the input | Repeated string traversal, copying a growing prefix or scanning for every lookup |
| More tasks slow the program | Scheduling, synchronization and repeated [actor crossings](./34-actors-and-sendable.md) |

<details>
<summary><strong>Under the hood</strong> · Can we see what the compiler did?</summary>

```sh
swiftc -language-mode 6 -O -emit-sil Gate.swift > Gate.sil
```

Swift Intermediate Language (**SIL**) is a compiler representation.
Look for operations such as `alloc_ref`, `copy_value`, `class_method`
or `witness_method`. Their presence and spelling depend on the
optimization stage and toolchain. A static instruction count
doesn't say how often a path runs. Use a profiler for that.

`MemoryLayout<T>.size` measures the immediate value representation.
`stride` gives the spacing in a contiguous sequence and `alignment`
the alignment requirement. Measuring an array value this way
leaves out its separately allocated elements.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Measuring a change

1. Check the result first. Include all hits, all misses, duplicates
   and a small input where setup dominates.
2. Build the code we ship. For a [package](./37-swift-package-manager-and-testing.md), use
   `swift build -c release` and time the built executable.
3. Warm up, repeat and vary the order of the runs. Report a median
   and the spread. A single timing of `Gate.swift` is a starting
   point. Use representative runtime data and consume the results.
4. Change one thing. Measure elapsed time, allocations and peak
   memory separately. Record toolchain, target, flags and inputs.
5. Keep the clearer implementation when the difference is within
   the variation across runs. Document any new lifetime or memory
   requirements when a change does help.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [39. API design](./39-api-design.md) · [Contents](./README.md#contents)
