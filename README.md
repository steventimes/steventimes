<p>
<a href="https://steventimes.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/hero-dark-compact.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/hero-light-compact.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Steven Yang. Systems research and developer tools. Visit my website.">
  </picture>
</a>
</p>

I'm **Hongchen (Steven) Yang**, a computer science student at **Brandeis University**.

[Website](https://steventimes.github.io/) · [Research](https://steventimes.github.io/#research) · [Résumé](https://steventimes.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/hongchen-yang-3803b4294/) · [Gmail](mailto:stevenyang0316@gmail.com)

## Selected work

### [fpstreams](https://github.com/steventimes/fpstreams)

Filter paid orders, calculate revenue, and summarize results by region with a
lazy Python pipeline. Rust kernels are available for supported operations.

**Python · Rust** · [Install from PyPI](https://pypi.org/project/fpstreams/) · [Read the docs](https://steventimes.github.io/fpstreams/) · [Try the playground](https://steventimes.github.io/fpstreams/playground/)

```sh
python -m pip install fpstreams==2.5.0
```

```python
from fpstreams import agg, col, flow

orders = [
    {"region": "eu", "status": "paid", "price": 12, "quantity": 2},
    {"region": "us", "status": "paid", "price": 20, "quantity": 1},
    {"region": "eu", "status": "cancelled", "price": 99, "quantity": 1},
    {"region": "eu", "status": "paid", "price": 8, "quantity": 3},
]
summary = (
    flow(orders)
    .filter(col("status") == "paid")
    .with_columns(revenue=col("price") * col("quantity"))
    .group_by("region")
    .aggregate(orders=agg.count(), revenue=agg.sum("revenue"))
    .sort_by("region")
    .to_list()
)
print(summary)
# [{'region': 'eu', 'orders': 2, 'revenue': 48},
#  {'region': 'us', 'orders': 1, 'revenue': 20}]
```

The [XERJ Corpus Hub](https://hub.xerj.org/contributors/steventimes) lists a [pinned fpstreams source snapshot](https://hub.xerj.org/corpus/steventimes--fpstreams) with instructions for local indexing.

### [Jupyter Notebook Git Marks](https://github.com/steventimes/git-for-jupyterNotebook)

**See what changed without leaving your notebook.** Git marks inside
VS Code's native notebook editor identify added, modified, and deleted lines,
including edits you haven't saved yet.

**TypeScript · VS Code** · [Get the extension](https://marketplace.visualstudio.com/items?itemName=StevenYang0316-5274.notebook-git-gutter) · [View source](https://github.com/steventimes/git-for-jupyterNotebook)

### [Dependency Checker](https://github.com/steventimes/dependency-checker)

**Trace dependencies from declarations to source usage.** Inspect declared
packages, locked versions, and usage evidence through a CLI, MCP server, or agent
skill. Scans parse repository files without running the target project's code.

**Python · MCP** · [Set up for a coding agent](https://github.com/steventimes/dependency-checker#use-with-a-coding-agent) · [View source](https://github.com/steventimes/dependency-checker)

### [Soccer Analytics](https://github.com/steventimes/soccer-analytics)

**Explore football data and compare models on historical holdouts.** Research covers
matches, teams, and players, with reproducible examples that keep training and
evaluation periods separate. These examples do not establish readiness for
prospective prediction.

**Python · Machine learning** · [Explore research results](https://github.com/steventimes/soccer-analytics/blob/main/results/README.md) · [Reproduce examples](https://github.com/steventimes/soccer-analytics/blob/main/REPRODUCING.md)

## Storage systems research

I lead the FluidLSM evaluation of LLM-based RocksDB tuning under faculty
supervision, working with PhD researchers. I made compaction settings
configurable in C++ and contributed benchmark scripts to compare LSM layouts
across workloads, measuring throughput and latency.

[Explore my research](https://steventimes.github.io/#research) · [All repositories](https://github.com/steventimes?tab=repositories) · [Get in touch](mailto:stevenyang0316@gmail.com)
