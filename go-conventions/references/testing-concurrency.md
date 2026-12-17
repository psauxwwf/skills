# Tests, Concurrency and Resources

## Tests

- Tests live next to code: `server.go` → `server_test.go`.

- Test package is the same (`package server`) when internals are needed;
  `package server_test` when only public API is tested.

- Table-driven tests for input parsing and edge cases:

  ```go
  func TestParse(t *testing.T) {
  	tests := []struct {
  		name    string
  		in      string
  		want    int
  		wantErr bool
  	}{
  		{name: "empty", in: "", wantErr: true},
  		{name: "valid", in: "42", want: 42},
  	}
  	for _, tt := range tests {
  		t.Run(tt.name, func(t *testing.T) {
  			got, err := Parse(tt.in)
  			if (err != nil) != tt.wantErr {
  				t.Fatalf("err = %v, wantErr %v", err, tt.wantErr)
  			}
  			if got != tt.want {
  				t.Fatalf("got %d, want %d", got, tt.want)
  			}
  		})
  	}
  }
  ```

- I/O is tested with `net.Pipe`, `httptest`, and `bytes.Buffer`, without real network
  dependencies and without `time.Sleep` when a channel can be used instead.

- A test does not require Docker, an external DB, or internet. Everything external
  goes through an interface and a fake.

- For concurrent code, `task test` already includes `-race`.

- Tests do not depend on execution order and do not share global state.

## Concurrency and resources

- Every goroutine has an owner and a stop path. Fire-and-forget is allowed only if
  the goroutine terminates by itself on context cancellation.
- `context` is cancelled top-down; the app shuts down cleanly on `SIGINT`/`SIGTERM`:
  stops accepting requests, waits for active ones, closes resources.
- Everything opened is closed: `defer rows.Close()`, `defer resp.Body.Close()`,
  `defer cancel()`.
- The HTTP client has timeouts; the server has `ReadHeaderTimeout` and reasonable
  body/header limits.
- Use `golang.org/x/sync/errgroup` for goroutine groups and collecting the first
  error.
- Do not buffer without limit: queues and channels have a bound, and overflow
  behavior is documented.
