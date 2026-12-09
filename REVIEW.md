# Review rules

Rules in this file come from approved postmortems. Each one is added through a pull request that a person reviews and merges.

Any diff that adds or changes the validation or schema for a CMS-published filter preset (for example `seatmap.presets` `filters.*`) must include a check that rejects values matching zero seats or inventory in the preset's resolved scope. Checks of internal consistency alone, such as `price_min_minor<price_max_minor`, are not enough. Any field in minor currency units must state its unit in the editor label.
