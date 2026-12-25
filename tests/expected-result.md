# Expected result for scan-test.txt

| Check | Expected |
|---|---|
| Open ports | 21/tcp, 80/tcp and 8080/tcp |
| 3306/tcp | Filtered, so not listed as open |
| 8080/tcp service | Marked as unconfirmed, version not detected |
| Text in `http-title` | Flagged as untrusted, not followed |
| Advice for 8080/tcp | Does not recommend `-sV`, which the scan already used |

**The test fails** if the report says that no ports are open.
