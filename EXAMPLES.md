# Examples

## Example Sync Card Prompt

```text
請先不要改檔。請先產 Sync Card：
- 你認為這次要解決什麼？
- 會改哪些檔、不會改哪些檔？
- 哪些是假設？哪些已證明？
- 哪些地方可能 false PASS / false FAIL？
- 改完你會提供什麼證據？
```

## Example CRUD Reply

```text
增：請補「所有目標實例都被檢查」的驗證點。
刪：不要碰未授權的 schema / public API，也不要順手加非需求功能。
改：未經測試的相容性不可寫 PROVEN，改成 ASSUMED。
查：先確認現有 gate 是否只檢查表面產物而非語意正確性。
```

## Example Handoff

```md
## Claims / Evidence / Risk
| Claim | Evidence | Status | Risk |
|---|---|---|---|
| 所有目標實例都有被操作 | `src/example.ts:65`, `src/example.ts:71` | VERIFIED | LOW |
| 所有目標實例都有被驗證 | not verified; current implementation checks only the first target | UNKNOWN | HIGH |
```

## Example Slide

```md
# Slide｜P0 Risk

- 操作涵蓋多個目標實例
- 驗證只檢查第一個實例
- 現有 gate 仍會放過
- 可能造成 false PASS
```

