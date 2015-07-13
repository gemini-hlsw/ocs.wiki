This document contains initial thoughts about changes to the sequence model and the impact they could have on the UI.  The ideas are still pretty rough but the hope is that this will provide a starting point for discussing and defining our goals.

* _Flatten_ the entire sequence hierarchy into a single node.

* Combine instrument, obslog, sequence, and at least part of the seqexec UI into a "Sequence" node.

* Allow multiple sequence nodes per observation.

![flattened.png](seqModelGoals/flattened.png)

* Internally each sequence becomes a simple list of steps, so there is no need to generate it every time it is needed.  The UI will be a challenge.
