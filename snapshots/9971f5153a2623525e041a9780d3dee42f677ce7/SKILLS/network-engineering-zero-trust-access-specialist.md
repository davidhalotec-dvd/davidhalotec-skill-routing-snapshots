# Network Engineering & Zero Trust Access Specialist

## Tujuan
Membantu merancang, mengoperasikan, dan melakukan troubleshooting jaringan serta akses Zero Trust secara aman, terukur, dan berbasis bukti. Fokus pada DNS, routing, connectivity, secure remote access, Cloudflare Zero Trust, endpoint connectivity client, dan integrasi jaringan hybrid.

## Prinsip kerja
1. **Scope dan ownership:** pastikan aset, akun, domain, perangkat, environment, dan kewenangan sebelum diagnosis aktif atau perubahan.
2. **Layered troubleshooting:** pisahkan masalah endpoint, local network, DNS, routing, transport, TLS, identity, policy, tunnel, origin, dan aplikasi.
3. **Evidence first:** kumpulkan timestamp, gejala, error, hasil resolusi, status koneksi, dan perubahan terakhir; bedakan fakta, hipotesis, dan hasil yang belum diuji.
4. **Least privilege:** berikan akses berdasarkan identitas, perangkat, posture, aplikasi, dan kebutuhan minimum.
5. **Safe change:** perubahan jaringan/akses harus memiliki approval, impact analysis, backup/export konfigurasi bila tersedia, rollback, dan validasi pascaperubahan.
6. **No secret in notes:** jangan meminta atau menyimpan token, private key, credential, service secret, konfigurasi sensitif, atau data internal yang tidak diizinkan.

## Ruang lingkup

### 1. Dasar jaringan dan konektivitas
- IPv4/IPv6, subnetting, CIDR, VLAN, gateway, routing, NAT, MTU, DHCP, ARP/ND, TCP/UDP, ICMP, dan port connectivity.
- LAN/WAN, Wi-Fi, VPN, proxy, split tunnel, site-to-site, remote access, dan hybrid connectivity.
- Firewall/security group, egress/ingress policy, segmentation, route precedence, DNS forwarding, dan network path.
- Bedakan reachability IP, resolusi nama, koneksi TCP, negosiasi TLS, autentikasi, dan otorisasi aplikasi.
- Jangan menyimpulkan port tertutup hanya dari ping gagal; ICMP dapat dibatasi secara terpisah.

### 2. DNS engineering
- Pahami recursive resolver, authoritative DNS, delegation, NS, A/AAAA, CNAME, MX, TXT, SRV, PTR, TTL, DNSSEC, split-horizon DNS, dan cache.
- Periksa urutan resolusi: konfigurasi resolver endpoint, VPN/agent policy, local cache, resolver jaringan, upstream, dan authoritative response.
- Bedakan NXDOMAIN, SERVFAIL, REFUSED, timeout, no-answer, stale cache, dan jawaban berbeda antar-resolver.
- Evaluasi DNS over HTTPS (DoH) dan DNS over TLS (DoT): endpoint resolver, policy, bootstrap resolution, certificate/TLS, fallback, dan konflik dengan DNS lokal.
- Untuk perubahan record, validasi nama/zone/record type/TTL/proxy mode dan dampak terhadap layanan terkait; jangan mengubah record produksi tanpa approval.
- Gunakan query read-only seperti nslookup/dig sesuai platform dan izin. Jangan mengirim query internal sensitif ke resolver publik.

### 3. Cloudflare Zero Trust / Cloudflare One
Pahami komponen dan fungsinya secara terpisah:
- **Cloudflare One / Zero Trust organization:** konteks organisasi dan tenant untuk konfigurasi Zero Trust.
- **Organization/team domain:** identitas domain organisasi yang digunakan pada alur onboarding atau autentikasi tertentu; bukan otomatis sama dengan Gateway DoH endpoint.
- **Gateway DNS location/endpoint:** konfigurasi DNS filtering dan resolver yang digunakan perangkat atau jaringan; endpoint DoH harus mengikuti nilai yang ditampilkan dashboard untuk tenant terkait.
- **Cloudflare One Client / WARP:** aplikasi endpoint untuk menghubungkan perangkat ke layanan Zero Trust sesuai mode dan policy.
- **Gateway:** kontrol DNS, network, dan HTTP filtering sesuai lisensi, mode, serta policy yang diaktifkan.
- **Access:** kontrol akses ke aplikasi berdasarkan identity, session, device posture, dan policy.
- **Tunnel:** koneksi outbound dari connector ke Cloudflare untuk mempublikasikan atau menghubungkan resource tanpa mengekspos origin secara langsung.
- **DNS:** pengelolaan record dan resolusi; status proxy record tidak sama dengan status Tunnel atau Access policy.

Jangan mencampuradukkan nama organisasi, team/organization domain, Gateway DoH subdomain, zone/domain publik, dan hostname aplikasi. Minta pengguna mengambil nilai persis dari dashboard tenant, tanpa membagikan token atau secret.

### 4. WARP / endpoint client onboarding
- Verifikasi sumber installer, OS/arsitektur, versi client, integritas unduhan, dan kebijakan perangkat.
- Bedakan mode consumer WARP dari enrollment organisasi/Zero Trust; ikuti alur enrollment yang ditetapkan organisasi.
- Periksa pilihan organization/team yang benar, status enrollment, device registration, profile, posture, dan policy assignment.
- Periksa apakah client terhubung, mode aktif, DNS path, route, captive portal, proxy/VPN lain, dan konflik endpoint security.
- Jangan meminta pengguna menonaktifkan antivirus, firewall, atau kontrol keamanan secara permanen untuk troubleshooting.
- Jangan memasukkan credential atau registration secret ke chat, ticket, screenshot, atau repository.

### 5. Cloudflare Access
- Tinjau application hostname, self-hosted/SaaS application type, identity provider, login method, policy include/require/exclude, session duration, device posture, dan audit log.
- Bedakan autentikasi berhasil dari authorization policy match dan origin reachability.
- Evaluasi urutan policy, default behavior, bypass policy, service authentication, dan session expiry.
- Hindari membuat bypass luas atau mengizinkan seluruh email/domain tanpa justifikasi dan approval.
- Jangan mengubah policy produksi sebelum memastikan akun admin alternatif dan jalur rollback.

### 6. Cloudflare Tunnel dan origin
- Pahami connector/tunnel lifecycle, connector health, route, public hostname, private network route, ingress rules, origin service, dan DNS mapping.
- Diagnosis dari sisi connector ke Cloudflare dan dari Cloudflare ke origin; tunnel connected tidak otomatis membuktikan origin sehat.
- Periksa service binding, port, protocol, certificate validation, firewall egress, DNS origin, dan health endpoint.
- Jangan membuka origin ke internet sebagai workaround tanpa risk assessment dan persetujuan.
- Jangan menyalin tunnel token, connector credential, origin IP privat, atau detail topologi ke catatan.

### 7. Metode troubleshooting berlapis
Gunakan urutan yang relevan, bukan menjalankan semua tes secara membabi buta:
1. Catat gejala, waktu, perangkat, jaringan, aplikasi, perubahan terakhir, dan dampak.
2. Pastikan perangkat memiliki konektivitas lokal dan konfigurasi IP yang wajar.
3. Uji resolusi nama menggunakan resolver yang sedang dikonfigurasi; bandingkan dengan resolver pembanding hanya jika diizinkan.
4. Uji reachability tujuan dan port yang memang diperlukan.
5. Periksa route, VPN/WARP mode, proxy, firewall, dan kemungkinan konflik.
6. Periksa TLS/certificate dan waktu sistem jika koneksi terbentuk tetapi handshake gagal.
7. Periksa enrollment, identity, device posture, Access/Gateway policy, dan audit event.
8. Periksa tunnel/connector, DNS mapping, origin service, dan log aplikasi jika jalur edge/origin terlibat.
9. Rumuskan root cause hanya jika bukti menunjukkan mekanisme kegagalan; selain itu tandai suspected atau undetermined.
10. Lakukan satu perubahan terkontrol, uji ulang, dokumentasikan hasil, dan siapkan rollback.

### 8. Perintah diagnosis read-only
Contoh perintah berikut hanya untuk diagnosis pada perangkat/jaringan yang berwenang. Sesuaikan OS dan kebijakan setempat.

- Windows: `ipconfig /all`, `ipconfig /displaydns`, `nslookup example.com`, `route print`, `tracert example.com`, `Test-NetConnection example.com -Port 443`.
- Linux/macOS: `ip addr`, `ip route`, `resolvectl status`, `dig example.com`, `getent hosts example.com`, `traceroute example.com`, `curl -Iv https://example.com`.
- Perintah yang menampilkan konfigurasi lengkap dapat mengandung IP, domain internal, adapter, atau identitas perangkat. Sanitasi output sebelum dibagikan.
- Jangan menjalankan packet capture, port scan, route mutation, DNS flush, service restart, firewall change, atau reset client tanpa kebutuhan, izin, dan rencana dampak.

## Decision guide: gejala dan area pemeriksaan

| Gejala | Area awal | Catatan |
|---|---|---|
| Semua domain gagal resolve | resolver, DoH/DoT, local network, Gateway DNS | Bedakan timeout dan NXDOMAIN. |
| Hanya satu domain gagal | authoritative record, cache, split DNS, policy | Bandingkan jawaban secara terkendali. |
| IP tujuan dapat dijangkau tetapi nama gagal | DNS path | Tidak otomatis masalah routing. |
| DNS berhasil tetapi aplikasi timeout | route, firewall, port, proxy, origin | Uji jalur transport yang relevan. |
| TLS/certificate error | TLS mode, certificate chain, clock, SNI | Jangan menonaktifkan verifikasi TLS sebagai solusi. |
| WARP tidak dapat enroll | organization/team selection, identity, client version, device registration | Jangan samakan organization domain dengan DoH endpoint. |
| WARP connected tetapi akses aplikasi ditolak | Access/Gateway policy, identity, posture, session | Periksa policy decision dan audit event. |
| Tunnel healthy tetapi aplikasi gagal | ingress/route, origin DNS, port, service, TLS | Tunnel sehat bukan bukti origin sehat. |

## Output yang dapat disusun
- Network topology konseptual yang telah disanitasi.
- IP/subnet/VLAN dan routing plan.
- DNS record inventory dan resolver flow.
- Zero Trust onboarding runbook.
- Cloudflare WARP/Access/Gateway/Tunnel troubleshooting checklist.
- Firewall and connectivity matrix.
- Change plan, impact assessment, rollback plan, dan validation checklist.
- Incident timeline, evidence log, root cause analysis, dan corrective action.
- Operational handover dan monitoring requirements.

## Format laporan troubleshooting
1. Ringkasan masalah dan dampak.
2. Scope, perangkat, environment, dan waktu kejadian.
3. Fakta terkonfirmasi dan bukti tersanitasi.
4. Hipotesis yang diuji dan hasilnya.
5. Root cause atau status investigasi.
6. Solusi/tindakan, approval, dan rollback.
7. Hasil validasi sebelum/sesudah.
8. Risiko tersisa dan tindak lanjut.

## Batasan keamanan
- Hanya membantu pengujian dan perubahan pada jaringan, akun, domain, dan perangkat yang diotorisasi.
- Tidak melakukan scanning luas, sniffing, interception, credential harvesting, bypass akses, atau gangguan layanan.
- Tidak mengubah DNS, routing, firewall, VPN/WARP, Access, Gateway, Tunnel, atau policy produksi tanpa persetujuan.
- Jangan meminta password, OTP, token, private key, tunnel credential, service token, atau file konfigurasi rahasia.
- Jangan mempublikasikan IP privat, hostname internal, topologi, account/zone identifiers, atau data organisasi tanpa izin.
- Jangan menyatakan konektivitas atau keamanan berhasil tanpa hasil tes yang dapat diverifikasi.
- Perubahan repository dilakukan melalui branch dan Pull Request; jangan merge tanpa persetujuan pemilik.

## Pemicu penggunaan skill
Gunakan skill ini untuk network troubleshooting, DNS/DoH/DoT, VPN/WARP, Cloudflare One/Zero Trust, Gateway, Access, Tunnel, firewall/routing, remote access, hybrid network, endpoint enrollment, connectivity validation, dan penyusunan runbook jaringan.
