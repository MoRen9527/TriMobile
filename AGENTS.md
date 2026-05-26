# TriMobile Agent Rules

## Module Role

- TriMobile 预留为本地域移动端模块。
- 当商业模式涉及移动端触达、移动端本地域体验、与 Triavatar 协作的入口形态时，需要考虑本模块。

## Current Status

- 当前仓库为空目录，占位中。
- 在真实代码、README 或架构草案出现前，所有能力都应标记为 `待初始化`。

## Strategy Delegation

- 总商业模式、当前商业实验、TriMobile 是否应进入当前路径，先咨询 `TriMetaverse/BusinessStrategy`。

## Current Registries

- `TriMobileBusinessStrategyRegistry`
- `TriMobileProductRegistry`
- `TriMobileCodeRegistry`

当前 registry agent canonical discovery 位于 `TriMobile/.github/agents/`。同名中央 discovery 文件不应在 `TriMetaverse/.github/agents/` 并行保留；中央只通过 manifest 和 registry closeout 工作流路由本模块 registry。

## Update Discipline

- 禁止虚构 API、界面、进度或代码结构。
