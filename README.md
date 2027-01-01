# Skill Muse — gaya-hidup-hobi (23 skill)

## Masalah yang diselesaikan

Skill gaya-hidup-hobi yang baik tersebar di banyak repo dengan format dan asumsi platform berbeda. Repo ini mengumpulkan 23 skill kelompok **gaya-hidup-hobi** yang berlisensi terbuka, sudah diseragamkan bahasanya untuk Muse (nama alat platform lain diganti tindakannya, path khusus diganti path umum), dan siap dipasang per folder.

## Isi kelompok

Hobi dan gaya hidup.

- [`jakeschincariol-card-collect`](jakeschincariol-card-collect/) — Collection Keeper. Keeps your Pokémon card binder and its value: every card and sealed product you own in cards/collection.csv, with what you paid. Looks cards 
- [`jakeschincariol-card-fake`](jakeschincariol-card-fake/) — Fake Spotter. Flags fake Pokémon card listings before you pay: scores a listing 0-100 with every red flag and its reason (price far under market, proxy / replic
- [`jakeschincariol-card-grade`](jakeschincariol-card-grade/) — Grader. Checks a Pokémon card's condition from photos and predicts the grade it could get: measures the borders for centering (front and back, against PSA's and
- [`jakeschincariol-card-price`](jakeschincariol-card-price/) — Price Tracker. Charts every card's price over time. Once a day it records the TCGplayer market price, and the Cardmarket trend in euros, for every card in your 
- [`jakeschincariol-card-rarity`](jakeschincariol-card-rarity/) — Rarity Checker. Spots the chase cards in any Pokémon TCG set: finds the rare tiers on TCGdex (special illustration rares, hyper rares, ultra rares and the rest)
- [`jakeschincariol-card-resale`](jakeschincariol-card-resale/) — Resale. Scans the upcoming Pokémon TCG drops every week and proposes the ones worth buying, sized to your budget, so /card-snipe can get the pack on release wit
- [`jakeschincariol-card-scout`](jakeschincariol-card-scout/) — Drop Scout. Finds the rarest upcoming Pokémon card drops and ranks them. Lists the newest English Pokémon TCG sets from TCGdex and flags new ones, researches up
- [`jakeschincariol-card-ship`](jakeschincariol-card-ship/) — Shipper. Packs and ships every sale. Picks the method for each Pokémon card or sealed product you sold (eBay standard envelope for a cheap raw card, tracked bub
- [`jakeschincariol-card-snipe`](jakeschincariol-card-snipe/) — Release Sniper. Gets Pokémon TCG products on release for you, with your yes. Plans the order (store, quantity, price, release time), runs it through your budget
- [`jakeschincariol-card-stock`](jakeschincariol-card-stock/) — Stock Finder. Finds where Pokémon TCG products are available: checks each product page on your watch list (Pokémon Center, Target, Walmart, Best Buy, GameStop, 
- [`jakeschincariol-hunter-scout`](jakeschincariol-hunter-scout/) — The Job Scout. Finds the best open roles for the user's profile and ranks them by fit: pulls live listings from public job boards that need no login (Greenhouse
- [`jakeschincariol-seed-scout`](jakeschincariol-seed-scout/) — Competitor Scout. Finds the weak points of your competitors in their own App Store reviews: searches the App Store for the apps people already use for your idea
- [`jakeschincariol-wrapped-archive`](jakeschincariol-wrapped-archive/) — Archivist. Finds your longest chat with Muse this year: the most messages back and forth, with its word count, how many days it ran, when it started and ended, 
- [`jakeschincariol-wrapped-clock`](jakeschincariol-wrapped-clock/) — Peak Hour. Finds the exact hour you talk to Muse the most, in your own time zone: a 24-hour chart of your messages, your peak hour (\11 PM\) and the minute you 
- [`jakeschincariol-wrapped-import`](jakeschincariol-wrapped-import/) — Importer. Loads your Muse history for the year into one file, wrapped/chats.json, that every other Wrapped skill reads. It reads the claude.ai / Muse app data e
- [`jakeschincariol-wrapped-insights`](jakeschincariol-wrapped-insights/) — Coach for Muse Wrapped. Turns your year with Muse into three specific insights on how to be better next year and up to three goal cards, each with where you are
- [`jakeschincariol-wrapped-numbers`](jakeschincariol-wrapped-numbers/) — Year in Numbers. Counts your year with Muse from your own chat history: chats, messages, words you typed and words you read, days active, your longest streak of
- [`jakeschincariol-wrapped-personality`](jakeschincariol-wrapped-personality/) — Personality, the star of Muse Wrapped. Muse reads a sample of your own messages from the whole year and tells you who you are as a Muse user: a personality type
- [`jakeschincariol-wrapped-share`](jakeschincariol-wrapped-share/) — Share Cards. Turns your Muse Wrapped into 1080x1920 story cards (one SVG per slide: numbers, top topics, peak hour, prompting twin, longest chat, unfinished pro
- [`jakeschincariol-wrapped-story`](jakeschincariol-wrapped-story/) — Storyteller, and the one-command entry point for Muse Wrapped. Runs the whole chain on the user's own chat history (import, numbers, top topics, peak hour, prom
- [`jakeschincariol-wrapped-topics`](jakeschincariol-wrapped-topics/) — Top Topics. Finds your five topics of the year with Muse: groups your chats by the words you used (keyword groups, no AI model and no upload), ranks them by how
- [`jakeschincariol-wrapped-twin`](jakeschincariol-wrapped-twin/) — Twin Finder for Muse Wrapped. Measures how you prompt (how long your messages are, how late you send them, how often you ask questions, say please, ask for rewr
- [`jakeschincariol-wrapped-unfinished`](jakeschincariol-wrapped-unfinished/) — Project Keeper for Muse Wrapped. Finds every project you started with Muse this year and then left: an app you wanted to build, a language you were going to lea

## Cara kerja

Setiap skill adalah satu folder berisi `SKILL.md` (frontmatter `name`/`description` sebagai pemicu + instruksi), file pendukung bila ada, dan file lisensinya. Asisten membaca description untuk memutuskan kapan skill dipakai, lalu mengikuti instruksinya.

## Contoh nyata

Salin satu folder skill ke folder skill Muse kamu, lalu minta tugas sesuai description-nya — misalnya tugas khas kelompok ini — dan asisten akan mengikuti alur, daftar periksa, dan aturan keselamatan di dalam skill tersebut.

## Cara pasang

```bash
git clone https://github.com/aksanlanaoi-oss/muse-skills-gaya-hidup-hobi.git
cp -r muse-skills-gaya-hidup-hobi/<nama-skill> ~/workspace/custom-skills/
```

Pasang hanya skill yang kamu butuhkan, atau salin semuanya.

## Aturan keamanan

- Baca `SKILL.md` dan skrip pendukung sebelum menjalankan skill apa pun; skill bisa berisi skrip yang menjalankan kode di mesinmu.
- Skill di repo ini tidak membutuhkan API key berbayar untuk fungsi intinya; bila sebuah skill menyebut layanan luar, periksa dulu sebelum memberi kredensial apa pun.
- Jangan pernah menempelkan kata sandi, token, atau kunci API ke chat atau ke file skill.

## Atribusi dan lisensi

Skill di repo ini berasal dari beberapa sumber berlisensi terbuka dan **bukan** semuanya karya pemilik repo: ECC (MIT), anthropics/skills (Apache 2.0), NousResearch hermes-agent (MIT), phuryn/pm-skills (MIT, © Pawel Huryn), dan skill buatan sendiri pemilik repo (MIT, © 2027 aksanlanaoi-oss). Lisensi tiap skill ada di foldernya masing-masing dan berlaku untuk skill itu.

## Batas jujur

- Klasifikasi kelompok otomatis dari nama dan description; sesekali skill terasa lebih cocok di kelompok tetangga.
- Yang terverifikasi adalah format, lisensi, dan kebersihan dari data pribadi/rahasia — bukan setiap skill diuji satu per satu di semua lingkungan.
- Sebagian skill menyebut alat lokal yang mungkin perlu dipasang terpisah di mesinmu.
