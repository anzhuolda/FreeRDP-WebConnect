# Billion RDP-WebConnect development baseline

Upstream: cloudbase/FreeRDP-WebConnect at a898f0e72b3c402dcf22fd848ba4c9576dce5bd3 (Apache-2.0; preserve upstream notices).

Development only, not a release. Initial front-end changes: named local connection profiles without password storage, Chinese connection UI, accurate requested fixed sizes, browser feature detection, fullscreen control, missing-cookie handling. Browser fullscreen is not RDP Display Control; connected-session resolution remains unchanged.

Next: port CMake and RDP session API to FreeRDP 3.34.2, replace legacy bitmap orders with a 32-bit framebuffer and damage updates, implement display-control and mapped input, authenticated per-user encrypted credentials, TLS/certificate validation, Windows x64 offline installer. Do not expose the legacy gateway on untrusted networks. No build or live integration test claimed.

Manual checks: save/select/delete profiles, reload and verify no password persists, try another existing cookie, check requested 1920x1080, fullscreen/disconnect, Edge/Chrome/Firefox. Actual negotiated resolution depends on RDP server.
