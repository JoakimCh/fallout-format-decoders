# Fallout Format Decoders release preparation

The local archive and preparation branch agree on the DAT, FRM, ACM, LST, MSG, PAL and decoder selection files inspected. The MAP and PRO decoders and several game UI files differ. Keep those variants under review until format fixtures establish the intended behavior. The current workshop smoke check decoded a synthetic MSG record and normalized its audio filename.

Before tagging a version, add redistributable or synthetic fixtures for each advertised format, document format coverage and the decoder entry points, and verify a clean source-only package. Commercial game assets stay out of test and release packages.
