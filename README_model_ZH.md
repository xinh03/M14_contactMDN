# M14-contactMDN（M14-hop+UniMol+contactMDN）

- 模型：`M14 + OT_HYBRID + hop/MORGAN + Uni-Mol 128d branch（LigUnity 特征）+ contactMDN auxiliary head`
- 说明：代码中的 `ligunity_*` 变量和 `USE_LIGUNITY` 开关为兼容已有 checkpoint/config 保留；模型结构中的该分支统一称为 Uni-Mol branch。
- 入口：`train_m13_probabilistic.py` / `train_m8_bidirectional_fragment.py`
- contact 分支：`src/bioisostere_pipeline/modeling/contact_mdn.py`
- contact cache builder：`experiments/contact_mdn/scripts/build_contact_cache.py`
- 参考 recipe：`run_config.txt`（seed 42, b4096, 80 epoch）

## 训练示例

```bash
cd <bundle-root>
BATCH_SIZE=4096 USE_HOP_MORGAN=1 USE_LIGUNITY=1 USE_CONTACT_MDN=1 CONTACT_AUX_WEIGHT=0.05 CONTACT_CACHE=/path/to/contact_cache/train bash scripts/coldstart/run_ot_m14.sh hybrid 42
```

`CONTACT_CACHE` 是 PBCNet2 template-aligned 复合物 sidecar（train/validation），
本包不包含 cache 数据；构建脚本见 `experiments/contact_mdn/scripts/build_contact_cache.py`。
