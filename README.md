# Bloody JOSE HTTP

Pure-Blood `JwksFetcher` provider for [`aerox0/bloody-jose`](https://github.com/aerox0/bloody-jose) backed by Blood `0.0.28`'s `http.Client`.

- **100% pure Blood (`allow_ffi: false`)** — wraps `http.Client` and maps timeouts, status codes, size limits (`bloody_jose.MAX_JWKS_BYTES`), and `Cache-Control` headers for `bloody_jose.create_remote_jwk_set`.
- **HTTPS-only by default** — `HttpJwksFetcherConfig.default()` sets `allow_http: false` and rejects `http://` URLs before issuing any network request (opt into `allow_http: true` only for local tests).
- **Direct root install** — zero `--path` flags needed.

## Installation

Add `bloody_jose_http` (plus `bloody_jose`, `http`, `tls`, and a TLS provider such as `tls.awslc` or `tls.Unaudited`):

```sh
blood pkg add github:aerox0/bloody-jose@v0.1.0 --name bloody_jose --caps Clock,Random
blood pkg add github:aerox0/bloody-jose-http@v0.1.0 --name bloody_jose_http --caps Clock,Fs,Net,Process,Random,Scheduler
blood pkg add http --caps Clock,Fs,Net,Process,Random,Scheduler
blood pkg add tls --caps Fs
blood pkg add tls.awslc --allow-ffi --caps Fs,Random
```

Add the transitive `Grant` entries for `http`'s internal `schedule` and `tls.io` dependencies in your `package.blood` (or `workspace.blood`):

```blood
grants: [
    Grant { source: .Blood, via: ["http", "schedule"], caps: [.Clock] }
    Grant { source: .Blood, via: ["http", "tls.io"], caps: [.Fs, .Net] }
]
```

> If you omit direct `http` and `tls` deps from your manifest, also add `Grant { via: ["bloody_jose_http", "http"], source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }`, `Grant { via: ["bloody_jose_http", "tls"], source: .Blood, caps: [.Fs] }`, and scope the `schedule`/`tls.io` vias under `["bloody_jose_http", "http", ...]`.

## Wiring Example

### Production (`tls.awslc`)

```blood
namespace my_app

pub fn verify_remote(token: str) -> Result<bloody_jose.JwtVerifyResult, bloody_jose.JoseError> {
    provide {
        std.sys.Host,
        crypto.Unaudited,
        bloody_jose.PureCrypto,
        tls.awslc.Sys,
        tls.awslc.Live,
        http.DnsLookup,
        http.ClientFetch(http.ClientFetchConfig {
            allow_http: false,
            allow_private_ips: false,
        }),
        bloody_jose_http.HttpJwksFetcher(bloody_jose_http.HttpJwksFetcherConfig.default()),
    } {
        let jwks: bloody_jose.RemoteJwkSet = bloody_jose.create_remote_jwk_set(
            "https://issuer.example.com/.well-known/jwks.json",
            bloody_jose.RemoteJwkSetOptions.default(),
        )
        try bloody_jose.jwt_verify_remote(
            token,
            mut jwks,
            bloody_jose.JwtVerifyOptions.default(),
        )
    }
}
```

### Pure Blood / Local Testing (`tls.Unaudited`)

Swap `tls.awslc.Sys` + `tls.awslc.Live` for `tls.Unaudited` (zero FFI; unaudited pre-alpha TLS, not recommended for production):

```blood
provide {
    std.sys.Host,
    crypto.Unaudited,
    bloody_jose.PureCrypto,
    tls.Unaudited,
    http.DnsLookup,
    http.ClientFetch(http.ClientFetchConfig {
        allow_http: false,
        allow_private_ips: false,
    }),
    bloody_jose_http.HttpJwksFetcher(bloody_jose_http.HttpJwksFetcherConfig.default()),
} {
    let jwks: bloody_jose.RemoteJwkSet = bloody_jose.create_remote_jwk_set(
        "https://issuer.example.com/.well-known/jwks.json",
        bloody_jose.RemoteJwkSetOptions.default(),
    )
    let _verified: bloody_jose.JwtVerifyResult = bloody_jose.jwt_verify_remote(
        token,
        mut jwks,
        bloody_jose.JwtVerifyOptions.default(),
    )?
}
```

## Verification

```sh
! grep -iE 'allow_ffi|ffi' package.lock
blood check
blood test
```

## License

MIT — see [LICENSE](LICENSE).
