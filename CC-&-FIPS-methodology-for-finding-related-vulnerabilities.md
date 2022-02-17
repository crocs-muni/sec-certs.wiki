## High-level description

1. For each certificate, three values are computed: sanitized product name, sanitized vendor name, extracted product versions
2. Fuzzy string matching (`rapidfuzz`) is used to identify [CPE](https://nvd.nist.gov/products/cpe) configurations matching that certificate name.
3. Database of all [CVEs](https://nvd.nist.gov/) is fetched together with list of vulnerable CPE configurations. The database is traversed and checked for presence of CPEs that appear in the list of CC and FIPS certificates

## Technical details

- Some valuable CPEs are for some reason omitted from the official CPE feed and are only listed inside CVE database. From there, we enhance the original CPE database with new records. Note that those records usually contain `start_version` and `and_version` fields. Yet, these are not utilized during the CPE matching. This is these CPEs get translated to actual CPEs later in the NIST dictionary and one of the following holds:
    - The CPE is translated into version-less CPE (that we use for matching)
    - The CPE is translated into version-rich CPE. But then, that CPE must have been contained in the database and should have been matched. 
Therefore, it suffices to match the version-less CPE.

- NIST [dictionary of CPE matches](https://nvd.nist.gov/feeds/json/cpematch/1.0/nvdcpematch-1.0.json.zip) is downloaded that maps weirdly specified CPEs to actual CPE uris. Motivation is that to avoid too wordy enumeration of vulnerable CPEs, the CVE records actually list vulnerable CPEs in a compressed matter, stating the the vulnerability affects all CPEs (given product name, vendor), up to version x.y.z.




