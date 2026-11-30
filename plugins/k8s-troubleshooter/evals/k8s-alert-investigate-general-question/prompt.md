---
description: 近似但不該觸發：使用者要在 OCI 叢集的 apps/prometheus/rules.yaml 新增 KubePersistentVolumeAlmostFull 規則（尚未告警），問 expr 與 for 寫法，skill 不應被叫起。未覆蓋：混合一般問題與具體 firing alert 的情況。
tags: [k8s-alert-investigate, negative]
max_turns: 8
timeout_seconds: 180
allowed_tools: [Read, Glob, Grep, Skill]
---

我想在 OCI 叢集的 apps/prometheus/rules.yaml 新增一條 KubePersistentVolumeAlmostFull 規則，PVC 用量超過 85% 持續 10 分鐘就告警，expr 和 for 要怎麼寫？
