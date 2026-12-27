V6.27.92 storage quota recovery

- GPT daily archive writes no longer abort rendering when localStorage is full.
- Daily archive cache capped conservatively; existing local saved rows are never truncated on quota failure.
- Temporary in-memory fallback for this session; Firestore save still attempted.
- No automatic clearing of localStorage or historical draw records.
- Not verified against live Firebase or physical devices.
