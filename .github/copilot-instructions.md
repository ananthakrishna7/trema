# Copilot instructions for this repo

Project-specific notes to help you work effectively in this codebase.

## Big picture
- Trema is a Ruby OpenFlow controller framework.
  - Core: `Trema::Controller` (event handlers), `Trema::Switch` (handshake + IO via `pio`).
  - CLI: `bin/trema` with logic in `lib/trema/command.rb` (runs controller, boots `phut` emulator, DRb control).
  - DRb: unix sockets in the socket dir (`lib/trema/drb.rb`).

## Controller pattern (what to implement)
- Define one class inheriting `Trema::Controller` in your controller file; it’s auto-selected on load.
- Implement handlers you need: `start(argv)`, `switch_ready(dpid)`, `packet_in(dpid, msg)`, `port_add/modify/delete`, `echo_reply`, `barrier_reply`, etc.
- Timers: `timer_event :tick, interval: 1` then `def tick; ...; end`.
- Send messages:
  - `send_flow_mod_add(dpid, match: ..., actions: ...)` (OF1.0) or `table_id`/`instructions` for OF1.3.
  - `send_packet_out(dpid, packet_in: msg, actions: [...])` or with `raw_data:`.
- Handlers are serialized by an internal mutex; keep them fast/non-blocking.

## Running and operating
- Run: `trema run path/to/controller.rb [-c network.conf] [--openflow13] [-l debug|-v]`.
  - `-c/--conf` is parsed by `Phut::Parser` and may require sudo (credentials refreshed in background).
  - Controller listens on TCP 6653 (`Controller::DEFAULT_TCP_PORT`).
- Admin commands (see `bin/trema`): `dump_flows`, `send_packets`, `show_stats`, `reset_stats`, `port_up/down`, `stop/start`, `delete_link`, `killall`, `netns`.
- DRb sockets live under the socket dir; list processes via `Trema.trema_processes(dir)`.

## Dirs, env, logging
- Defaults (overridable by flags or env):
  - Logs: `TREMA_LOG_DIR` or tmp (flag: `-L/--log_dir`).
  - PIDs: `TREMA_PID_DIR` or tmp (flag: `-P/--pid_dir`).
  - Sockets: `TREMA_SOCKET_DIR` or tmp (flag: `-S/--socket_dir`).
- Logger: `Trema::Logger` writes to `<log_dir>/trema.log` and stderr; set level with `-l` or `-v`.

## Dev workflows
- Requirements: Ruby >= 2.0, Open vSwitch installed. `pio` and `phut` are sourced from GitHub branches (see `Gemfile`).
- Rake tasks:
  - Tests: `rake spec` (RSpec) and `rake cucumber` (feature specs under `features/`).
  - Lint: `rake rubocop`, `rake reek`; analysis: `rake flog`, `rake flay`.
  - Docs: `rake yard`; packaging via Bundler tasks if available.

## Pointers to code
- Event routing: see `Controller.handle_openflow_message` (instance method) for message-type to handler mapping.
- Flow-mod shapes: `FlowModAddOption`/`FlowModAdd13Option` show required option hashes.
- CLI wiring: commands and flags are defined in `bin/trema`; controller execution and DRb in `lib/trema/command.rb`.

Gotchas: only one controller class should be loaded; `hello_failed` can be handled if handshake fails; when emulating, cleanup with `trema killall`.
