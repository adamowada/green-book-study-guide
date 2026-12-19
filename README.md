# Memorize the Green Book

A local-first study tool for memorizing selected sections of the Army's Green Book:

- Army Values
- The Soldier's Creed
- Military time
- General orders
- Special orders
- Phonetic alphabet
- Army rank structure, with insignia images and pay grades

The app is a single-page Next.js website with Tailwind styling and client-side storage. Easy and Hard study modes share one attempt: Easy shows first-letter hints, while Hard keeps the same answers with less help. Answers are graded in the browser, corrections appear after submit, and the attempt can be cleared or retaken. If browser storage is unavailable, progress falls back silently to memory for the current open page.

Rank cards show the insignia and a plain visual description, then ask for both the rank name and pay grade. Rank names accept canonical titles or abbreviations, and pay grades accept forms like `E4` or `E-4`.

## Deployment

The canonical URL, social previews, structured data, and sitemap use `https://greenbookstudyguide.com`. Set `NEXT_PUBLIC_SITE_URL` at build time to use another domain.

Vercel production deployments use Web Analytics for page views and Speed Insights for browser performance. The app keeps answers and scores in the browser. Local and preview builds skip both integrations.

Vercel installs from the lockfile with `npm ci`, just like GitHub Actions. The commands in `vercel.json` remove the unsupported `npm_config_cache_dir` variable from npm's environment during installation and build. They can revert to the defaults when Vercel stops setting it.

## Source Material

The study material is based on `TP600-4 The Soldiers Green Book_Aug 2025.pdf`, included in this repository.

## License

MIT
