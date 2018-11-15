## Foreman / Rails server

Either run rails server, or foreman if a `Procfile.dev` is found

```bash
rsl() {
  if [ -f "Procfile.dev" ]; then
    foreman start -f Procfile.dev "$@"
  else
    rails server -b 0.0.0.0 "$@"
  fi
}
```