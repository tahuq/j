# zafiq

zafiq exists because jti guard on JSON Web Tokens kept going wrong in our scripts.

Jti guard checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

What goes wrong in practice: the payload is only encoded, not encrypted, unless it is a JWE; and separately, clock skew between issuer and verifier needs a small leeway.

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zafiq sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[FIXABLE] zafiq token=1 the payload is only encoded, not encrypted, unless it is a J
[OK] zafiq token=2 clock skew between issuer and verifier needs a small leeway
[FIXABLE] zafiq token=3 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] zafiq token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] zafiq token=5 alg none must be rejected, or anyone can forge a token
[WARN] zafiq token=6 HS256 and RS256 confusion lets a public key be used as an HM
[OK] zafiq token=7 the payload is only encoded, not encrypted, unless it is a J
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
