## Optional MCP build (development)

Configure with `-DBUILD_WITH_MCP=ON` to build the local stdio adapter. The default remains OFF until the full MCP feature is qualified. CMake uses exactly Go 1.27.4 or downloads the official host archive with a pinned SHA256; no manual Go bootstrap is needed. Builds require network access for the pinned Go modules. Installed packages do not require Go, Python or Node.

The adapter is installed by the existing applications component and platform packaging, using the common product version and binary prefix. The only current tool is `server_info`; processing and job control are not yet available. Use the executable from the moved installation as the MCP client's stdio command.

Developer checks: enable `HDMAPPING_MCP_QUALITY=ON`, build `mcp-check` and `mcp-check-controls`; Linux amd64 additionally enables `HDMAPPING_MCP_RACE=ON` and runs `mcp-race`. These developer checks require Python 3 and, for race tests, cgo plus a C compiler. Only native single-architecture builds are currently supported.

After a full build with `BUILD_TESTING=ON`, check installation and relocation with:

```sh
python3 scripts/check_mcp_install.py --build-dir build --config Release --mcp ON
```

Use `--mcp OFF` for a fresh OFF build. Existing platform CI runs both variants on MCP development branches and checks their installed and packaged contents. The check moves the product into a path with spaces and Polish characters; the MCP subprocess runs with an empty PATH. This is an MCP packaging check, not qualification of every GUI application or Windows 11.

This page documents MCP development in the [dlubom/HDMapping fork](https://github.com/dlubom/HDMapping/tree/mcp/development). See the [P01 acceptance report](https://github.com/dlubom/HDMapping/blob/mcp/development/plans/mcp/results/P01.md) for verified checks and open platform requirements.
