# Live Codex 0.178.0 session-lock transcript (disposable lab FM_HOME + isolated CODEX_HOME, private tmux socket)

## codex --help advertises --no-daemon (fm-spawn capability probe input)
      --no-daemon

## 1. fm-lock.sh status against real app-server processes recorded in state/.lock
codex: codex-cli 0.178.0
D pid=57205 alive args=~/.local/lib/node_modules/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/bin/codex app-server --listen unix:///var/folders/z_/661x72gx7z5bxld_p79j3tmc0000gn/T//fm-lab.UEEIvA/d.sock --managed-daemon
S pid=57206 alive args=~/.local/lib/node_modules/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/bin/codex app-server --stdio
SC pid=57207 alive args=~/.local/lib/node_modules/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/bin/codex app-server --stdio -c developer_instructions="mention --managed-daemon and --listen unix://x in help"
[D] $ env FM_HOME=/var/folders/z_/661x72gx7z5bxld_p79j3tmc0000gn/T//fm-lab.UEEIvA bin/fm-lock.sh status  -> lock: stale (pid 57205 dead or not a harness)
[S] $ env FM_HOME=/var/folders/z_/661x72gx7z5bxld_p79j3tmc0000gn/T//fm-lab.UEEIvA bin/fm-lock.sh status  -> lock: held by live harness pid 57206
[SC] $ env FM_HOME=/var/folders/z_/661x72gx7z5bxld_p79j3tmc0000gn/T//fm-lab.UEEIvA bin/fm-lock.sh status  -> lock: held by live harness pid 57207

## 2. Real 'codex --yolo --no-daemon' TUI runs '!bash bin/fm-lock.sh' while state/.lock = live lab managed daemon (57205)
lock acquired: harness pid 58698
rc=0
pane_pid_chain:
58698 58697 ~/.local/lib/node_modules/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/bin/codex

## 3. Same TUI tries to acquire while a live per-client stdio server owns the lock (plain, and with -c value containing --managed-daemon)
[S]
error: another live firstmate session holds the lock (pid 57206); operate read-only until resolved
rc=1
[SC]
error: another live firstmate session holds the lock (pid 57207); operate read-only until resolved
rc=1

## 4. TUI launched with '--yolo --no-daemon -- <multi-line prompt mentioning app-server/--managed-daemon>' (ps renders 
/	)
status with it as owner: lock: held by live harness pid 82296
lock acquired: harness pid 82296
rc=0

## 5. TUI attached via --remote to a lab 'app-server --listen unix://... --managed-daemon' (90749); shell runs as daemon child
[base c9e75374 fm-lock.sh -> incident reproduced: lock anchored on the daemon]
lock acquired: harness pid 90749
rc=0
lock=90749
base status: lock: held by live harness pid 90749   |   new status: lock: stale (pid 90749 dead or not a harness)
[HEAD fm-lock.sh]
error: cannot locate harness process in ancestry: this command runs under Codex's shared app-server daemon (--managed-daemon or a non-stdio --listen), which hosts every client's sessions and outlives each one, so it can never own this home's lock; start the Codex session in its own process (`codex --no-daemon`) and run the session start again; operate read-only until resolved
rc=1
90749 ~/.local/lib/node_modules/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/bin/codex
lock=57205

## 6. --no-daemon TUI reclaims the daemon-anchored lock (90749) while that daemon is still alive
lock acquired: harness pid 58698
rc=0
lock=58698
daemon still alive after reclaim: yes

## 7. C10 spawn test (real bin/fm-spawn.sh Codex secondmate launch, isolated)
ok - C10 spawn: a Codex secondmate runs in its own process when codex supports it and takes its own home lock
# C10 only done
