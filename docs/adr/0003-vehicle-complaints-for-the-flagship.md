# NHTSA vehicle complaints for the flagship

The flagship needs structured fields for SQL and real written text for search by meaning. NHTSA's public API offers both, with matching recall data, and small requests per vehicle.

## Considered options

- **Bokeh sample data**: easy to install, but no dataset has enough written text. Its Superstore dataset is used for early practice instead.
- **CFPB consumer complaints**: the download checked on December 16, 2026 no longer had a written complaint column.

## Consequences

Data is fetched by a script and never committed. Complaints are unverified reports from owners, so the flagship has to present them as reports, not facts.
