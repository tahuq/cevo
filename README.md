# deluv

deluv exists because iss score on JSON Web Tokens kept going wrong in our scripts.

Iss score checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## The problem

What goes wrong in practice: base64url drops padding, so standard base64 decoders may fail; and separately, clock skew between issuer and verifier needs a small leeway.

## Quick start

```sh
python -m deluv sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/tahuq/cevo
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[WARN] deluv token=1 base64url drops padding, so standard base64 decoders may fai
[OK] deluv token=2 clock skew between issuer and verifier needs a small leeway
[FIXABLE] deluv token=3 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] deluv token=4 alg none must be rejected, or anyone can forge a token
[WARN] deluv token=5 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] deluv token=6 the payload is only encoded, not encrypted, unless it is a J
[WARN] deluv token=7 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] deluv token=8 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

deluv only handles iss score for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
