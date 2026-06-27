# downloader

A multi-threaded, resumable, chunk-based HTTP file downloader for Go.

## Features

- **Dynamic chunk-based worker pool** — file is split into many small chunks; a fixed pool of workers pulls from a shared queue, so fast workers automatically grab more work. No long-tail bandwidth drop-off.
- **Direct pwrite (no merge)** — each worker writes directly to the final file at its chunk's offset via concurrent-safe `WriteAt`. No temp files, no merge step, 1× disk usage.
- **Chunk-bitmap resume** — every chunk completion is persisted to a `.dlstate` JSON file immediately. Restart after interruption skips already-finished chunks.
- **Chunk-level retry** — failed chunks retry with exponential backoff independently, without blocking other workers.
- **Graceful cancellation** — cancel the context (or send SIGINT) and in-flight state is saved; the next call resumes.
- **Robust probing** — HEAD with automatic fallback to ranged GET; handles servers that don't support HEAD (405/501) or Range (200).
- **Progress bar** — real-time percentage, speed, ETA, and per-chunk completion count on stderr.
- **Configurable** — concurrency, chunk size, retries, timeout, proxy, custom headers, SHA256 verification.

## Install

```bash
go get github.com/CycleZero/downloader
```

Requires Go 1.23+.

## Quick start

```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/CycleZero/downloader"
)

func main() {
	cfg := &downloader.Config{
		Concurrency: 8,           // 8 concurrent workers
		ChunkSize:   16 << 20,    // 16 MB per chunk (0 = auto)
		MaxRetries:  3,           // retry each chunk up to 3 times
		Resume:      true,        // enable chunk-bitmap resume
		Headers:     map[string]string{"Authorization": "Bearer <token>"},
	}

	dl := downloader.New(
		"https://example.com/big-file.bin",
		"./output.bin",
		cfg,
	)

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Minute)
	defer cancel()

	if err := dl.Download(ctx); err != nil {
		fmt.Printf("download failed: %v\n", err)
		return
	}
	fmt.Println("download complete!")
}
```

## Configuration

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `Concurrency` | `int` | 4 | Number of worker goroutines |
| `ChunkSize` | `int64` | auto | Bytes per chunk (0 = auto-select based on file size) |
| `MaxRetries` | `int` | 3 | Max retry attempts per chunk |
| `RetryBackoffBase` | `time.Duration` | 1s | Base delay for exponential backoff |
| `HTTPTimeout` | `time.Duration` | 0 (none) | Per-request timeout (0 = no timeout, -1 = 30s default) |
| `Headers` | `map[string]string` | nil | Custom HTTP headers (e.g. auth) |
| `ProxyURL` | `string` | env | Proxy URL (empty = use `HTTP_PROXY`/`HTTPS_PROXY`) |
| `Resume` | `bool` | false | Enable chunk-bitmap resume |
| `VerifyChecksum` | `bool` | false | Verify SHA256 after download |
| `ExpectedSHA256` | `string` | "" | Expected SHA256 hex digest for verification |
| `Logger` | `*zap.Logger` | nop | Structured logger |

## Resume

Set `Resume: true` to enable. The downloader writes a `<output>.dlstate` file recording which chunks are complete. If the download is interrupted (context cancel, SIGINT, crash), the next `Download()` call:

1. Probes the remote file size + ETag
2. Loads the state file
3. Validates: URL, file size, chunk size, ETag (if both sides have one) match
4. Skips chunks marked complete
5. Downloads only the remaining chunks

The state file is atomically written (temp file + rename) on every chunk completion, so a crash never loses more than the one in-flight chunk.

On successful completion, the state file is deleted automatically.

## Cancellation

Cancel the context to stop the download gracefully:

```go
ctx, cancel := context.WithCancel(context.Background())
go func() {
	// Cancel on SIGINT
	sigCh := make(chan os.Signal, 1)
	signal.Notify(sigCh, os.Interrupt)
	<-sigCh
	cancel()
}()

	err := dl.Download(ctx)
	if err != nil {
		// State is saved — just call Download() again to resume
	}
```

## How it works

```
probe (HEAD/ranged GET) → plan chunks → load resume state
    ↓
taskCh ← [chunk0, chunk1, ..., chunkN]
    ↓
worker pool (N goroutines)
    ├── worker0 → GET Range → pwrite @ offset
    ├── worker1 → GET Range → pwrite @ offset
    ├── ...
    └── workerN → GET Range → pwrite @ offset
    ↓
collector → first error cancels ctx → drain results
    ↓
SHA256 verify (optional) → save ETag → delete state
```

## License

MIT
