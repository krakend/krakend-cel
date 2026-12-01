# krakend-cel

Evaluates [Common Expression Language (CEL)](https://cel.dev/) expressions to accept or reject requests and responses based on their content.

- **Powers:** [Conditional requests and responses](https://www.krakend.io/docs/endpoints/common-expression-language-cel/) in KrakenD Community Edition and Enterprise
- **Config namespace:** `validation/cel`
- **Go module:** `github.com/krakend/krakend-cel/v3`

> [!NOTE]
> **Using KrakenD?** You don't need this repository. The component is already built into the KrakenD binary: configure it as the [documentation](https://www.krakend.io/docs/endpoints/common-expression-language-cel/) explains.

## For Go developers

This is a component for the [Lura Project](https://luraproject.org/), the open source framework KrakenD is built on. To use it in your own Lura-based gateway:

```bash
go get github.com/krakend/krakend-cel/v3
```

## Contributing

Bug reports and pull requests are welcome in this repository. For questions about using KrakenD, see the [documentation](https://www.krakend.io/docs/) or open an issue in [KrakenD CE](https://github.com/krakend/krakend-ce/issues).

## License

Apache 2.0. See [LICENSE](LICENSE).
