# আপনালয় — বাংলা Random Text Chat (Starter)

এই প্রজেক্টটি Android ফোন দিয়েও GitHub + Supabase + Vercel ব্যবহার করে প্রকাশ করা যায়।

## গুরুত্বপূর্ণ অবস্থা
এটি UI ও প্রাথমিক সংযোগের Starter Project; production-ready নিরাপদ random-chat backend নয়।
বর্তমান match function একটি prototype queue তৈরি করে, কিন্তু দুই পক্ষের জন্য স্থায়ী, নিরাপদ match-room membership তৈরি করে না। Broadcast channel-ও public channel name জানলে নিরাপদ private messaging নয়। তাই প্রকৃত ব্যবহারকারীদের জন্য Public করার আগে নিচের কাজগুলো অবশ্যই করতে হবে:
- Private Realtime channels ও server-validated match membership
- Message persistence এবং RLS policy
- Report/block database ও admin moderation
- Spam/rate limit, reconnect ও stale queue cleanup
- Device identity abuse-resistance (localStorage একা এক ডিভাইস নিশ্চিত করে না)
- শিশু-কিশোরদের সুরক্ষার জন্য age-appropriate moderation; dating/sexual categories যোগ করবেন না।

## Supabase setup
1. https://supabase.com/dashboard এ নতুন project তৈরি করুন।
2. Authentication > Providers / Sign In settings থেকে Anonymous Sign-Ins enable করুন।
3. SQL Editor-এ `supabase/schema.sql` চালান।
4. Project Settings > API থেকে Project URL এবং anon/public key নিন।
5. `.env.example` কপি করে `.env` নামে ফাইল বানিয়ে মান বসান:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

## Run locally
Node.js environment প্রয়োজন। Android-এ Termux ব্যবহার করলে Node.js install করে:
```bash
npm install
npm run dev -- --host 0.0.0.0
```
অথবা GitHub-এ push করে Vercel থেকে deploy করুন।

## Vercel deploy
1. Project GitHub repository-তে upload করুন।
2. Vercel-এ Add New > Project দিয়ে repository import করুন।
3. Environment Variables-এ Supabase URL ও anon key দিন।
4. Deploy চাপুন।

## App behavior
- প্রথম পেজ: gender, avatar, gender preference, সর্বোচ্চ ৩টি safe chat topic।
- দ্বিতীয় পেজ: random chat interface, online presence counter, Next, Report, Exit।
- Nickname নেই।
- Browser localStorage-এ device identifier রাখা হয়; এটি শক্তিশালী device lock নয়।
