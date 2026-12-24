# Stash 去广告覆写

给 Stash 用的去广告覆写（.stoverride），和 Shadowrocket 模块分开维护：小火箭版在 [shadowrocket-modules](https://github.com/Caryao/shadowrocket-modules)。

装前开 HTTPS 解密并信任证书，否则不生效；广告还在就卸载重装 App。

覆写 → + → 从 URL 安装

| 模块 | 链接 |
| --- | --- |
| 汽水音乐 | `https://raw.githubusercontent.com/Caryao/stash-overrides/main/qishui.stoverride` |

## 说明

<details>
<summary>汽水音乐</summary>

去开屏、弹窗、播放器推广和歌曲页视频推广，精简首页和我的页面。

广告还在就卸载重装汽水。
</details>

<details>
<summary>通用注意</summary>

- 需要开 HTTPS 解密（MITM）并信任证书，否则不生效。
- 关覆写：覆写列表左滑禁用。
</details>

来源：[iKeLee](https://github.com/QingRex/LoonKissSurge)，版权归原作者。
