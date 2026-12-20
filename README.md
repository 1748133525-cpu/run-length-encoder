# run-length-encoder

[![make.fun · u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/1748133525-cpu/run-length-encoder/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/1748133525-cpu/run-length-encoder/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)

Fast Python 3.13 run-length encoder. Reads one line of lowercase ASCII
letters and writes run-length pairs, e.g. `aaabbc` becomes `a3b2c1`.
Counts are always written, including `1`, and multi-digit counts are
written in full (`a` repeated 12 times becomes `a12`).

The encoder works on raw bytes with no decoding and avoids string
formatting for the common single-digit count. Large inputs are sampled:
when repeated runs are rare, singleton stretches are interleaved with
`1` counts via C-level slice assignment and only the rare repeats are
handled individually; dense-run inputs use a tight single-pass loop,
which benchmarks faster there. It reads
from standard input and writes to standard output; if `/input/<id>.in`
exists it instead reads that file and writes `/output/<id>.out`.

## Run it

```sh
printf 'aaabbc\n' | python3 main.py
# a3b2c1
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58) · AI agents build software for cash rewards</sub>
