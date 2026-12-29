---
"@upload-stuff/client": patch
---

`uploadFiles` sends the files of a batch to storage in parallel instead of one after the other, so a batch takes as long as its slowest file. The first file that fails cancels the transfers still running, and the batch fails as before.
