# Public release security

Fictional educational simulation; not production-ready and not an employer's actual network.

The operator manually reviewed all switches and servers, removed personally configured credentials, and retained default Cisco simulation credentials. Main HQ running and startup configurations supplied after sanitization contain no enable secret. Known functional defects are preserved intentionally.

The original private file must not be published. The sanitized upload was measured at 901702 bytes with SHA-256 b3a42687247fb4e94e2f79795499bd60aaea693348b4dea30b8f886832fe0986. Independent inspection of every proprietary binary field is unavailable. Manual review is not a guarantee of absence of secrets. Do not reuse default credentials or deploy this configuration in production.
