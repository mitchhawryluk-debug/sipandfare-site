# Decisions

Append-only. Newest at the bottom. Never edit or delete an entry — supersede it with a new one.

Each entry: what was decided, why, what was rejected, and the conversation turn it came from.

## 1. 2026-10-17: Verified in CYBER's source that nothing in CYBER runs git push. CYBER may push when the owner explicitly tells it to. On sipandfare-site, pushing main deploys live to sipandfare.com, so it is a production release.

**Date:** 2026-10-18

**Why:**

The Worker's push-check gate could not inspect CYBER's Dev/promotion code (blocked by CYBER's sensitive-path guard) and stopped. The owner verified CYBER's source directly. Because pushing main on sipandfare-site deploys straight to sipandfare.com via Render, any push is a production release and must only happen on the owner's explicit instruction.

**Source:** turn cr_a72849b1-515c-4c46-a4a9-f5d3a1a9cd3c

## 2. 2026-10-18: The opening scene is a stylized vector/SVG treatment authored in code. Scene assets are swappable files, so commissioned art can replace them later.

**Date:** 2026-10-18 (inferred: date recorded, not stated by the owner)

## 3. 2026-10-18: The bubble-tea shop and food truck are fictional demo brands, and no real prospect's name is used. Harubaku appears only in the customer showcase, pending the owner's confirmation with Cody before Production.

**Date:** 2026-10-18 (inferred: date recorded, not stated by the owner)

## 4. 2026-10-18: The lead form emails sales@sipandfare.com with spam protection (Turnstile or equivalent). It has no backend of its own and does not touch the Harubaku app backend.

**Date:** 2026-10-18 (inferred: date recorded, not stated by the owner)

## 5. 2026-10-18: The site moves to Astro static output with Motion.

**Date:** 2026-10-18 (inferred: date recorded, not stated by the owner)

## 6. 2026-10-18: Every existing Harubaku legal page URL keeps its exact path. A Playwright check on every build asserts that each one returns 200 with the expected content.

**Date:** 2026-10-18 (inferred: date recorded, not stated by the owner)

## 7. 2026-10-18: Nothing goes to Production without the owner's approval.

**Date:** 2026-10-18 (inferred: date recorded, not stated by the owner)
