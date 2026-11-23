# simple-tree-walk

Prune-aware, depth-first, deterministically ordered traversal of plain JavaScript tree objects.

## Usage

```js
import { walk } from 'simple-tree-walk';

const tree = {
  name: 'root',
  children: [
    { name: 'beta', prune: true, children: [{ name: 'hidden' }] },
    { name: 'alpha', children: [{ name: 'leaf' }] }
  ]
};

walk(tree, (node) => console.log(node.name));
// root
// alpha
// leaf
// beta
```

## Why

Directory trees need a traversal order that is stable across runs and platforms. This library walks a tree of `{ name, children?, prune? }` nodes in depth-first preorder, sorting the children of each node by `name` so that two runs over the same tree produce identical sequences. A node with `prune: true` is visited but its subtree is skipped, which mirrors the directory use case where a single entry is recorded but not descended into.

The one interpretation chosen: the decision to descend is governed by `shouldVisit`, which returns true only when `children` is defined (an array, possibly empty) and `prune` is not `true`. A node with no `children` property is treated as a leaf and is never descended into, regardless of `prune`.

## Edge cases

- Siblings are sorted by `name` using a plain less-than comparison on strings. Identically named siblings keep their original relative order because the sort comparator returns 0, and `Array.prototype.sort` is stable in modern engines.
- The `children` array is never mutated; `sortChildren` returns a fresh sorted copy.
- An empty `children: []` array is a valid subtree that simply contributes no descendants — the node itself is still visited.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

