<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./art/night-small.svg">
  <source media="(max-width: 600px)" srcset="./art/day-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./art/night.svg">
  <img src="./art/day.svg" width="100%" alt="Xinjian Yi — a little green explorer overlooks a mountain lake.">
</picture>

### Self-Regression-Test

A search agent ranks the right answer first but lists another passage twice. We built **[SRT](https://xinjian-yi.github.io/SRT/)** to catch regressions like this by turning past runs into tests for skill updates.

[Paper](https://arxiv.org/abs/2611.36802) &nbsp; · &nbsp; [Code](https://github.com/xinjian-Yi/SRT) &nbsp; · &nbsp; [Demo](https://xinjian-yi.github.io/SRT/method-figure.html) &nbsp; · &nbsp; [Film](https://xinjian-yi.github.io/SRT/#film)

### Open source & notes

**[DeerFlow](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+author%3Axinjian-Yi)** &nbsp; My patches for the CLI, tool previews, Feishu, and DingTalk.

**[Systems notebook](https://xinjian-yi.github.io/)** &nbsp; Measure DNS lookup, connection time, and time to first byte.
