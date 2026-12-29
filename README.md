# wemav

Use wemav when you want crit diff on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Crit diff checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Quick start

```sh
python -m wemav sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Exp, nbf and iat are seconds since the epoch, not milliseconds. That alone justifies a check. Add the fact that the payload is only encoded, not encrypted, unless it is a JWE.

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Clock skew between issuer and verifier needs a small leeway.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[FIXABLE] wemav token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] wemav token=2 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] wemav token=3 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] wemav token=4 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] wemav token=5 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wemav only handles crit diff for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
