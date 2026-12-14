# Swift DSA Handbook

A one-page, printable handbook for learning **data structures and algorithms in Swift**, built to work like a PDF you can also tick off as you go.

**Live site:** https://ashwinair.github.io/swift-dsa/

## What's inside

- **Learn Swift: topic by topic.** 24 language topics in reading order, each linked to Apple's official documentation ([The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/) and the [Swift standard library](https://developer.apple.com/documentation/swift/)).
- **16 DSA chapters.** Swift essentials, Big-O, arrays and strings, hashing, stacks and queues, linked lists, sorting, binary search, trees, heaps, graphs, backtracking, dynamic programming, greedy and intervals, tries, and bit manipulation. Each chapter has:
  - a **"Spot it"** box with the question wordings that point to the pattern
  - notes, tips and common Swift gotchas
  - Swift templates you can copy, all compile-checked with `swiftc`
  - "Check yourself" questions with hidden answers
  - links into the [Swift Algorithm Club](https://github.com/kodecocodes/swift-algorithm-club)
  - a practice list
- **178 practice problems.** The full **Blind 75**, plus 103 extras in the style of Striver's SDE sheet. Each links to LeetCode and has a difficulty tag and a hint you can open.
- **Cheat sheet: what to use when.** Input size → target complexity, question wording → pattern, input type → technique, and the cost of common Swift operations. It also has an interview routine and an edge-case checklist.
- **Paste kit.** `Queue`, `Heap`, `UnionFind`, `Trie`, `lowerBound` and grid helpers. The Swift standard library doesn't include these.
- **Problem tracker.** Search and filter by list, topic, difficulty, unsolved, ★ revisit, or "has notes".
- **10-week study plan** and a list of free resources.
- **Light, dark or auto theme**, plus **Save as PDF** (all hints and answers are expanded in print).

## Your progress stays in your browser

Your progress is stored only in your browser's `localStorage`:
- solved ticks and the date you solved each problem
- ★ revisit marks
- per-problem notes
- Swift-topic ticks
- your theme choice

Nothing is sent to a server, and other visitors see their own empty copy.

Clearing site data, using a private window, or switching browsers or devices starts empty. Use **Download backup** in the Problem Tracker to save a `.json` file, and **Restore backup** to load it anywhere.

## Run it locally

It's a single self-contained `index.html` with no build step and no dependencies. Open it in any modern browser:

```bash
open index.html
```

Or serve it locally (this also works with progress saving):

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploying

GitHub Pages serves `index.html` from the `main` branch, so pushing to `main` updates the live site in about a minute.

## Credits

- Problem lists: [Blind 75](https://leetcode.com/discuss/general-discussion/460599/blind-75-leetcode-questions), and [Striver's SDE sheet](https://takeuforward.org/interviews/strivers-sde-sheet-top-coding-interview-problems/) as the inspiration for the extras.
- Deeper reading: [Swift Algorithm Club](https://github.com/kodecocodes/swift-algorithm-club) by Kodeco.
- Swift reference: [docs.swift.org](https://docs.swift.org/swift-book/) and [Apple Developer Documentation](https://developer.apple.com/documentation/swift/).

Problems link to [LeetCode](https://leetcode.com). Six Blind 75 problems need LeetCode Premium. They're marked in the tracker, and free versions exist on NeetCode and LintCode.
