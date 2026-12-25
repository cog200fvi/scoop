# scoop

[![Tests](https://github.com/cog200fvi/scoop/actions/workflows/ci.yml/badge.svg)](https://github.com/cog200fvi/scoop/actions/workflows/ci.yml) [![Excavator](https://github.com/cog200fvi/scoop/actions/workflows/excavator.yml/badge.svg)](https://github.com/cog200fvi/scoop/actions/workflows/excavator.yml)

Scoop bucket，Excavator 每 4 小时自动检查上游新版。

## 使用

```pwsh
scoop bucket add <bucket> https://github.com/cog200fvi/scoop
scoop install <bucket>/<app>
scoop update <app>
```

每个应用的注意事项见对应 manifest 的 `notes`，或运行 `scoop info <bucket>/<app>`。
