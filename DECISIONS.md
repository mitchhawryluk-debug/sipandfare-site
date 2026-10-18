# Decisions

Append-only. Newest at the bottom. Never edit or delete an entry — supersede it with a new one.

Each entry: what was decided, why, what was rejected, and the conversation turn it came from.

## 1. 2026-10-17: Verified in CYBER's source that nothing in CYBER runs git push. CYBER may push when the owner explicitly tells it to. On sipandfare-site, pushing main deploys live to sipandfare.com, so it is a production release.

**Date:** 2026-10-18

**Why:**

The Worker's push-check gate could not inspect CYBER's Dev/promotion code (blocked by CYBER's sensitive-path guard) and stopped. The owner verified CYBER's source directly. Because pushing main on sipandfare-site deploys straight to sipandfare.com via Render, any push is a production release and must only happen on the owner's explicit instruction.

**Source:** turn cr_a72849b1-515c-4c46-a4a9-f5d3a1a9cd3c
