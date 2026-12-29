# ASTHA (আস্থা) — Content Package Spec & Production Roadmap

## 1. Standard Package Format (`astha-content-v1`)
যেকোনো AI-কে নিচের যেকোনো একটি ফরম্যাটে ৫০, ১০০ বা তার বেশি কনটেন্ট তৈরি করতে বলতে পারবেন। Owner Panel-এ আপলোড বা পেস্ট করলে প্রতিটি কনটেন্ট **আলাদা পোস্ট** হিসেবে যুক্ত হবে।

### A. HTML Embedded JSON (Recommended)
```html
<!DOCTYPE html>
<html lang="bn">
<head><meta charset="UTF-8"><title>Astha Package</title></head>
<body>
<script type="application/json" id="astha-content-data">
{
  "format": "astha-content-v1",
  "contents": [ ... ]
}
</script>
</body>
</html>
```

### B. Semantic HTML (`article.astha-post`)
```html
<article class="astha-post" data-id="ASTHA-0201" data-type="text" data-category="জ্ঞান" data-tags="বিজ্ঞান,শেখা" data-date="2026-12-29" data-status="published">
  <h2 class="astha-title">শিরোনাম</h2>
  <div class="astha-body"><p>মূল লেখা।</p></div>
</article>
```

## 2. Supported Content Types
`text`, `image`, `video`, `card`, `carousel`, `quiz`, `poll`, `puzzle`, `story`, `news`, `infographic`, `interactive`

## 3. MVP Limitations & Production Migration
এই HTML MVP একটি **Local Demo** (`localStorage` ভিত্তিক)। আসল প্রোডাকশনের জন্য কোডের `window.ASTHA_ADAPTERS` (`StorageAdapter`, `AuthAdapter`, `PersonalizationAdapter`) প্রতিস্থাপন করে যুক্ত করতে হবে:
- **Database**: PostgreSQL / Supabase (`contents`, `users`, `creator_approvals`, `likes`, `comments`, `quiz_attempts`, `poll_votes`, `user_goals`)
- **Authentication & RBAC**: সার্ভার-সাইড সেশন/JWT ও Row-Level Security (সাধারণ User যেন কোনোভাবেই Owner/Creator API অ্যাক্সেস করতে না পারে)
- **Media Storage**: S3 / Cloudflare R2 (ছবি ও ভিডিওর জন্য)
- **AI Personalization API**: প্রথমবারের goal-onboarding চ্যাটের জন্য নিরাপদ সার্ভার-সাইড LLM এন্ডপয়েন্ট।
