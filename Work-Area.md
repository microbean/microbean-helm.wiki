# Porting Notes

Here is the list of relevant [`helm/helm`](https://github.com/helm/helm) commits that I need to investigate and/or implement in order to bring `microbean-helm` up to parity with Helm v2.12.3:

## 2.9.0 Commits

- [x] ~https://github.com/helm/helm/commit/4947e5a (no change needed)~
- [x] ~https://github.com/helm/helm/commit/2cee4c6 (no change needed)~
- [x] ~https://github.com/helm/helm/commit/b065ffe (no change needed)~
- [x] ~https://github.com/helm/helm/commit/98e5006 (already implemented)~
- [x] ~https://github.com/helm/helm/commit/9bac0a4 (already implemented)~
- [x] ~https://github.com/helm/helm/commit/5b77335 (not applicable; `microbean-helm` only writes `.tar` files at the moment)~
- [x] ~https://github.com/helm/helm/commit/a78336a (no change needed)~
- [x] https://github.com/helm/helm/commit/2f252e9 (implemented)
- [x] https://github.com/helm/helm/commit/a66a39a (I effectively implemented this via gRPC health checks)
- [x] ~https://github.com/helm/helm/commit/13730b0 (no change needed)~
- [x] ~https://github.com/helm/helm/commit/3014b92 (not applicable)~
- [x] ~https://github.com/helm/helm/commit/3625241 (not applicable)~
- [ ] https://github.com/helm/helm/commit/141e015 (?)
- [ ] https://github.com/helm/helm/commit/2dd9b34 (may not be anything to do)

## 2.10.0 Commits

- [ ] https://github.com/helm/helm/commit/fbe8043
- [ ] https://github.com/helm/helm/commit/af80059
- [ ] https://github.com/helm/helm/commit/1e03f1b (reverted and re-added? Huh?)
- [ ] https://github.com/helm/helm/commit/458ba8c
- [ ] https://github.com/helm/helm/commit/0699ec4
- [ ] https://github.com/helm/helm/commit/32bd9d8
- [ ] https://github.com/helm/helm/commit/4e08a02
- [ ] https://github.com/helm/helm/commit/4d579bb (skip, I think)
- [ ] https://github.com/helm/helm/commit/

## 2.11.0 Commits

- [ ] https://github.com/helm/helm/commit/1634a51
- [ ] https://github.com/helm/helm/commit/10db6a6 (keeps getting put in, then reverted, then put in…)
- [ ] https://github.com/helm/helm/commit/6e8719e

## 2.12.0 Commits

- [ ] https://github.com/helm/helm/commit/7b821dd
- [ ] https://github.com/helm/helm/commit/82d01cb (values/requirements etc.)

## 2.12.2 Commits

- [ ] https://github.com/helm/helm/commit/c194e4a