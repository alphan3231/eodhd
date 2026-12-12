# eodhd

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A Go client for the [EODHD financial data API](https://eodhd.com/financial-apis/).
It provides historical prices, bulk end-of-day data, ticker listings, and exchange listings.

## Installation

Requires Go 1.26 or later. In your Go module:

```sh
go get github.com/paulschick/eodhd
```

## Quick start

Set `API_KEY` in your environment to your EODHD API token. The client
rejects an empty token, and your EODHD plan determines which data you
can request. Do not commit the token to source control.

```go
package main

import (
    "fmt"
    "log"
    "os"

    "github.com/paulschick/eodhd"
)

func main() {
    client, err := eodhd.NewClient(os.Getenv("API_KEY"))
    if err != nil {
        log.Fatal(err)
    }

    // A nil market code selects US. The two nil dates leave the range open.
    prices, response, err := client.OhlcvService.GetOhlcv(
        "AAPL", nil, eodhd.GetFormatJson(), nil, nil,
    )
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("status %d: %d daily prices\n", response.StatusCode, len(prices))
}
```

## Supported endpoints

| Data | Client call | Repository example |
| --- | --- | --- |
| Historical open, high, low, close, and volume | `client.OhlcvService.GetOhlcv` | [JSON](cmd/examples/json_request/main.go), [CSV](cmd/examples/csv_request/main.go) |
| Daily prices in bulk for an exchange | `client.BulkEodService.GetBulkEod` | [Bulk end-of-day](cmd/examples/bulk_eod/main.go) |
| Symbols on a selected exchange | `client.TickerService.GetTickers` | [Tickers](cmd/examples/tickers/main.go) |
| Available exchanges | `client.ExchangesService.GetExchanges` | [Exchanges](cmd/examples/exchanges/main.go) |

Where a service takes a format argument, pass `eodhd.GetFormatCsv()`
or `eodhd.GetFormatJson()` explicitly to select the response format.
`GetExchanges` does not take a format argument.

The client defaults to 75% of the advertised rate limit. To use a lower
proportion, pass `eodhd.SetPercentOfRateLimit(0.5)` as an option to
`eodhd.NewClient`. This does not change the limits imposed by EODHD.

## License

[MIT](LICENSE)
