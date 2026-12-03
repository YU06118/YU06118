---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 23092b3149b4b3ae54bcdc5d4082758e_005c524fee6811f1a20652540072b1e8
    ReservedCode1: wXQKK3wEed7I0OqhRUD/EmD9GM/vZ0viM663K1fYfXvssyaXa8hrcpmcDXddpzykZa/w+7QjSYDOb+UHadIZBHZHpOOg+z0cKiNGJNO7w/nZr+x7SZQwHDpJ7uX7HdsiF3hZgiTUzDVj9eVzCCWp4Ik3NA+P29tMP0cRbnV0yhfjWQ890FEDV0Oo7cg=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 23092b3149b4b3ae54bcdc5d4082758e_005c524fee6811f1a20652540072b1e8
    ReservedCode2: wXQKK3wEed7I0OqhRUD/EmD9GM/vZ0viM663K1fYfXvssyaXa8hrcpmcDXddpzykZa/w+7QjSYDOb+UHadIZBHZHpOOg+z0cKiNGJNO7w/nZr+x7SZQwHDpJ7uX7HdsiF3hZgiTUzDVj9eVzCCWp4Ik3NA+P29tMP0cRbnV0yhfjWQ890FEDV0Oo7cg=
---

# 电子信息类在校生，在做能装到别人机器上的东西

现在手上两件事：让「简记」真正上线，让「批量解压控制台」变成一个陌生人敢依赖的工具。

今年想做成的一件事：有一个仓库，被不认识的人搜到、用上，并留下第一个 issue。

常用：Python / Tauri v2 / 微信小程序 / Windows 桌面打包

---

## 简记 · 家庭记账，四端同步

家庭场景记账工具。微信小程序为主端，桌面与移动端共用一套数据模型。

| 平台 | 版本 | 状态 |
|---|---|---|
| 微信小程序（主端） | v1.0.3 | 待提审 |
| Windows | v0.2.0 | 正式版，minisign 验签热更新 |
| macOS | v0.1.8 | 正式版，Intel / Apple Silicon 双架构 |
| Android | v1.0.3 | debug APK，CI 出 arm64 |

[四端总导航与下载 →](https://github.com/YU06118/jianji)

<!-- 截图待补：assets/jianji-01.png 上传后改为 ![简记界面](./assets/jianji-01.png) -->

---

## 批量解压控制台 · 桌面 / Web / CLI 三形态共用同一个引擎

递归扫描目录，自动识别格式、自动归组数字分卷、自动尝试候选密码，结束时输出按原因码分组的汇总。零第三方依赖。

```powershell
python batch_extract.py --input-dir "D:\packs" --output "D:\out"
```

不想碰命令行也可以：双击 `批量解压控制台.exe` 走桌面窗口，或 `start.bat` 起本地 Web 页面。

支持 zip / tar.gz / tar.bz2 / tar.xz / gz / 7z / rar / 数字分卷 / AES 加密 ZIP。两阶段安全落盘，失败不留半成品；包内绝对路径、`..`、盘符、符号链接一律拦截。

[batch-extractor →](https://github.com/YU06118/batch-extractor)

---

## 正在做

- 2026-12 · 仓库治理：license、topics、归档测试仓
- 2026-12 · 简记小程序提审
- 2027-01 · 拆 batch-extractor 的 76KB 单文件，补测试与 CI
*（内容由AI生成，仅供参考）*
