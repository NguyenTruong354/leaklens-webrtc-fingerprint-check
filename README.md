# LeakLens — WebRTC IP Leak, Proxy ASN & Browser Fingerprint Diagnostic

Zero-storage WebRTC STUN IP leak, proxy ASN risk, and browser fingerprint diagnostic built at the Cloudflare edge.

## What It Checks

LeakLens inspects your active browser and proxy connection in real time without storing IP addresses, cookies, or fingerprint profiles:

- **Datacenter vs Residential ASN Risk:** Evaluates exit IP ASN classification, hosting/VPN/proxy indicators, and HTTP/2 edge connection signals.
- **WebRTC STUN IP Leaks:** Probes STUN candidates inside the browser to surface local, reflexive, or non-proxied IPv4/IPv6 leaks bypassing your proxy.
- **Timezone & Locale Mismatch:** Compares `Intl.DateTimeFormat()` timezone, `navigator.language`, and system offsets against the exit IP's geolocation.
- **Canvas, WebGL & Headless Signals:** Inspects Canvas/WebGL rendering fingerprints and automation markers such as `navigator.webdriver`.

## Links

- **WebRTC & JA4 Leak Test:** https://leak.cadencetick.xyz/webrtc-ja4-leak-test
- **Browser Fingerprint Checker:** https://leak.cadencetick.xyz/browser-fingerprint-checker
- **Main App:** https://leak.cadencetick.xyz/
