---
title: "[Swift] When TaskGroup IDs Turn Into Zeros in Release Builds"
excerpt: "How to tell a missing ID from an out-of-order task result and test a workaround under optimization."
description: "Reproduce a tuple return bug reported in Swift 6.3 and 6.4 and compare do/catch with try? at three optimization levels."
categories: "iOS"
tags: [iOS, Swift, TaskGroup, Concurrency, LLVM]
toc: true
header:
  teaser: /assets/images/teaser/swift-teaser.png
---

## Check the IDs before blaming completion order

Suppose you fetch two images concurrently and cache each one under the ID returned by its child task. Getting `[29, 17]` is fine if request 29 finishes first. Getting `[0, 0]` could leave both images competing for the same cache key.

To distinguish this from an [event ordering problem](/ios/swift-nowait-oneway-methods-se0575/), sort the returned IDs and compare them with the inputs.

## Reproduce the failure

Save this as `Probe.swift`. The two children sleep for different durations. `Task.sleep` gives us a throwing call that can suspend without requiring a network connection.

```swift
func fetch(_ key: Int) async throws -> [String] {
    try await Task.sleep(for: .milliseconds(key == 17 ? 8 : 1))
    return [String(key)]
}

@main
enum Probe {
    static func main() async {
        let keys = [17, 29]
        let actual = await withTaskGroup(of: (Int, [String]?).self) { group in
            for key in keys {
                group.addTask {
                    do {
                        return (key, try await fetch(key))
                    } catch {
                        return (key, nil)
                    }
                }
            }

            var received: [Int] = []
            for await (key, _) in group {
                received.append(key)
            }
            return received.sorted()
        }

        print(actual)
        precondition(actual == keys.sorted(), "Unexpected task IDs")
    }
}
```

A regular `assert` is disabled under `-O`, so the probe uses `precondition`. The loop reports a failed check and continues with the next optimization level.

```bash
swiftc --version
for flag in -Onone -O -Osize; do
    echo "$flag"
    swiftc -parse-as-library "$flag" Probe.swift -o probe || exit 1
    ./probe || echo "exit $?"
done
```

## Return the tuple from one place

This example already maps every failure to `nil`. Replace just the `group.addTask` block below. If callers need to distinguish errors, keep that information instead of using `try?`.

```swift
group.addTask {
    return (key, try? await fetch(key))
}
```

## Results

I compiled and ran both versions with Swift 6.4.4 on Linux x86_64.

| swiftc | `do/catch` | `try?` |
| --- | --- | --- |
| `-Onone` | `[17, 29]` | `[17, 29]` |
| `-O` | `[0, 0]` | `[17, 29]` |
| `-Osize` | `[0, 0]` | `[17, 29]` |

The probe stops on `[0, 0]` because of the explicit `precondition`. Without that check, the app could keep using the wrong IDs.

## Why the first field disappears

[Swift issue #94708](https://github.com/swiftlang/swift/issues/94708) reports the same symptom with Apple Swift 6.3.3. The analysis in that thread traces it to LLVM’s dead store elimination pass. The pass missed a coroutine exit path and removed the store that wrote the first field of the tuple.

[The LLVM fix](https://github.com/llvm/llvm-project/pull/238017) has landed upstream. Check whether your own toolchain includes it. This example only establishes what happened with this particular return type, control flow and compiler build.

## Catch it in CI

- Record `swiftc --version` and the optimization flag used by the Release build.
- Both versions return two items. Compare the sorted IDs to catch duplicates and missing values that a count check would miss.
- Run each flag in a separate CI job. Remove the diagnostic loop’s `|| echo` so a failed `./probe` fails the job.
- If the caller needs the error, consider moving error handling into a separate function as described in [Swift issue #93118](https://github.com/swiftlang/swift/issues/93118). Run the same regression test against your revised implementation.
