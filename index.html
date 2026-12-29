// api/sync-seekr.js — Ready to deploy as a scheduled cron or serverless endpoint
// Fetches live remote AI/QA jobs from Remotive and AI training news via RSS/JSON

import fs from 'node:fs/promises';

const REMOTIVE_URL = 'https://remotive.com/api/remote-jobs?search=ai';
const ARBEITNOW_URL = 'https://www.arbeitnow.com/api/job-board-api';

function detectLocationLock(locationText = '') {
  const loc = locationText.toLowerCase();
  const isGlobal =
    !loc ||
    loc.includes('worldwide') ||
    loc.includes('anywhere') ||
    loc.includes('global') ||
    loc.includes('africa') ||
    loc.includes('nigeria') ||
    loc.includes('emea');

  return {
    isLocked: !isGlobal,
    badgeLabel: isGlobal ? 'Global Remote (Open to NG)' : `Location Locked: ${locationText}`,
  };
}

export async function syncJobs() {
  const [remotiveRes, arbeitRes] = await Promise.allSettled([
    fetch(REMOTIVE_URL).then((r) => r.json()),
    fetch(ARBEITNOW_URL).then((r) => r.json()),
  ]);

  const normalized = [];

  if (remotiveRes.status === 'fulfilled' && Array.isArray(remotiveRes.value?.jobs)) {
    for (const job of remotiveRes.value.jobs.slice(0, 25)) {
      const lock = detectLocationLock(job.candidate_required_location);
      normalized.push({
        id: `remotive-${job.id}`,
        title: job.title,
        company: job.company_name,
        url: job.url,
        location: job.candidate_required_location || 'Worldwide',
        isLocked: lock.isLocked,
        badgeLabel: lock.badgeLabel,
        source: 'Remotive',
        publishedAt: job.publication_date,
      });
    }
  }

  if (arbeitRes.status === 'fulfilled' && Array.isArray(arbeitRes.value?.data)) {
    const aiFiltered = arbeitRes.value.data
      .filter((j) => /ai|qa|quality|data|annotation|trainer|prompt/i.test(`${j.title} ${j.description}`))
      .slice(0, 15);

    for (const job of aiFiltered) {
      const lock = detectLocationLock(job.remote ? 'Worldwide' : job.location);
      normalized.push({
        id: `arbeit-${job.slug}`,
        title: job.title,
        company: job.company_name,
        url: job.url,
        location: job.remote ? 'Remote' : job.location || 'Unspecified',
        isLocked: lock.isLocked,
        badgeLabel: lock.badgeLabel,
        source: 'Arbeitnow',
        publishedAt: new Date((job.created_at || Date.now() / 1000) * 1000).toISOString(),
      });
    }
  }

  const payload = {
    updatedAt: new Date().toISOString(),
    count: normalized.length,
    jobs: normalized,
  };

  // Write to a static JSON cache (or upsert directly into Supabase Postgres)
  await fs.writeFile('./public/seekr-jobs-cache.json', JSON.stringify(payload, null, 2));
  return payload;
}

// Run directly via CLI: `node api/sync-seekr.js`
if (process.argv[1]?.endsWith('sync-seekr.js')) {
  syncJobs()
    .then((res) => console.log(`Synced ${res.count} live jobs at ${res.updatedAt}`))
    .catch((err) => {
      console.error('Sync failed:', err);
      process.exit(1);
    });
}
