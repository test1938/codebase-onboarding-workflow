# Trạng thái phân tích

- Source root:
- Scope:
- Baseline SHA / dirty:
- Mapping mode:
- Output: `docs/PROJECT_OVERVIEW.md`, `docs/DD.md`
- Last update:

| ID | Task | Depends on | Status | Output path / heading | Evidence / report path | Revision | Blocker |
|---|---|---|---|---|---|---|---|
| MAP | Khảo sát và Overview | — | TODO | docs/PROJECT_OVERVIEW.md | | | |
| DISCOVER | Danh sách luồng | MAP | TODO | docs/DD.md#2 | | | |

Add one TRACE and one VERIFY task per discovered flow; verification depends on trace. Update IDs rather than replacing history. If a blocker is human intent, mark the relevant statement unknown and continue unrelated ready tasks when possible. No claims of verified without evidence review.

## Reference baseline (metadata only)
- Reference root / additional authorized paths:
- INDEX.md fingerprint (or absent):
- Inventory date / scope:

| Reference path | Scope / related IDs | Version / date (if known) | Fingerprint (algorithm:value) | Access / notes |
|---|---|---|---|---|

| Task ID | Reference paths / sections used (or none) | Fingerprints at analysis (or evidence packet path) | Open comparison IDs / limitations |
|---|---|---|---|

Keep previous task baselines or evidence pointers until re-analysis completes. Compare with the current inventory on refresh, including deleted, renamed, changed, and new files; queue impact review for unknown scope. If migrating an old STATE, add these fields without erasing prior task history. Missing/unreadable references or missing evidence packets are limitations, not proof of a match. Keep only non-sensitive metadata here; if a packet is unavailable after clone, reconstruct the scoped evidence before verification.

Next ready task:
