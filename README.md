# cloudprices-ledger

The public, append-only record of the data behind [prices.smega.eu](https://prices.smega.eu/): one manifest per collection run, with independent timestamps. It holds **no price data**, only file names, sizes and SHA-256 hashes, so anyone can later check that a day's data is the data that existed on that day.

How the data is collected is described on the [methodology page](https://prices.smega.eu/methodology/).

## What is here

```
manifests/<YYYY-MM-DD>/<HHMMSS>Z.json                 the manifest of one run
manifests/<YYYY-MM-DD>/<HHMMSS>Z.json.freetsa.tsr     RFC 3161 timestamp, freetsa.org
manifests/<YYYY-MM-DD>/<HHMMSS>Z.json.digicert.tsr    RFC 3161 timestamp, DigiCert
manifests/<YYYY-MM-DD>/<HHMMSS>Z.json.ots             OpenTimestamps proof ( Bitcoin )
```

A manifest lists every file the run stored ( the providers' answers byte for byte as WARC, the parsed answers, the normalized price rows, and the hourly datasets collected since the previous run ), each with its size and SHA-256, the status of every source, the collector version, and the SHA-256 of the previous manifest. Changing any stored file, or any earlier manifest, breaks the chain from that point on.

Each run is committed here as soon as it finishes; the Bitcoin proofs are updated by later runs once they are anchored. Commits are pushed automatically from the collector.

The first manifest ( `manifests/2026-12-26/195211Z.json` ) covers the files collected before this record existed ( from 2026-12-22 ); it proves they existed from its timestamp on, not earlier.

## Checking a day

The data files themselves are available on request ( see the methodology page ). With a file and this repository:

```bash
sha256sum <file>                       # must equal the file's sha256 in the manifest

# RFC 3161 timestamps
openssl ts -verify -data 195211Z.json -in 195211Z.json.digicert.tsr -CAfile /etc/ssl/certs/ca-certificates.crt
curl -sO https://freetsa.org/files/cacert.pem
openssl ts -verify -data 195211Z.json -in 195211Z.json.freetsa.tsr -CAfile cacert.pem

# OpenTimestamps ( pip install opentimestamps-client; needs Bitcoin block headers,
# from a local node or by uploading the .ots at https://opentimestamps.org )
ots verify 195211Z.json.ots

# The chain: every manifest's "previous" must hold the key and sha256 of the one before
python3 - <<'PY'
import glob, hashlib, json
prev = None
for p in sorted(glob.glob("manifests/*/*Z.json")):
    body = open(p, "rb").read()
    link = json.loads(body)["previous"]
    ok = (link is None and prev is None) or (prev and link == {"key": prev[0], "sha256": prev[1]})
    print("ok   " if ok else "BREAK", p)
    prev = (p, hashlib.sha256(body).hexdigest())
PY
```

## License

The manifests and proofs are released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
