# Packages, API, Configuration and Secrets

## Packages and API

- A package starts with a package comment explaining its responsibility:

  ```go
  // Package server implements the HTTP API.
  package server
  ```

- Public types and functions are documented; default behavior and limitations are
  stated explicitly:

  ```go
  // Server serves HTTP requests. MaxHeaderBytes limits request headers;
  // zero selects 1 MiB.
  type Server struct { ... }
  ```

- Dependencies are passed through constructor arguments or struct fields, not
  through global variables or `init()`:

  ```go
  func New(logger *slog.Logger, store Store) *Server
  ```

- Interfaces are declared next to the consumer and contain only the methods it
  needs:

  ```go
  // internal/server
  type Store interface {
      Get(ctx context.Context, id string) (Item, error)
  }
  ```

- `context.Context` is the first argument of functions that perform I/O. The
  context is not stored in structs and not replaced with `context.Background()`
  inside library code.

- Errors: `fmt.Errorf("operation: %w", err)`, check via `errors.Is`/`errors.As`.
  An error is either returned or logged — never both.

- Logger: `*slog.Logger` injected as a dependency. No global logger, no secrets in
  logs.

- Do not export a struct wholesale if only methods are needed externally; return an
  interface or pointer to a type with a small API.

- Avoid `util`/`common`/`helpers`: the package name should say what it does.

## Configuration and secrets

- Flags define process behavior; environment defines infrastructure and secrets.
- Environment variables use the app prefix: `<APP>_*`.
- Only `.env.example` with clearly test values is committed; `.env` is in
  `.gitignore`.
- Secrets are not logged and do not leak into metrics, events, or error messages.
- Configuration is validated at startup: on an invalid value the app exits with a
  clear error instead of running half-broken.

```go
type Config struct {
	Address string
	Timeout time.Duration
}

func FromEnv() (Config, error) {
	address := os.Getenv("<APP>_ADDRESS")
	if address == "" {
		address = "127.0.0.1:8080"
	}
	cfg := Config{Address: address, Timeout: 5 * time.Second}
	if raw := os.Getenv("<APP>_TIMEOUT"); raw != "" {
		d, err := time.ParseDuration(raw)
		if err != nil {
			return Config{}, fmt.Errorf("<APP>_TIMEOUT: %w", err)
		}
		cfg.Timeout = d
	}
	return cfg, nil
}
```

`.env.example`:

```dotenv
# Local examples only. Replace secrets before use outside a test environment.
<APP>_ADDRESS=127.0.0.1:8080
<APP>_TOKEN=change-me
```
