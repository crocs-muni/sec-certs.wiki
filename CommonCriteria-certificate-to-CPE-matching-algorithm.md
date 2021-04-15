1. First, the `vendor` goes through several heuristics and candidate vendors from the CPE-record database are found
2. Second, from the certificate, list of possible versions are extracted by regex matching. For instance, the string `IDOneClassIC Card : ID-One Cosmo 64 RSA v5.4 and applet IDOneClassIC v1.0 embedded on P5CT072VOP` will match possible versions `5.4` and `1.0`. Out of the cartesian product `candidate vendors x candidate versions`.
3. For each of the candidate `(vendor, version)` pairs, list of relevant CPE product names is retrieved.
4. Two fuzzy string matching algorithms are run against each of the candidate `cpe item`s and the certificate name. Better score is accounted as a match score. 
5. If no candidate with high-enough score was found (all `<60`), the requirement for version match is relaxed and the pair `(vendor, -)`, i.e. unknown version, is attempted. Stronger requirements are put on results produced by this branch.
6. All candidates with score `>70` and text length `>5` (otherwise it's easy to get high fuzzy-match score by accident) are considered promising.
7. The promising candidates are stored in `Certificate.heuristics.cpe_matches` and are to be manually checked by the analyst to populate `verified_cpe_match` variable

Once the `Certificate.heuristics.verified_cpe_match` variable is populated, one can match the certificate to CVEs, deterministically, as well.