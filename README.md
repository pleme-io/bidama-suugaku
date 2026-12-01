# bidama-suugaku

suugaku (数学): mathematics — numbers worked over as a discipline. Its levels: `toukei` (統計, descriptive statistics), `kumiawase` (組み合わせ, combinatorics), `gyouretsu` (行列, vectors and matrices), `tokumei` (匿名, anonymity), `ryouiki` (領域, region), `kinji` (近似, approximation)

suugaku (数学): a blue bidama: mathematics — numbers worked over as a discipline. Its levels

## Use

In a project's Bluefile:

```
source("bidama-suugaku", "github:pleme-io/bidama-suugaku", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("suugaku", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/suugaku/suugaku.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/suugaku` with its history.
