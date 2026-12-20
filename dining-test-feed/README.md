# Dining Voice PE test feed

A two-phrase compatibility fixture for the experimental Assist wake-word catalogue. The feed starts at [`index.json`](index.json). It lists the two packages under [`wake-word-bundles/`](wake-word-bundles/). The ZIP archives contain the ESPHome manifests and prepared Kaldi verifier graphs. Home Assistant downloads the corresponding detector weights directly from the pinned Tater Wake Words URLs recorded in each archive and checks their digests.

The included MIT notices attribute the upstream Tater and Rhasspy materials. The fixture contains no audio recordings, credentials, or detector weight files.
