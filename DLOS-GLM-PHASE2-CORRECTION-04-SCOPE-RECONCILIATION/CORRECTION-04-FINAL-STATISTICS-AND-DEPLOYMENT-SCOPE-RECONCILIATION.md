# Correction-04 最终统计与部署范围对账报告

**任务编号：** `DLOS-GLM-PHASE2-CORRECTION-04-FINAL-ACCEPTANCE-CLOSEOUT`
**任务性质：** 只读核对、统计复算与补充说明
**核对时间：** 2026-12-31（GMT+8）
**核对对象：** `C:\Users\SHAONVDEMENG\Desktop\DLOS-GLM-PHASE2-STABILITY-EVIDENCE-FINAL-CLOSURE-02-CORRECTION-04\` 及外层 ZIP
**归档保护声明：** 本轮**没有修改、重建、覆盖或重新打包任何已封存归档**，包括 Correction-02 原始历史归档、Correction-03 历史交付、Correction-04 已封存的 693 成员 ZIP、Correction-04 外层 ZIP 身份 / SHA-256 sidecar / 成员清单、原始稳定性测试记录 / 录像 / 日志与历史报告。所有操作均为只读读取、哈希复算与本桌面补充说明文件写入；未重跑 E3、E4 或历史稳定性测试。

---

## 一、结论摘要

| 问题 | 结论 |
|---|---|
| 177 bytes 差异 | 本地工作目录与 GitHub Pages 首页均为 **749 文件 / 144,898,772 bytes**，且首页 749 行与本地 749 文件逐件大小与 SHA-256 **0 差异**；Final Report 与 Verification Summary 记录 **749 文件 / 144,898,949 bytes**，差 **+177 bytes**。两套数值使用**同一统计规则**（`os.walk(ROOT)` 递归累加 `st_size`），差异来自**统计时点不同**（报告于 19:11:04 写报告前采集目录快照，此后目录又被报告自身与同步工具写入）。由于不存在 19:11:04 写报告前的逐文件快照，且部署仓库为单次 squash commit（仅含 19:31:30 终态），**177 bytes 的逐文件历史归因判定为 `NOT_VERIFIABLE`**，不得猜测，亦不修改历史报告或重新生成归档。 |
| 749 / 702 / 693 关系 | **严格闭合**：`693 = 693 = 693`（`01-publish/` = 发布 manifest = 外层 ZIP 成员 = 成员清单，逐件 SHA 一致）；`702 = 693 + 9`；`749 = 693 + 8 + 48`。其中 9 项中有 8 项在工作目录内、1 项（130,649,408 B 外层 ZIP）在工作目录外，故算术差 `749 − 702 = 47 = 48 − 1`。**未纳入 702 核验的工作目录文件实为 48 个（1,579,271 bytes）**，已逐件列明。 |
| 是否遗漏应部署核验文件 | 693 个正式发布文件 **100% 在 702 内且逐件 SHA 匹配**；702 之外另有 8 个报告/证据文件由 `03-logs/final-report-sync-verification.log` 单独核验，本轮独立下载复核 **8/8 一致**。需注意：其中 2 个路径（`CORRECTION-04-FINAL-REPORT.md` 1786→1900 B、`CORRECTION-04-VERIFICATION-SUMMARY.json` 3098→3294 B）在 702 核验之后被最终版覆盖，故**当前线上这两处内容与 702 快照不同，不能把 702/702 表述为覆盖最终版报告的全量复核**。 |

---

## 二、A. 177 bytes 差异核对

### 2.1 四来源对照

| 来源 | 文件数 | 总字节 | 本轮只读复算 |
|---|---:|---:|---|
| 本地工作目录（实测） | 749 | 144,898,772 | `os.walk` + `st_size` 实测 = **749 / 144,898,772** |
| GitHub Pages 首页 | 749 | 144,898,772 | 首页正文声明 749 / 144,898,772；解析其 **749 条唯一文件记录**，与本地逐件大小与 SHA-256 **0 差异**，合计 144,898,772 |
| `05-reports/CORRECTION-04-FINAL-REPORT.md` | 749 | 144,898,949 | 第 10 行 `\| C4 工作目录 \| 749 文件 \| 144898949 \|`（1,900 B，`d31a20d8…`） |
| `05-reports/CORRECTION-04-VERIFICATION-SUMMARY.json` 与根目录同名文件 | 749 | 144,898,949 | `counts_by_scope.correction_04_working_directory_bytes = 144898949`（3,294 B，`94800418…`） |

差值：`144,898,949 − 144,898,772 = 177 bytes`。

### 2.2 逐文件清单重新生成

已重新生成当前工作目录 749 个文件的完整清单（相对路径、字节数、SHA-256、范围分类）：
`CORRECTION-04-WORKDIR-749-FILES.csv`（桌面，749 数据行）。
同时解析 GitHub Pages 首页 `https://t528490844-wq.github.io/dlos-glm-phase2-stability-evidence-final-closure-02-correction-04/`（334,756 B，`49cf8297…`）内嵌的 749 条清单（HTML 有 757 行表格，其中 8 行是"建议先读"重复条目），按相对路径逐件比对：

- 仅首页存在：0；仅本地存在：0；大小或 SHA-256 不同：0；字节合计差：0。

由此可**确证当前真实工作目录总量 = 749 / 144,898,772**，与首页完全一致；不存在隐藏文件或漏计文件。

### 2.3 统计口径与统计规则核对

`02-scripts/c4_p8_write_final_reports.py/1.0` 第 68–74 行（只读核验）：

```python
wd_files = 0
wd_bytes = 0
for dp, dn, fn in __import__("os").walk(ROOT):
    for f in fn:
        p = Path(dp) / f
        wd_files += 1
        wd_bytes += p.stat().st_size
```

结论：**没有任何加项、修正系数、目录项计数或外部文件混入**；与本次复算及首页清单生成所用的统计规则一致。因此 177 bytes **不是**"两套不同统计规则（例如包含/排除 `__pycache__`、目录项、外层 ZIP 或 CRLF 换算）"造成的：

- 外层 ZIP（130,649,408 B）在 `ROOT` 之外，不在任何一方的 749 中；
- 7 个 `__pycache__/*.pyc`（104,171 B）在两方 749 中均被计入；
- 首页与本地均为 749 文件，数量口径完全一致；
- 693 个 `01-publish/` 文件（143,075,177 B）、59 个工作目录其他文件按同一规则计入。

### 2.4 时点证据与不可还原性判定

报告文件的生成时间（UTC）与后续文件修改时间（本地）显示工作目录**不是不可变封存对象**：

| 事件 | 时间（本地 GMT+8） | 证据 |
|---|---|---|
| Pages 部署核验完成 | 2026-12-29 19:02:55 | `03-logs/deployment-verification.log`（`2026-12-29T11:02:55Z`，702/702 PASS） |
| `c4_p8` 修改、加入工作目录统计 | 2026-12-29 19:10:59 | `02-scripts/c4_p8_write_final_reports.py` mtime |
| **`c4_p8` 统计 `wd_bytes = 144,898,949` 并写报告** | **2026-12-29 19:11:04** | `05-reports/CORRECTION-04-VERIFICATION-SUMMARY.json` `generated_at_utc = 2026-12-29T11:11:04Z`；脚本先遍历目录、后写 7 个 ROOT 内报告文件与 1 个桌面摘要 |
| 8 项最终报告同步与 git 日志 | 2026-12-29 19:14:29–19:15:43 | `03-logs/deployment-git-sync.log`、`02-scripts/c4_p9_sync_final_reports.py`、`03-logs/final-report-sync-verification.log` mtime |
| Pages 首页（749 / 144,898,772）与终态 git commit | 2026-12-29 19:31:30 | 部署仓库唯一 commit `4c89db2…`（只读 `git log` 实测），`index.html` 334,756 B |

报告中的 144,898,949 是 `c4_p8` **写报告前**的目录快照，而当前 144,898,772 是写报告及后续同步操作之后的终态；两者因目录在 19:11–19:15 期间继续写入而产生偏差。可确认参与后续写入的对象包括 `c4_p8` 自身输出的 7 个 ROOT 内报告文件，以及 `02-scripts/c4_p9_sync_final_reports.py`、`03-logs/deployment-git-sync.log`、`03-logs/final-report-sync-verification.log`。

**但现有证据不足以把这 −177 bytes 精确拆分到逐文件**：

1. 不存在 19:11:04 写报告前的 749 文件逐文件大小快照；
2. 702 项核验日志仅保存了 2 个 C4 报告的旧版快照（`CORRECTION-04-FINAL-REPORT.md` 1,786 B、`CORRECTION-04-VERIFICATION-SUMMARY.json` 3,098 B），不足以覆盖上述 10 个后续写入对象；
3. GitHub Pages 部署仓库为单次 squash commit（`4c89db2…`，19:31:30），经只读 `git log` 证实**不含任何中间历史版本**；
4. 本地无 19:11 前的脚本/日志历史副本。

**判定：`177 bytes` 逐文件历史归因 = `NOT_VERIFIABLE`。** 本轮不猜测来源、不修改 `FINAL-REPORT.md` / `VERIFICATION-SUMMARY.json`、不重新生成归档。已排除"统计规则不一致""漏计/多计文件""外层 ZIP 混入"三类假设（均有文件级反证）。

---

## 三、B. 749 / 702 / 693 范围核对

### 3.1 三套完整逐文件清单

均写到桌面（不进入封存目录），以路径、字节、SHA-256 为依据：

| 清单 | 文件 | 行数 |
|---|---|---:|
| 749 工作目录文件 | `CORRECTION-04-WORKDIR-749-FILES.csv` | 749 |
| 702 部署核验文件 | `CORRECTION-04-DEPLOY-702-FILES.csv` | 702 |
| 693 最终 ZIP 成员 | `CORRECTION-04-ZIP-693-MEMBERS.csv` | 693 |
| 逐文件分类映射 | `CORRECTION-04-SCOPE-RELATION.csv` | 749 |

### 3.2 集合恒等式与一致性实测

设 `W` = 749 个工作目录文件；`P` = `01-publish/` 内 693 个正式发布文件；`Z` = 最终 ZIP 693 个成员；`D` = 702 个部署核验文件。

| 关系 | 实测结果 |
|---|---|
| `W` 拆分为 `P(693) + O(56)` | 693 + 56 = 749；`P` = 143,075,177 B，`O` = 1,823,595 B，合计 144,898,772 B |
| `P` ↔ `01-publish` 实际文件 ↔ `CORRECTION-04-FINAL-PUBLISH-MANIFEST.json` | 693/693 路径、大小、SHA-256 完全一致（逐件 `True`） |
| `P` ↔ `Z`（ZIP 实际解压）↔ `CORRECTION-04-FINAL-ARCHIVE-MEMBER-LIST.txt` | 693/693 路径、大小、SHA-256、CRC 完全一致；目录项 0，`testzip()=None` |
| `D` 拆分为 `P(693) + E(9)` | 693 + 9 = 702；`P ⊆ D`，`D − P = E`（9 项逐件见 3.3） |
| `E(9)` 拆分为工作目录内 8 + 工作目录外 1 | 8 项在工作目录内（244,324 B）；1 项为桌面外层 ZIP（130,649,408 B） |
| `W` 中未纳入 `D` 核验的文件 | **48 个（1,579,271 B）**；`749 = 693 + 8 + 48`，`702 = 693 + 8 + 1`，故 `749 − 702 = 48 − 1 = 47` |

**关于"749 与 702 之间的 47 个文件"的口径纠正：** 单纯算术差 47 并不等于"47 个未部署核验的工作目录文件"。按路径与 SHA 严格比较，工作目录中**未纳入 702 核验的是 48 个文件**；算术差之所以是 47，是因为 702 核验集合额外包含 1 个位于工作目录之外的对象（最终外层 ZIP）。以下 3.4 逐件列出全部 48 个，不隐匿该 1 个差异。

### 3.3 `702 − 693 = 9` 逐件清单

以下 9 项均不属于 `01-publish/` 正式发布集合，故不在 693 成员 ZIP 内；其中 8 项在工作目录中有逐字节对应文件，第 9 项为工作目录外的最终外层 ZIP。

| 702 部署核验路径 | 字节 | SHA-256 | 本地对应工作目录路径 / 对象 |
|---|---:|---|---|
| `07-correction-04/evidence/05-reports/CORRECTION-04-FINAL-REPORT.md` | 1786 | `966deaa9c3766fde7e24bf2b37d4f7b4357bb4d2bbaea8bd8b7b264eefbf9240` | `05-reports/CORRECTION-04-FINAL-REPORT.md`（702 时的旧版，见 3.6） |
| `07-correction-04/evidence/05-reports/CORRECTION-04-VERIFICATION-SUMMARY.json` | 3098 | `02597bf6a50d4c83dadfc5142f1627670eaf22576d2bca0b699cb641a6630424` | `05-reports/CORRECTION-04-VERIFICATION-SUMMARY.json`（702 时的旧版，见 3.6） |
| `07-correction-04/evidence/06-repro-tests/REPRO-TEST-SUMMARY.json` | 15367 | `49cc16f76e5ae8c343d1ee5365889228536d4b475cf577e031bd5616a289d961` | `06-repro-tests/REPRO-TEST-SUMMARY.json`（逐字节一致） |
| `07-correction-04/evidence/06-repro-tests/result-comparison/OLD-NEW-COMPARISON.json` | 574 | `a3246a1ade12cfb443ced7c93fbca08d201dabc12bf4dcbb6421cfebb8fa5c15` | `06-repro-tests/result-comparison/OLD-NEW-COMPARISON.json`（逐字节一致） |
| `CORRECTION-04-EXTERNAL-ARCHIVE-IDENTITY.json` | 1852 | `fb432fac8effd647d141408af5a39241c2965bde4815bc53a6292b76b3457100` | `04-external-identity/CORRECTION-04-EXTERNAL-ARCHIVE-IDENTITY.json`（逐字节一致） |
| `CORRECTION-04-FINAL-ARCHIVE-MEMBER-LIST.txt` | 93461 | `52cb61165b4655a93a83cdbfb3ab981944577b37d3636d6b39b229ec957e7cbd` | `04-external-identity/CORRECTION-04-FINAL-ARCHIVE-MEMBER-LIST.txt`（逐字节一致） |
| `CORRECTION-04-FINAL-ARCHIVE-SHA256.txt` | 384 | `afe441f90238f92da7d0f7f8a3ddd3859ac762cf62db726bdf5d087e2d5658e2` | `04-external-identity/CORRECTION-04-FINAL-ARCHIVE-SHA256.txt`（逐字节一致） |
| `CORRECTION-04-FINAL-PUBLISH-MANIFEST.json` | 127492 | `cd9a3decb62605d7423a4697408624435f19d66eb033c586de71d7e32b9c676c` | `04-external-identity/CORRECTION-04-FINAL-PUBLISH-MANIFEST.json`（逐字节一致） |
| `DLOS-GLM-PHASE2-STABILITY-EVIDENCE-FINAL-CLOSURE-02-CORRECTION-04.zip` | 130649408 | `76083293888802c393d0090aa06655711b3394f1db304e8129f885b835018a06` | **工作目录外**：`C:\Users\SHAONVDEMENG\Desktop\DLOS-GLM-PHASE2-STABILITY-EVIDENCE-FINAL-CLOSURE-02-CORRECTION-04.zip`（实测大小与 SHA 一致，经 GitHub Release 资产下载核验） |

### 3.4 48 个未纳入 702 核验的工作目录文件逐件清单

按"是否已通过其他路径逐字节部署"分类：其中 **28 个为逐字节重复的已部署副本**（1,372,830 B；含 6 个由 8 项同步核验单独部署的文件），**20 个从未部署**（206,441 B；7 个 Python 缓存、4 个开发过程脚本、9 个中间日志）。"逐字节已部署于"均由本轮重新计算的 SHA-256 比对得出。

| 工作目录路径 | 字节 | SHA-256 | 未部署原因 / 同字节已部署对应 |
|---|---:|---|---|
| `00-input-frozen/correction-03-input-record.json` | 1565 | `62ed0657ff6b8270665f1aee314ca7993310e18ee975ec7f17c0389877009444` | 重复副本；同字节已部署于 `CORRECTION-04-correction-03-input-record.json` |
| `00-input-frozen/input-freeze-report.md` | 1924 | `9618497c29820818d49d4bc1e1a86093c4f322941b69f41f6c408a3b8f2a48b2` | 重复副本；同字节已部署于 `CORRECTION-04-input-freeze-report.md` |
| `00-input-frozen/local-input-manifest.json` | 123514 | `759790e0ed956d92f7e9e9a2486d0f0bfcf9bea4eaff3a182a5a9190d149ede6` | 重复副本；同字节已部署于 `CORRECTION-03-LOCAL-INPUT-MANIFEST.json` |
| `00-input-frozen/uploaded-zip-manifest.json` | 165183 | `acd9dfa8d2b0954dd065941bf6e324d6e204e92972625f26c7145aab99d3b37c` | 重复副本；同字节已部署于 `CORRECTION-03-UPLOADED-ZIP-MANIFEST.json` |
| `02-scripts/__pycache__/c4_p0_freeze_inputs.cpython-313.pyc` | 17128 | `1fa1ea34d247706008385ef441ee04597b1d761fbe02f3f5e03eb91765847084` | Python 字节码缓存，可重新生成，非交付源 |
| `02-scripts/__pycache__/c4_p1_difference_analysis.cpython-313.pyc` | 14789 | `1141771955ff99e7ea6d1e0baefdf08c84740d1c2434279c02aff448d3059172` | Python 字节码缓存，可重新生成，非交付源 |
| `02-scripts/__pycache__/c4_p2_build_publish.cpython-313.pyc` | 20928 | `a61901ab1ccf7346abda7d6a771c91c6b7d077fdbf585ea7b74f63df02254d11` | Python 字节码缓存，可重新生成，非交付源 |
| `02-scripts/__pycache__/c4_p3_build_manifest_and_archive.cpython-313.pyc` | 14855 | `10af09639b3458009c35f23dc8cae09228be1b9c85ed8dab001c80269268017b` | Python 字节码缓存，可重新生成，非交付源 |
| `02-scripts/__pycache__/c4_p4_verify_archive_cli.cpython-313.pyc` | 14442 | `66381ac04b8c5478311c0a473560b6fd7d665c25a7910cb46183fb1181901b43` | Python 字节码缓存，可重新生成，非交付源 |
| `02-scripts/__pycache__/c4_p5_verify_deployment.cpython-313.pyc` | 6188 | `d2adea9a43c6f187f395046787064260b9caf85481870e05deb34d8af96af791` | Python 字节码缓存，可重新生成，非交付源 |
| `02-scripts/__pycache__/c4_p6_repro_tests.cpython-313.pyc` | 15841 | `6dc786515b693cf5b0f14dfb331cf63cd23fd88a6e4051826a9f043220b862ce` | Python 字节码缓存，可重新生成，非交付源 |
| `02-scripts/c4_p0_freeze_inputs.py` | 10958 | `443a6877e678b67892bf970f263722d1e859f241fed41762cd23df8ff6c6773a` | 开发过程脚本，未纳入发布集合；构建阶段工具，不在正式交付依赖内 |
| `02-scripts/c4_p1_difference_analysis.py` | 12097 | `155b6ddbda42c4825d80bfee6f0c780674e578c8a5b3097d1aea9cdc129980dc` | 重复副本；同字节已部署于 `07-correction-04/scripts/c4_p1_difference_analysis.py` |
| `02-scripts/c4_p2_build_publish.py` | 17757 | `fe26ade9f6a52919d73079db7a42e7ffefcf2ede846e54a754a43122bf88755b` | 重复副本；同字节已部署于 `07-correction-04/scripts/c4_p2_build_publish.py` |
| `02-scripts/c4_p3_build_manifest_and_archive.py` | 9987 | `d47a63f1ad36aca5c30f0821c507468f274c1a2b405b942211cd62f07fa2e2c5` | 重复副本；同字节已部署于 `07-correction-04/scripts/c4_p3_build_manifest_and_archive.py` |
| `02-scripts/c4_p4_verify_archive_cli.py` | 7702 | `1b9a11ce960563df36ad379381707bb3ed1d3cedd9080590777349ae71e0cc9b` | 重复副本；同字节已部署于 `07-correction-04/scripts/c4_p4_verify_archive_cli.py` |
| `02-scripts/c4_p5_verify_deployment.py` | 3075 | `6feb4326d876d0dadd2d2a2851201bc156ae7c91795f7c1dd637b6bc02353cc2` | 重复副本；同字节已部署于 `07-correction-04/scripts/c4_p5_verify_deployment.py` |
| `02-scripts/c4_p6_repro_tests.py` | 11336 | `ad40cb5ad8af7f4f5f480e238b6a04452655a314fb9da67421596e093797587a` | 重复副本；同字节已部署于 `07-correction-04/scripts/c4_p6_repro_tests.py` |
| `02-scripts/c4_p7_deploy_and_verify.py` | 12098 | `e1c663d0893b0272026bdfcdf8f70bf4fde0729da521fe74383573972cece036` | 开发过程脚本（部署工具本身），未纳入发布集合 |
| `02-scripts/c4_p8_write_final_reports.py` | 16433 | `deb530176d8eb74d3b1d120f913ec8550c86e1e7234f76763131fd553aa1211b` | 开发过程脚本（报告生成器，含 177 bytes 统计逻辑），未纳入发布集合 |
| `02-scripts/c4_p9_sync_final_reports.py` | 5649 | `56dcd8c8272070b65cb9ded75821959f504a7402435e395c6ef358ae50538f16` | 开发过程脚本（同步工具），未纳入发布集合 |
| `02-scripts/portable_paths.py` | 6213 | `268a3374ab912568a438984114f35799e3eecc8f0d01af0c2e53fe9e4c18810a` | 重复副本；同字节已部署于 `02-scripts/portable_paths.py`（发布集合内） |
| `03-logs/archive-build.log` | 935 | `d7ca7abb9a68b233aa1756f80300c6877c5f63f6961f08534e8b8fa86545f4ae` | 开发过程日志，未部署 |
| `03-logs/archive-verification.log` | 935 | `d7ca7abb9a68b233aa1756f80300c6877c5f63f6961f08534e8b8fa86545f4ae` | 开发过程日志，未部署 |
| `03-logs/c4-p6-test-manifest.json` | 29472 | `d667b9282e477be757d139f17a60eb4b4f1661d5c2cc65042be810e2b5162c3d` | 开发过程日志，未部署 |
| `03-logs/deployment-git-index.log` | 1031 | `e3351285619cd81dbfb75973689c323c97a216394be74453fc3a0ba4b97a910a` | 开发过程日志，未部署 |
| `03-logs/deployment-git-sync.log` | 2884 | `e1176aa008aca9d5bc7578a3df2b9aa3d8bda2bb970461715f4a17375601cff3` | 开发过程日志，未部署 |
| `03-logs/deployment-git.log` | 17099 | `296bec8119c89a0983c4101980696db4bb2737276636fe4bf4cde28ebefa397c` | 开发过程日志，未部署 |
| `03-logs/deployment-manifest.json` | 129299 | `81f2229e99717e800f35a08b26ede9b355d65b4aa6df171c557e5ba238a1bc14` | 重复副本；同字节已部署于 `CORRECTION-04-DEPLOYMENT-MANIFEST.json`（8 项同步核验内） |
| `03-logs/deployment-verification.log` | 280607 | `21cb98e16e2e4859b2f17f350bca9415d624222aa46cc983b113baeeec96dee4` | 重复副本；同字节已部署于 `07-correction-04/evidence/03-logs/deployment-verification.log`（8 项同步核验内） |
| `03-logs/final-report-sync-verification.log` | 2115 | `06c0be614a954eeca67a845acd6fa4f4542b05342bdffd7ef29f919ac3d53423` | 同步核验自身输出日志（记录 8 项同步核验），未部署 |
| `03-logs/independent-reproduction.log` | 15367 | `49cc16f76e5ae8c343d1ee5365889228536d4b475cf577e031bd5616a289d961` | 重复副本；同字节已部署于 `07-correction-04/evidence/06-repro-tests/REPRO-TEST-SUMMARY.json` |
| `03-logs/input-difference-analysis.log` | 2327 | `e31d206f0405d82725d162f26d9bf618499a2ef722083769c6dfb49e47de62b3` | 开发过程日志，未部署 |
| `03-logs/publish-build.log` | 334 | `187d8707274c0c4786eedae8cbeb7b7817f27edf3cba535f6d8aed8709181047` | 开发过程日志，未部署 |
| `05-reports/CORRECTION-04-EXECUTIVE-SUMMARY.md` | 656 | `225505d5f8e7a28e2bac969a24686f098f277308bdb2ca150df11874215e2259` | 重复副本；同字节已部署于 `07-correction-04/evidence/05-reports/CORRECTION-04-EXECUTIVE-SUMMARY.md`（8 项同步核验内） |
| `05-reports/CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.json` | 9550 | `568352e9d6650eb3b5c48e6b8c6351dc8dd597424d65f894bc2c20aba34b13ae` | 重复副本；同字节已部署于 `CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.json` |
| `05-reports/CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.md` | 7355 | `faa822fb9bfa6528a81e70b487db135a3ab05372bffd82030370cd8b6f54186a` | 重复副本；同字节已部署于 `CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.md` |
| `05-reports/CORRECTION-04-ISSUE-AND-RESOLUTION-MATRIX.md` | 933 | `92aa9cda233333df1e2033eb8d254dcb699ba74e2cd3b214431106363c3b9594` | 重复副本；同字节已部署于 `07-correction-04/evidence/05-reports/CORRECTION-04-ISSUE-AND-RESOLUTION-MATRIX.md`（8 项同步核验内） |
| `05-reports/CORRECTION-04-REPRODUCIBILITY-REPORT.md` | 737 | `b027185075315ac25de7cbbc5f9139f5f34409092307d32f795b9e7c77ad31f7` | 重复副本；同字节已部署于 `07-correction-04/evidence/05-reports/CORRECTION-04-REPRODUCIBILITY-REPORT.md`（8 项同步核验内） |
| `05-reports/CORRECTION-04-UNRESOLVED-ISSUES.md` | 434 | `f1e8aeadaeb3ca39d3d111dcc40dff5a64c089317a52e545e824cd87883c7b5e` | 重复副本；同字节已部署于 `07-correction-04/evidence/05-reports/CORRECTION-04-UNRESOLVED-ISSUES.md`（8 项同步核验内） |
| `CORRECTION-03-LOCAL-INPUT-MANIFEST.json` | 123514 | `759790e0ed956d92f7e9e9a2486d0f0bfcf9bea4eaff3a182a5a9190d149ede6` | 重复副本；同字节已部署于 `CORRECTION-03-LOCAL-INPUT-MANIFEST.json`（01-publish 内） |
| `CORRECTION-03-UPLOADED-ZIP-MANIFEST.json` | 165183 | `acd9dfa8d2b0954dd065941bf6e324d6e204e92972625f26c7145aab99d3b37c` | 重复副本；同字节已部署于 `CORRECTION-03-UPLOADED-ZIP-MANIFEST.json`（01-publish 内） |
| `CORRECTION-04-DEPLOYMENT-MANIFEST.json` | 129299 | `81f2229e99717e800f35a08b26ede9b355d65b4aa6df171c557e5ba238a1bc14` | 重复副本；同字节已部署于 `07-correction-04/evidence/CORRECTION-04-DEPLOYMENT-MANIFEST.json`（8 项同步核验内） |
| `CORRECTION-04-FINAL-ARCHIVE-IDENTITY.json` | 1852 | `fb432fac8effd647d141408af5a39241c2965bde4815bc53a6292b76b3457100` | 重复副本；同字节已部署于 `CORRECTION-04-EXTERNAL-ARCHIVE-IDENTITY.json` |
| `CORRECTION-04-FINAL-PUBLISH-MANIFEST.json` | 127492 | `cd9a3decb62605d7423a4697408624435f19d66eb033c586de71d7e32b9c676c` | 重复副本；同字节已部署于 `CORRECTION-04-FINAL-PUBLISH-MANIFEST.json` |
| `CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.json` | 9550 | `568352e9d6650eb3b5c48e6b8c6351dc8dd597424d65f894bc2c20aba34b13ae` | 重复副本；同字节已部署于 `CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.json`（01-publish 内） |
| `CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.md` | 7355 | `faa822fb9bfa6528a81e70b487db135a3ab05372bffd82030370cd8b6f54186a` | 重复副本；同字节已部署于 `CORRECTION-04-INPUT-DIFFERENCE-ANALYSIS.md`（01-publish 内） |
| `CORRECTION-04-VERIFICATION-SUMMARY.json` | 3294 | `948004186cd7667a99ed11250fc32b4f447e6f930712e0d4a8cf127fe2b37273` | 重复副本；同字节已部署于 `07-correction-04/evidence/05-reports/CORRECTION-04-VERIFICATION-SUMMARY.json`（见 3.6） |

### 3.5 未部署原因汇总

| 类别 | 数量 | 字节 | 说明 |
|---|---:|---:|---|
| 693 正式发布集合 | 693 | 143,075,177 | 全部在 702 中，逐件 SHA-256 匹配，且与 693 个 ZIP 成员 1:1 |
| 48 中：逐字节相同的已部署重复副本 | 28 | 1,372,830 | 同一内容已在发布集合或 8 项同步核验路径部署并核验，无需二次部署 |
| 48 中：从未部署的工作目录产物 | 20 | 206,441 | 7 个 `.pyc` 缓存、4 个开发/部署/报告生成脚本、9 个中间过程日志；均不影响 693 成员归档与 702 部署集合 |
| 合计 `W` | 749 | 144,898,772 | 143,075,177 + 244,324（702 中 8 项）+ 1,579,271（48 项） |

### 3.6 是否存在应该部署但遗漏核验的文件

**693 个正式发布文件：无遗漏。** 所有 693 项均在 `03-logs/deployment-verification.log` 的 702 项中逐件 HTTP 200 且 SHA-256 匹配。

**702 之外另有 8 个文件经单独部署核验**（原始记录：`03-logs/final-report-sync-verification.log`，`2026-12-29T11:15:43Z`，8/8 PASS）。本轮不依赖该日志自述，另行从线上实际下载比对 **8/8 一致**：

| 线上路径（基线 `https://t528490844-wq.github.io/dlos-glm-phase2-stability-evidence-final-closure-02-correction-04/DLOS-GLM-PHASE2-STABILITY-EVIDENCE-FINAL-CLOSURE-02-CORRECTION-04/`） | 字节 | SHA-256（前 12） | 本轮独立复核 |
|---|---:|---|---|
| `05-reports/CORRECTION-04-FINAL-REPORT.md` | 1900 | `d31a20d87eef` | OK |
| `05-reports/CORRECTION-04-VERIFICATION-SUMMARY.json` | 3294 | `948004186cd7` | OK |
| `05-reports/CORRECTION-04-EXECUTIVE-SUMMARY.md` | 656 | `225505d5f8e7` | OK |
| `05-reports/CORRECTION-04-REPRODUCIBILITY-REPORT.md` | 737 | `b02718507531` | OK |
| `05-reports/CORRECTION-04-ISSUE-AND-RESOLUTION-MATRIX.md` | 933 | `92aa9cda2333` | OK |
| `05-reports/CORRECTION-04-UNRESOLVED-ISSUES.md` | 434 | `f1e8aeadaeb3` | OK |
| `03-logs/deployment-verification.log` | 280607 | `21cb98e16e2e` | OK |
| `CORRECTION-04-DEPLOYMENT-MANIFEST.json` | 129299 | `81f2229e9971` | OK |

**必须如实记录的覆盖事实：** `07-correction-04/evidence/05-reports/CORRECTION-04-FINAL-REPORT.md` 与 `CORRECTION-04-VERIFICATION-SUMMARY.json` 两处路径在 702 核验时为旧版（1,786 B / 3,098 B），随后同一 URL 被最终版（1,900 B / 3,294 B，位于 `05-reports/` 路径）覆盖。因此当前线上该两处内容与 702 核验记录**不一致**，但已被 8 项同步核验及本轮独立下载复核覆盖。**不得把 702/702 描述为覆盖最新报告版本的核验，也不得把 8/8 描述为 702/702 或 749/749。**

---

## 四、702 项部署核验原始记录引用

| 记录 | 路径与身份 | 内容 |
|---|---|---|
| 部署清单 | `03-logs/deployment-manifest.json`（129,299 B，`81f2229e…`）与根目录副本 `CORRECTION-04-DEPLOYMENT-MANIFEST.json` | 生成于 `2026-12-29T10:43:56Z`，`deployed_file_count = 702`，含每项相对路径、字节、SHA-256；外层 ZIP 通过 Release 资产 URL 提供 |
| 逐件核验日志 | `03-logs/deployment-verification.log`（280,607 B，`21cb98e1…`） | 生成于 `2026-12-29T11:02:55Z`，`c4_p5_verify_deployment.py/1.0`；`checked_files = 702`，`matched_files = 702`，`mismatches = []`，`DEPLOYMENT_IDENTITY_STATUS = PASS`；每项含 HTTP 状态 200、实际字节、实际下载 SHA-256、`matches = true` |
| 同步核验日志 | `03-logs/final-report-sync-verification.log`（2,115 B，`06c0be61…`） | 生成于 `2026-12-29T11:15:43Z`，`checked_files = 8`，`matched_files = 8`，`SYNC_VERIFICATION_STATUS = PASS` |
| 部署入口 | `https://t528490844-wq.github.io/dlos-glm-phase2-stability-evidence-final-closure-02-correction-04/` | 首页 334,756 B（`49cf8297…`），声明 749 / 144,898,772，内嵌 749 条与本地逐件一致的清单 |

---

## 五、未解决事项与证据边界

1. **177 bytes 逐文件归因 = `NOT_VERIFIABLE`**：可证明两值统计规则相同、当前真实总量为 749 / 144,898,772 且与首页逐件一致、报告值为 19:11:04 写报告前快照；但缺失写报告前的逐文件快照与部署仓库中间历史（单次 squash commit），无法将 −177 bytes 精确归因到具体文件，故不作猜测，不修改历史报告或归档。
2. **702 与最终版报告的版本时点差**：2 个报告 URL 被覆盖，702 快照不含最终版；已由 8 项同步核验及本轮独立下载核验补充，但须与 702 分开表述。
3. **历史状态保持不变**：E3 `NOT_EXECUTED`、E4 `NOT_EXECUTED`、人工视觉生命感验收 `INCOMPLETE`、设备离线根因 `NOT_VERIFIABLE`、AC-03 Owner 方案 A 与 37 条历史矩阵均未改动；Correction-02 原始 ZIP 恒为 `32,561,638 B / 45c96d6d5ecc23623a60fc105d32b7818cf2ce0eabe2bf5641896718096c4ec1`；Correction-04 外层 ZIP 恒为 `130,649,408 B / 76083293888802c393d0090aa06655711b3394f1db304e8129f885b835018a06`（693 成员 / 目录项 0）。
4. **范围声明**：本轮交付仅关闭 177 bytes 与 749/702/693 两个记录问题；**不是 GPT 独立复核结论**，**不宣布 Phase 2 整体 PASS**，不授权 P1、生产接入或 Phase 3，不启动 Correction-05。等待 GPT 独立复核及 Owner 最终裁定。

---

## 六、交付物

- 本报告：`CORRECTION-04-FINAL-STATISTICS-AND-DEPLOYMENT-SCOPE-RECONCILIATION.md`（桌面）
- 附机器可读逐文件清单（均桌面，不替换或重新打包原归档）：
  - `CORRECTION-04-WORKDIR-749-FILES.csv`
  - `CORRECTION-04-DEPLOY-702-FILES.csv`
  - `CORRECTION-04-ZIP-693-MEMBERS.csv`
  - `CORRECTION-04-SCOPE-RELATION.csv`
