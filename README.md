# :owl: Poldi

Personal bucket for lovely [Scoop](https://scoop.sh/).\
Made for personal use, free for everyone.

## Usage

```powershell
scoop bucket add poldi https://github.com/aliesbelik/poldi
# Recommended, but you can omit the bucket name most of the time
scoop install poldi/<app>
```

## Apps

> Only apps NOT available in `scoop bucket known` buckets.

<details>
  <summary><strong>AI assistants / Agentic development</strong></summary>

- [abtop](https://github.com/graykode/abtop) - Like btop, but for AI coding agents.
- [lazyskills](https://github.com/alvinunreal/lazyskills) - A blazing-fast terminal UI for managing agent skills.
- [tgpt](https://github.com/aandrew-me/tgpt) - AI Chatbots in terminal without needing API keys.
- [yai](https://github.com/ekkinox/yai) - AI powered terminal assistant.

</details>

<details>
  <summary><strong>Anti-censorship</strong></summary>

- [bepass](https://github.com/bepass-org/bepass) - A simple DPI bypass tool written in Go.
- [byedpi](https://github.com/hufrea/byedpi) - Bypass DPI.
- [spoofdpi](https://github.com/xvzc/SpoofDPI) - A simple and fast anti-censorship tool written in Go.

</details>

<details>
  <summary><strong>Benchmarking</strong></summary>

- [ali](https://github.com/nakabonne/ali) - A HTTP load testing tool capable of performing real-time analysis, inspired by `vegeta` and `jplot`.
- [beast](https://github.com/jjmrocha/beast) - Stress testing tool for RESTful APIs.
- [blast](https://github.com/dave/blast) - A simple, protocol agnostic tool for API load testing and batch jobs, written in Go.
- [cassowary](https://github.com/rogerwelin/cassowary) - Modern cross-platform HTTP load testing tool written in Go, inspired by `k6`, `ab` & `httpstat`.
- [clobbr-cli](https://github.com/parsecph/clobbr) - A CLI tool to test API endpoint speed.
- [fortio](https://github.com/fortio/fortio) - A HTTP/gRPC load testing library, CLI tool, advanced echo server and web UI written in Go.
- [gobench](https://github.com/EricNeid/go-bench) - HTTP/HTTPS load testing and benchmarking tool written in Go.
- [gocannon](https://github.com/kffl/gocannon) - Performance-focused HTTP load testing tool written in Go.
- [goku](https://github.com/k-nasa/goku) - A HTTP load testing application written in Rust.
- [goku-bench](https://github.com/jcaromiq/goku) - Another HTTP load testing application written in Rust, inspired by `drill` and `vegeta`.
- [gopayloader](https://github.com/domsolutions/gopayloader) - HTTP/S benchmark/load testing cross-platform tool with optional JWT generation, inspired by `bombardier`.
- [hey](https://github.com/rakyll/hey) - HTTP load generator, ApacheBench (`ab`) replacement.
- [hloader](https://github.com/rsevilla87/hloader) - An easy to use HTTP load testing tool.
- [ntttcp](https://github.com/microsoft/ntttcp) - A Windows network throughput benchmarking tool.
- [pewpew](https://github.com/bengadbois/pewpew) - A flexible HTTP CLI stress testing tool for websites and web services, written in Go.
- [reqstress](https://github.com/utkusen/reqstress) - A benchmarking & stressing tool that can send raw HTTP requests, written in Go.
- [rewrk](https://github.com/lnx-search/rewrk) - A modern HTTP framework benchmarking tool written in Rust, supporting HTTP/1 and HTTP/2 benchmarks.
- [rip](https://github.com/bjarneo/rip) - An HTTP load testing and UDP flood attack tool written in Go.
- [terjang](https://github.com/andylibrian/terjang) - Scalable HTTP load testing tool built on `vegeta`.

</details>

<details>
  <summary><strong>Database</strong></summary>

- [dblab](https://github.com/danvergara/dblab) - A fast and lightweight interactive terminal based UI application for PostgreSQL, MySQL and SQLite3, written in Go.
- [pgweb](https://github.com/sosedoff/pgweb) - Simple web-based and cross platform PostgreSQL database explorer written in Go.
- [rsql](https://github.com/theseus-rs/rsql) - Command line SQL interface for relational databases and common data file formats.
- [sqluv](https://github.com/nao1215/sqluv) - Simple terminal UI for RDBMS & CSV/TSV/LTSV from local storage, HTTPS, and Amazon S3.
- [vi-mongo](https://github.com/kopecmaciej/vi-mongo) - MongoDB TUI manager designed to simplify data visualization and quick manipulation.
- [vi-sql](https://github.com/kopecmaciej/vi-sql) - A keyboard-driven TUI for SQL databases.

</details>

<details>
  <summary><strong>Development</strong></summary>

- [cpa](https://github.com/ysawa0/create-python-app) - A CLI tool for ultra fast setup of Rust & Python projects.
- [ktor-cli](https://github.com/ktorio/ktor-cli) - Command-line tool for creating Ktor projects.
- [vscli](https://github.com/michidk/vscli) - A CLI/TUI which makes it easy to launch VS Code projects, with a focus on dev containers.

</details>

<details>
  <summary><strong>DevOps</strong></summary>

- [awless-ro](https://github.com/theazz/awless-ro) - Read-only AWS CLI, maintained fork of `awless`.
- [az-tui](https://github.com/IAL32/az-tui) - A terminal UI for managing Azure Container Apps.
- [bast](https://github.com/ellipse-software/bast) - Browse SSH hosts, sync cloud VMs, manage keys, and connect from the terminal.
- [cloudlens](https://github.com/one2nc/cloudlens) - A `k9s` like CLI for AWS and GCP.
- [ctlptl](https://github.com/tilt-dev/ctlptl) - A CLI for declaratively setting up local Kubernetes clusters.
- [dcv](https://github.com/tokuhirom/dcv) - TUI viewer for docker-compose.
- [dibo](https://github.com/anton-fuji/dibo) - A Go-based CLI to generate .dockerignore files, inspired by `gibo`.
- [dry](https://github.com/moncho/dry) - A terminal application to manage and monitor Docker containers.
- [dssh](https://github.com/madLinux7/dssh) - A (CLI & TUI) SSH connection manager.
- [gocker](https://github.com/pommee/gocker) - A TUI tool for Docker management.
- [gonzo](https://github.com/control-theory/gonzo) - A Go based TUI log analysis tool inspired by `k9s`.
- [helmify](https://github.com/arttor/helmify) - A CLI tool to create Helm charts from Kubernetes YAMLs.
- [helmsman](https://github.com/mkubaczyk/helmsman) - A Helm charts as code tool to automate the deployment/management of Helm charts from version controlled code.
- [helmsniff](https://github.com/VahidR/helmsniff) - A CLI tool to scan rendered Kubernetes/Helm manifests for security misconfigurations.
- [k10s](https://github.com/p10node/k10s) - An interactive TUI for Kubernetes cluster management.
- [kafkactl](https://github.com/deviceinsight/kafkactl) - A CLI tool for managing Apache Kafka.
- [kafta](https://github.com/electric-saw/kafta) - A modern non-JVM command-line for managing Kafka clusters written in Go.
- [kail](https://github.com/boz/kail) - Kubernetes log viewer.
- [kcli](https://github.com/cswank/kcli) - A Kafka read-only command-line browser.
- [kdash](https://github.com/kdash-rs/kdash) - A simple and fast dashboard for Kubernetes.
- [kl](https://github.com/robinovitch61/kl) - An interactive Kubernetes log viewer for your terminal.
- [ktea](https://github.com/jonas-grgt/ktea) - Kafka TUI client.
- [ku](https://github.com/bjarneo/ku) - A fast, keyboard-driven Kubernetes TUI.
- [kube-capacity](https://github.com/robscott/kube-capacity) - A simple CLI that provides an overview of the resource requests, limits, and utilization in a Kubernetes cluster.
- [kubectl-explore](https://github.com/keisku/kubectl-explore) - A better `kubectl explain` with the fuzzy finder.
- [kubedump](https://github.com/msfidelis/kubedump) - Simple tool to dump and restore Kubernetes resources.
- [kubestr](https://github.com/kastenhq/kubestr) - A collection of tools to discover, validate and evaluate Kubernetes storage options.
- [kubetui](https://github.com/sarub0b0/kubetui) - A TUI tool for real-time monitoring and exploration of Kubernetes resources.
- [kubewall](https://github.com/kubewall/kubewall) - A single binary Kubernetes dashboard to manage multiple clusters.
- [layerx](https://github.com/deveshctl/layerx) - Terminal-based Docker image layer inspector.
- [lazykube](https://github.com/TNK-Studio/lazykube) - A terminal UI to manage K8s cluster.
- [netfetch](https://github.com/deggja/netfetch) - Kubernetes tool for scanning clusters for network policies and identifying unprotected workloads.
- [oxker](https://github.com/mrjackwills/oxker) - A simple TUI to view & control Docker containers.
- [prom2json](https://github.com/prometheus/prom2json) - A tool to scrape a Prometheus client and dump the result as JSON.
- [sake](https://github.com/alajmo/sake) - A task runner for local and remote hosts.
- [sou](https://github.com/knqyf263/sou) - A TUI tool for exploring files in container image layers.
- [tanka](https://github.com/grafana/tanka) - A robust configuration utility for Kubernetes cluster, powered by the Jsonnet language.
- [taws](https://github.com/huseyinbabal/taws) - A terminal-based AWS resource viewer and manager.
- [termora](https://github.com/TermoraDev/termora) - A cross-platform terminal emulator and SSH client.
- [terrap](https://github.com/sirrend/terrap-cli) - A CLI tool to scan your infrastructure and identify any required changes.
- [tfmv](https://github.com/suzuki-shunsuke/tfmv) - Rename Terraform resources, data sources, and modules and generate moved blocks.
- [tfsort](https://github.com/AlexNabokikh/tfsort) - A CLI utility to sort Terraform variables and outputs.
- [tfui](https://github.com/SayYoungMan/tfui) - Interactive terminal UI for Terraform plan/apply workflows.
- [tpm](https://github.com/Madh93/tpm) - A package manager for Terraform providers.
- [tredis](https://github.com/huseyinbabal/tredis) - A terminal-based Redis data viewer and manager.
- [updo](https://github.com/Owloops/updo) - Uptime monitoring CLI tool with alerting and advanced settings.
- [werf](https://github.com/werf/werf) - A CNCF Sandbox CLI tool to implement full-cycle CI/CD to Kubernetes easily.
- [yc](https://cloud.yandex.ru/docs/cli/) - CLI for Yandex Cloud.

</details>

<details>
  <summary><strong>Git / GitHub</strong></summary>

- [brows](https://github.com/rubysolo/brows) - A CLI GitHub release browser.
- [ghdl](https://github.com/yaonyan/ghdl) - A convenient way to download GitHub release binaries from the command line.
- [ghir](https://github.com/suzuki-shunsuke/ghir) - A CLI making GitHub Releases immutable.
- [ghs](https://github.com/sonatard/ghs) - A CLI utility for searching GitHub repository.
- [giff](https://github.com/bahdotsh/giff) - A terminal-based Git diff viewer with interactive rebase capabilities.
- [git-extras](https://github.com/tj/git-extras) - Git utilities: repo summary, repl, changelog population, author commit percentages and more.
- [git-sync](https://github.com/AkashRajpurohit/git-sync) - A CLI tool to backup and sync your Git repositories.
- [gitql](https://github.com/filhodanuvem/gitql) - A Git query language.
- [gitwig](https://github.com/tareqmy/gitwig) - A lightweight, keyboard-driven alternative to SourceTree and `lazygit`.
- [grut](https://github.com/jongio/grut) - A terminal file explorer with full Git and GitHub integration, AI chat, and reactive panels.
- [gwm](https://github.com/kbrdn1/gwm-cli) - A Git worktree manager (CLI + TUI).
- [gwq](https://github.com/d-kuro/gwq) - Git worktree manager with fuzzy finder.
- [lazyactions](https://github.com/nnnkkk7/lazyactions) - A TUI to visualize and manage GitHub Actions.
- [lazyworktree](https://github.com/chmouel/lazyworktree) - Easy Git worktree management for the terminal.
- [octoscan](https://github.com/synacktiv/octoscan) - A static vulnerability scanner for GitHub Action workflows.
- [pinact](https://github.com/suzuki-shunsuke/pinact) - A CLI to pin GitHub Actions and Reusable Workflows.
- [pinata](https://github.com/caarlos0/pinata) - A GitHub Actions pinning utility.
- [ratchet](https://github.com/sethvargo/ratchet) - A tool for securing CI/CD workflows with version pinning.
- [wrkflw](https://github.com/bahdotsh/wrkflw) - A command-line tool for validating and executing GitHub Actions workflows locally.
- [xget](https://github.com/camalot/xget) - Easily install prebuilt binaries from GitHub (updated fork of `eget`).

</details>

<details>
  <summary><strong>Infosec</strong></summary>

- [naabu](https://github.com/projectdiscovery/naabu) - A fast port scanner written in Go with a focus on reliability and simplicity.
- [s3scanner](https://github.com/sa7mon/S3Scanner) - Scan for misconfigured S3 buckets across S3-compatible APIs.

</details>

<details>
  <summary><strong>Media</strong></summary>

- [climp](https://github.com/olivier-w/climp) - Minimal CLI media player for local files, URLs, and playlists.

</details>

<details>
  <summary><strong>Misc</strong></summary>

- [anew](https://github.com/tomnomnom/anew) - A tool for adding new lines to files, skipping duplicates.
- [assh](https://github.com/moul/assh) - A transparent wrapper that adds support for regex, aliases, gateways, dynamic hostnames, graphviz, json output, yaml configuration, and more to SSH.
- [bed](https://github.com/itchyny/bed) - Binary editor written in Go.
- [bine](https://github.com/hymkor/bine) - A fast terminal hex editor for large files and pipelines.
- [binjr](https://github.com/binjr/binjr) - A standalone time series data browser.
- [cell](https://github.com/garritfra/cell) - A fast terminal spreadsheet editor with Vim keybindings.
- [certinfo](https://github.com/pete911/certinfo) - Print X.509 certificate info.
- [changie](https://github.com/miniscruff/changie) - Automated changelog tool for preparing releases with lots of customization options.
- [chroncal](https://github.com/DouglasdeMoura/chroncal) - Terminal-first calendar, todo, and journal manager with iCalendar (RFC 5545) support and CalDAV sync.
- [codeshot](https://github.com/securekomodo/codeshot) - Terminal tool to turn code into an image.
- [convco](https://github.com/convco/convco) - A Conventional Commits CLI tool.
- [csvi](https://github.com/hymkor/csvi) - Terminal CSV editor.
- [csvq](https://github.com/mithrandie/csvq) - A CLI tool to operate CSV with SQL-like query.
- [cq](https://github.com/baldimario/cq) - High-performance SQL query engine for CSV files.
- [dawn](https://github.com/andrewmd5/dawn) - A distraction-free writing environment with live markdown rendering.
- [dirx](https://github.com/chrisant996/dirx) - The `dir` command, extended.
- [diskus](https://github.com/sharkdp/diskus) - A minimal, fast alternative to `du -sh`.
- [diskusage](https://github.com/chenquan/diskusage) - A CLI tool for showing disk usage.
- [dlm](https://github.com/agourlay/dlm) - Minimal HTTP download manager.
- [dnglab](https://github.com/dnglab/dnglab) - Camera RAW to DNG file format converter.
- [doxx](https://github.com/bgreenwell/doxx) - A fast, terminal-native document viewer for MS Word (.docx) files.
- [dsq](https://github.com/multiprocessio/dsq) - CLI tool for running SQL queries against JSON, CSV, Excel, Parquet, and more.
- [ego](https://github.com/koki-develop/ego) - An `echo` alternative written in Go.
- [ente-cli](https://github.com/ente/ente) - A CLI utility for exporting data from Ente Photos.
- [envfetch](https://github.com/ankddev/envfetch) - Lightweight cross-platform CLI tool for working with environment variables.
- [epoch](https://github.com/sj14/epoch) - Easily convert epoch timestamps to human-readable formats and vice versa.
- [filebrowser](https://github.com/filebrowser/filebrowser) - Web file browser.
- [flog](https://github.com/mingrammer/flog) - A fake log generator for common log formats.
- [fm](https://github.com/mistakenelf/fm) - A terminal based file manager.
- [freeze](https://github.com/charmbracelet/freeze) - Generate images of code and terminal output.
- [ftdv](https://github.com/wtnqk/ftdv) - File Tree Diff Viewer, a terminal-based diff viewer.
- [g](https://github.com/Equationzhao/g) - Powerful and cross-platform `ls` built for modern terminal.
- [gat](https://github.com/koki-develop/gat) - A `cat` alternative written in Go.
- [gchecksum](https://github.com/Glavo/gchecksum) - Generate hash checksum for directory and verify file integrity.
- [goawk](https://github.com/benhoyt/goawk) - A POSIX-compliant AWK interpreter written in Go, with CSV support.
- [gocloc](https://github.com/hhatto/gocloc) - A little fast cloc (Count Lines Of Code), written in Go.
- [godap](https://github.com/Macmod/godap) - A complete TUI for LDAP.
- [godu](https://github.com/viktomas/godu) - Simple CLI utility helping to discover large files/folders.
- [gokey](https://github.com/cloudflare/gokey) - A simple vaultless password manager in Go.
- [gomi](https://github.com/babarot/gomi) - A simple CLI trash tool, written in Go.
- [got](https://github.com/melbahja/got) - Simple and fast concurrent downloade, written in Go.
- [gotz](https://github.com/merschformann/gotz) - A simple CLI timezone info tool.
- [gvm](https://github.com/andrewkroh/gvm) - Go Version Manager, written in Go.
- [hevi](https://codeberg.org/arnauc/hevi) - Hex viewer.
- [hexpatch](https://github.com/Etto48/HexPatch) - A binary patcher and editor written in Rust with TUI.
- [hextazy](https://github.com/0xfalafel/hextazy) - A coloful hexadecimal editor.
- [hf](https://github.com/sorairolake/hf) - Cross-platform hidden file library and utility.
- [hgrep](https://github.com/rhysd/hgrep) - Grep with human-friendly search results.
- [hq](https://github.com/orf/html-query) - Like `jq`, but for HTML.
- [humanlog](https://github.com/humanlogio/humanlog) - Read logs from stdin and prints them back to stdout, but prettier.
- [hvm](https://github.com/jmooring/hvm) - Hugo Version Manager.
- [hwatch](https://github.com/blacknon/hwatch) - A modern alternative to the watch command, records the differences in execution results and can check this differences at after.
- [jj](https://github.com/tidwall/jj) - JSON Stream Editor, a command line utility that provides a fast and simple way to retrieve or update values from JSON documents.
- [jlv](https://github.com/hedhyw/json-log-viewer) - Interactive viewer for JSON logs.
- [jql](https://github.com/yamafaktory/jql) - A JSON Query Language CLI tool.
- [json-tui](https://github.com/ArthurSonzogni/json-tui) - JSON terminal UI made in C++.
- [jvms](https://github.com/ystyle/jvms) - JDK Version Manager (JVMS) for Windows.
- [keep-alive](https://github.com/stigoleg/keep-alive) - A lightweight, cross-platform utility to prevent system from going to sleep.
- [keep-sorted](https://github.com/google/keep-sorted) - A language-agnostic formatter that sorts lines between two markers in a larger file.
- [kure](https://github.com/GGP1/kure) - Cross-platform CLI password manager with sessions.
- [lazymark](https://github.com/MathiasDrizzy/lazymark) - Lazy markdown notes, tasks and a Kanban board in your terminal.
- [ldapx](https://github.com/Macmod/ldapx) - Flexible LDAP proxy to inspect & transform all LDAP packets generated by other tools on the fly.
- [leaf](https://github.com/RivoLink/leaf) - A terminal-based Markdown previewer with a GUI-like experience.
- [livediff](https://github.com/SoCkEt7/Livediff) - A lightweight TUI companion to `git diff` for generators, refactors, migrations, formatters, and config edits.
- [lnko](https://github.com/luanvil/lnko) - Simple `stow`-like dotfile linker.
- [loggo](https://github.com/aurc/loggo) - A powerful terminal app for structured log streaming.
- [lsoff](https://github.com/yutat23/lsoff) - A CLI / TUI utility to display listening TCP/UDP ports.
- [lstr](https://github.com/bgreenwell/lstr) - A fast, minimalist directory tree viewer, written in Rust.
- [meteor](https://github.com/stefanlogue/meteor) - A highly configurable CLI tool for writing Conventional Commits.
- [mq-tui](https://github.com/harehare/mq-tui) - A TUI for the `mq` Markdown processor.
- [neohtop-cli](https://github.com/Abdenasser/neohtop-cli) - A cross-platform terminal process monitor with btop-style visualizations.
- [oq](https://github.com/plutov/oq) - A terminal-based OpenAPI Specification viewer.
- [omnidiff](https://github.com/ivankovic/omnidiff) - Fast, robust, accurate content-aware diffing.
- [parm](https://github.com/alxrw/parm) - Cross-platform package manager for GitHub Releases.
- [pdu](https://github.com/KSXGitHub/parallel-disk-usage) - Highly parallelized, blazing fast directory tree analyzer.
- [phraze](https://github.com/sts10/phraze) - Generate random passphrases.
- [pik](https://github.com/jacek-kurlit/pik) - A command line tool that helps to find and kill process.
- [qrtool](https://github.com/sorairolake/qrtool) - A command-line utility for encoding or decoding QR code.
- [query-json](https://github.com/davesnx/query-json) - Faster, simpler and more portable implementation of `jq` in Reason.
- [qv](https://github.com/timvw/qv) - A simple CLI to quickly view your data.
- [rovr](https://github.com/NSPC911/rovr) - A stylish, batteries-included terminal file manager.
- [rjq](https://github.com/mainak55512/rjq) - Simple and fast JSON filtering tool written in Rust.
- [rq](https://github.com/dflemstr/rq) - Record Query, a tool for doing record analysis and transformation.
- [schemacheck](https://github.com/adrielp/schemacheck) - A CLI utility to validate YAML and JSON files against a schema written in Go.
- [see](https://github.com/guilhermeprokisch/see) - A `cat` for the terminal with advanced code viewing, Markdown rendering, syntax highlighting, images view and more.
- [serpl](https://github.com/yassinebridi/serpl) - A simple terminal UI for search and replace, ala VS Code.
- [sheets](https://github.com/maaslalani/sheets) - Terminal based spreadsheet tool.
- [sqly](https://github.com/nao1215/sqly) - A powerful command-line tool to execute SQL against CSV, TSV, LTSV, JSON, and Microsoft Excel files.
- [srgn](https://github.com/alexpovel/srgn) - A `grep`-like tool which understands source code syntax and allows for manipulation in addition to search.
- [stew](https://github.com/marwanhawari/stew) - An independent package manager for compiled binaries.
- [streamtop](https://github.com/Jorji49/streamtop) - Terminal HLS, DASH, and IPTV stream monitor.
- [sttr](https://github.com/abhimanyu003/sttr) - Command-line application to perform various operations on strings.
- [swpui](https://github.com/beeb/swpui) - A TUI utility to search and replace text, with a focus on ergonomics, speed and case-awareness in source code.
- [tdu](https://github.com/josephpaul0/tdu) - Top Disk Usage, a command-line tool to estimate the disk space occupied by all files in a given path.
- [termframe](https://github.com/pamburus/termframe) - Terminal output SVG screenshot tool.
- [textql](https://github.com/dinedal/textql) - Execute SQL against structured text like CSV or TSV.
- [treemd](https://github.com/epistates/treemd) - A (TUI/CLI) markdown navigator with tree-based structural navigation.
- [unfurl](https://github.com/tomnomnom/unfurl) - Pull out bits of URLs provided on stdin.
- [waitforit](https://github.com/maxclaus/waitforit) - Wait until an address becomes available.
- [xleak](https://github.com/bgreenwell/xleak) - A fast terminal Excel viewer with an interactive TUI.
- [xled](https://github.com/excelano/xled) - A CLI for transforming CSV and DSV cells with `sed`-like substitutions, `awk`-style fields and Excel-style ranges in the terminal.
- [xq](https://github.com/MiSawa/xq) - Pure Rust implementation of `jq`.
- [xurls](https://github.com/mvdan/xurls) - Extract URLs from text.
- [yh](https://github.com/andreazorzetto/yh) - A dummy syntax highlighter to bring colours to YAML output, `jq` style.
- [yj](https://github.com/sclevine/yj) - Convert between YAML, TOML, JSON, and HCL.
- [zat](https://github.com/neurocyte/zat) - A syntax highlighting `cat` like utility.

</details>

<details>
  <summary><strong>Network</strong></summary>

- [blip](https://github.com/picogeeks/blip) - A lightweight, native internet speed test TUI and CLI written in Rust.
- [cdncheck](https://github.com/projectdiscovery/cdncheck) - An utility to detect various technology for a given IP address.
- [cdntest](https://github.com/Redundancy/cdntest) - A CLI tool for gathering info in order to debug CDN connection issues without requiring end users to install and use complicated tools.
- [cfspeedtest](https://github.com/code-inflation/cfspeedtest) - Unofficial CLI for speed.cloudflare.com.
- [cidr](https://github.com/bschaatsbergen/cidr) - A CLI tool to perform various actions on CIDR ranges.
- [dnsping](https://github.com/fortio/dnsping) - DNS ping utility to check packet loss and latency issues with DNS servers.
- [dnstrace](https://github.com/rs/dnstrace) - A DNS resolution tracing tool, performs a DNS resolution by tracing the delegation path from the root name servers, and by following the CNAME chain.
- [doh](https://github.com/mxssl/doh) - Simple DNS-over-HTTPS CLI client for Cloudflare.
- [dstp](https://github.com/ycd/dstp) - Run common networking tests against any site.
- [dt](https://github.com/42wim/dt) - DNS tool to display information about your domain.
- [fast](https://github.com/ddo/fast) - Minimal zero-dependency utility for testing your internet download speed from terminal.
- [goreplay](https://github.com/probelabs/goreplay) - A network monitoring tool which can record live traffic, and use it for shadowing, load testing, monitoring and detailed analysis.
- [gossl](https://github.com/vvrnv/gossl) - Simple CLI app for checking SSL certificates written in Go.
- [httpmonitor](https://github.com/ricoberger/httpmonitor) - A small TUI application to monitor a single or multiple targets.
- [httpie-go](https://github.com/nojima/httpie-go) - `httpie`-like HTTP client written in Go.
- [httprobe](https://github.com/tomnomnom/httprobe) - Take a list of domains and probe for working HTTP and HTTPS servers.
- [httpx](https://github.com/projectdiscovery/httpx) - A fast and multi-purpose HTTP toolkit allows to run multiple probers using `retryablehttp` library.
- [mapcidr](https://github.com/projectdiscovery/mapcidr) - An utility program to perform multiple operations for a given subnet/CIDR ranges.
- [mturoute](https://elifulkerson.com/projects/mturoute.php) - Eli Fulkerson's CLI tool analogous to `ping` and `traceroute`, which finds the maximum MTU between you and another host by passing ICMP requests with differing payload size.
- [multicurl](https://github.com/fortio/multicurl) - Fetch an URL from all the IPs of a given host.
- [pingu](https://github.com/sheepla/pingu) - Ping command implementation but with Pingu ASCII art, written in Go.
- [pingy](https://github.com/trinhminhtriet/pingy) - A fast, concurrent Rust-based ping tool with real-time updates & visual charts.
- [proxify](https://github.com/projectdiscovery/proxify) - Swiss Army knife proxy tool for HTTP/HTTPS traffic capture, manipulation and replay written in Go.
- [speedbump](https://github.com/kffl/speedbump) - TCP proxy for simulating variable, yet predictable network latency.
- [speedtest-go](https://github.com/showwin/speedtest-go) - CLI and Go API to test internet speed using speedtest.net.
- [sping](https://github.com/LambdaBytes/sping) - A modern, cross-platform ping with real-time diagnostics, network context, quality scoring, and multi-target monitoring.
- [tcping-go](https://github.com/cloverstd/tcping) - Ping over a TCP connection, like `tcping`, written in Go.
- [tlsx](https://github.com/projectdiscovery/tlsx) - Fast and configurable TLS grabber focused on TLS based data collection.
- [whris](https://github.com/harakeishi/whris) - A CLI tool to display management information for IPs associated with the domain.
- [zns](https://github.com/znscli/zns) - A CLI tool for querying DNS records with readable, colored output.

</details>

<details>
  <summary><strong>Productivity</strong></summary>

- [bartib](https://github.com/nikolassv/bartib) - A simple timetracker for the command line.
- [chrono](https://github.com/gochrono/chrono) - A fast time tracking tool, written in Go.
- [ck-cli](https://github.com/clippingkk/cli) - A CLI tool to parse Amazon's My Clippings.txt to JSON format.
- [cleed](https://github.com/radulucut/cleed) - A simple feed reader for the command line.
- [dijo](https://github.com/oppiliappan/dijo) - Scriptable, curses-based, digital habit tracker.
- [feedo](https://github.com/ricardodantas/feedo) - A stunning terminal RSS reader built with Rust and ratatui.
- [hmm](https://github.com/samwho/hmm) - A small command-line note-taking app written in Rust.
- [klog](https://github.com/jotaen/klog) - A plain-text file format and a command line tool for time tracking.
- [lazyjira](https://github.com/textfuel/lazyjira) - Terminal UI for Jira.
- [mani](https://github.com/alajmo/mani) - CLI tool to help you manage repositories.
- [openpomodoro-cli](https://github.com/open-pomodoro/openpomodoro-cli) - A command-line Pomodoro tracker which uses the Open Pomodoro Format.
- [todoist-cli](https://github.com/sachaos/todoist) - Todoist CLI client, written in Golang.
- [toney](https://github.com/SourcewareLab/Toney) - A fast, lightweight, terminal-based note-taking app.
- [tt](https://github.com/caarlos0/tasktimer) - A dead simple TUI task timer.
- [tuifeed](https://github.com/veeso/tuifeed) - A terminal feed reader with a fancy UI.
- [yatto](https://github.com/handlebargh/yatto) - Interactive version-controlled todo-list for the command-line.

</details>

<details>
  <summary><strong>Testing</strong></summary>

- [ain](https://github.com/jonaslu/ain) - A terminal API client, alternative to `postman`, `paw` or `insomnia`.
- [chiko](https://github.com/felangga/chiko) - A TUI gRPC client.
- [claws](https://github.com/thehowl/claws) - An interactive command-line client for testing WebSockets servers.
- [curli](https://github.com/trinhminhtriet/curli) - A lightweight, user-friendly interface for `curl`, blending the simplicity of `HTTPie` with the robust functionality of `curl`.
- [grpc-client-cli](https://github.com/vadimi/grpc-client-cli) - Generic gRPC command-line client.
- [grpcui](https://github.com/fullstorydev/grpcui) - An interactive web UI for gRPC, along the lines of `postman`.
- [gurl](https://github.com/geekyharsh05/gurl) - A fast, reliable HTTP client with JSON support and intuitive syntax, inspired by `curl`.
- [hetty](https://github.com/dstotijn/hetty) - An HTTP toolkit for security research.
- [hitt](https://github.com/hougesen/hitt) - File-based HTTP testing tool focused on speed and simplicity.
- [httplab](https://github.com/qustavo/httplab) - An interactive web server written in Go.
- [hulak](https://github.com/xaaha/hulak) - Lightweight file-based API client for terminal nerds.
- [hyperlink](https://github.com/untitaker/hyperlink) - A command-line tool to find broken links in your static site.
- [jwt-ui](https://github.com/jwt-rs/jwt-ui) - A terminal UI for decoding/encoding JSON Web Tokens.
- [lazycurl](https://github.com/kbrdn1/LazyCurl) - A powerful TUI HTTP client.
- [mado](https://github.com/akiomik/mado) - A fast Markdown linter written in Rust.
- [memtui](https://github.com/nnnkkk7/memtui) - A modern, intuitive TUI client for Memcached, built with Go.
- [mqttui](https://github.com/EdJoPaTo/mqttui) - Subscribe to a MQTT Topic or publish something quickly from the terminal.
- [muffet](https://github.com/raviqqe/muffet) - Fast website link checker in Go.
- [nap](https://github.com/davesheldon/nap) - A command-line tool that utilizes YAML files to test APIs.
- [payk](https://github.com/yusupkhemraev/payk) - Keyboard-first TUI HTTP client.
- [pict](https://github.com/microsoft/pict) - Pairwise Independent Combinatorial Tool.
- [plumber](https://github.com/streamdal/plumber) - A swiss army knife CLI tool for interacting with Kafka, RabbitMQ and other messaging systems.
- [resto](https://github.com/abdfnx/resto) - Send pretty HTTP & API requests with TUI.
- [t-req](https://github.com/tensorix-labs/t-req) - A lightweight HTTP/REST client for testing APIs directly from `.http` files.
- [trubka](https://github.com/xitonix/trubka) - A CLI tool for Kafka.
- [wombat](https://github.com/rogchap/wombat) - Cross platform gRPC client.

</details>

<details>
  <summary><strong>Migrated</strong></summary>

- [atac](https://github.com/Julien-cpsn/ATAC) - Migrated, use `main/atac`.
- [atlas](https://github.com/ariga/atlas) - Migrated, use `main/atlas(-community)`.
- [bandwhich](https://github.com/imsnif/bandwhich) - Migrated, use `main/bandwhich`.
- [bombardier](https://github.com/codesenberg/bombardier) - Migrated, use `main/bombardier`.
- [curlie](https://github.com/rs/curlie) - Migrated, use `main/curlie`.
- [ddosify](https://github.com/ddosify/ddosify) - Migrated, use `main/ddosify`.
- [diffnav](https://github.com/dlvhdr/diffnav) - Migrated, use `main/diffnav`.
- [dnslookup](https://github.com/ameshkov/dnslookup) - Migrated, use `main/dnslookup`.
- [dnsproxy](https://github.com/AdguardTeam/dnsproxy) - Migrated, use `main/dnsproxy`.
- [dnsx](https://github.com/projectdiscovery/dnsx) - Migrated, use `main/dnsx`.
- [doggo](https://github.com/mr-karan/doggo) - Migrated, use `main/doggo`.
- [dyff](https://github.com/homeport/dyff) - Migrated, use `main/dyff`.
- [eget](https://github.com/zyedidia/eget) - Migrated, use `extras/eget`.
- [flamelens](https://github.com/YS-L/flamelens) - Migrated, use `extras/flamelens`.
- [focus](https://github.com/ayoisaiah/focus) -  Migrated, use `extras/focus`.
- [fresh](https://github.com/sinelaw/fresh) - Migrated, use `main/fresh`.
- [ghgrab](https://github.com/abhixdd/ghgrab) - Migrated, use `main/ghgrab`.
- [ghz](https://github.com/bojand/ghz) - Migrated, use `main/ghz`.
- [gickup](https://github.com/cooperspencer/gickup) - Migrated, use `main/gickup`.
- [gojq](https://github.com/itchyny/gojq) - Migrated, use `main/gojq`.
- [gotop](https://github.com/xxxserxxx/gotop) - Migrated, use `main/gotop`.
- [gut](https://github.com/julien040/gut) - Migrated, use `main/gut`.
- [hl](https://github.com/pamburus/hl) - Migrated, use `main/hl`.
- [hopp-cli](https://github.com/hoppscotch/hopp-cli) - Migrated, use `main/hopp-cli`.
- [hunk](https://github.com/modem-dev/hunk) - Migrated, use `main/hunk`.
- [jaq](https://github.com/01mf02/jaq) - Migrated, use `main/jaq`.
- [jc](https://github.com/kellyjonbrazil/jc) - Migrated, use `main/jc`.
- [jnv](https://github.com/ynqa/jnv) - Migrated, use `main/jnv`.
- [jo](https://github.com/jpmens/jo) - Migrated, use `main/jo`.
- [karing](https://github.com/KaringX/karing) - Migrated, use `extras/karing`.
- [lazysql](https://github.com/jorgerojas26/lazysql) - Migrated, use `extras/lazysql`.
- [lazyssh](https://github.com/Adembc/lazyssh) - Migrated, use `main/lazyssh`.
- [markview](https://github.com/szdytom/markview) - Migrated, use `extras/markview`.
- [mcat](https://github.com/Skardyy/mcat) - Migrated, use `main/mcat`.
- [mdcat](https://github.com/BIRSAx2/mdcat) - Migrated, use `main/mdcat`.
- [mq](https://github.com/harehare/mq) - Migrated, use `main/mq`.
- [mqtt-cli](https://github.com/hivemq/mqtt-cli) - Migrated, use `extras/mqtt-cli`.
- [nbping](https://github.com/hanshuaikang/nping) - Migrated, use `main/nbping`.
- [octosql](https://github.com/cube2222/octosql) - Migrated, use `main/octosql`.
- [oha](https://github.com/hatoo/oha) - Migrated, use `main/oha`.
- [ov](https://github.com/noborus/ov) - Migrated, use `main/ov`.
- [plow](https://github.com/six-ddc/plow) - Migrated, use `main/plow`.
- [rainfrog](https://github.com/achristmascarl/rainfrog) - Migrated, use `main/rainfrog`.
- [resterm](https://github.com/unkn0wn-root/resterm) - Migrated, use `main/resterm`.
- [restfox](https://github.com/flawiddsouza/Restfox) - Migrated, use `extras/restfox`.
- [riff](https://github.com/walles/riff) - Migrated, use `extras/riff`.
- [slumber](https://github.com/LucasPickering/slumber) - Migrated, use `main/slumber`.
- [sofka](https://github.com/nklmilojevic/sofka) - Migrated, use `main/sofka`.
- [sq](https://github.com/neilotoole/sq) - Migrated, use `main/sq`.
- [sql-studio](https://github.com/frectonz/sql-studio) - Migrated, use `main/sql-studio`
- [sqlc](https://github.com/sqlc-dev/sqlc) - Migrated, use `main/sqlc`.
- [sshs](https://github.com/quantumsheep/sshs) - Migrated, use `extras/sshs`.
- [superfile](https://github.com/yorukot/superfile) - Migrated, use `main/superfile`.
- [tailspin](https://github.com/bensadeh/tailspin) - Migrated, use `main/tailspin`.
- [taplo](https://github.com/tamasfe/taplo) - Migrated, use `main/taplo`.
- [tcping](https://elifulkerson.com/projects/tcping.php) - Migrated, use `main/tcping`.
- [termscp](https://github.com/veeso/termscp) - Migrated, use `main/termscp`.
- [tf-summarize](https://github.com/dineshba/tf-summarize) - Migrated, use `main/tf-summarize`.
- [tlrc](https://github.com/tldr-pages/tlrc) - Migrated, use `main/tlrc`.
- [trdsql](https://github.com/noborus/trdsql) - Migrated, use `main/trdsql`.
- [ttdl](https://github.com/VladimirMarkelov/ttdl) - Migrated, use `extras/ttdl`.
- [vegeta](https://github.com/tsenart/vegeta) - Migrated, use `main/vegeta`.
- [wait4x](https://github.com/wait4x/wait4x) - Migrated, use `extras/wait4x`.
- [walk](https://github.com/antonmedv/walk) -  Migrated, use `main/walk`.
- [websocat](https://github.com/vi/websocat) - Migrated, use `main/websocat`.
- [yamlfmt](https://github.com/google/yamlfmt) - Migrated, use `main/yamlfmt`.

</details>
