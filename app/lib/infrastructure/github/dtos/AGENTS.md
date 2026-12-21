# app/lib/infrastructure/github/dtos

- A DTO change is a cache-schema change, and an entry for a finished Year never expires on its own, so bumping
  `_cacheBoxName` is the only real migration
  ([ADR 0014](../../../../../docs/adr/0014-cached-calendars-are-versioned.md)). Renaming or adding a required field
  makes every old entry unreadable, which the repository treats as a miss and refetches. Renaming the nullable
  `level` is the silent case: old entries still parse, `level` arrives `null`, and every cached level is re-derived
  from its Count, so a whole cached Year changes colour instead of failing. Removing a field breaks nothing, because
  `disallowUnrecognizedKeys` is not set.
- `level` is stored as `ContributionLevel.index`, by position, where the settings box stores enum names, so
  reordering `ContributionLevel` recolours every cached calendar.
- `date` is written as the first ten characters of `toIso8601String()` and read back with `CalendarDate.parse`,
  which refuses anything else, so writing a full timestamp turns every cached calendar into a refetch.
