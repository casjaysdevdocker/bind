# TODO

- `.gitea/workflows/build.yml` from `gen-dockerfile actions` is missing (AI.md PART 7); only the legacy `docker.yaml` exists.
- Container reports healthy before `named` answers (20-60s after start).
- Some init.d error messages (`named-checkconf has failed`) go to stdout instead of stderr (AI.md rule 11).
- Upstream (casjay-dotfiles/scripts templates): `local.sh` stubs override script `*_local` hooks; the non-`RESET_ENV` start script writes no `/run/healthcheck` entry; the `.gitignore` template hides `rootfs` `tmp/` and `*.cache` sources; `gen-dockerfile` runs the installed `gen-script`, not the dev checkout's.
