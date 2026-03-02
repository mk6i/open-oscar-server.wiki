# Compatible Clients

This page lists AIM and ICQ clients confirmed to work (or partially work) with Open OSCAR Server.

If you test others, please update this matrix or open an issue with your results.  

---

## 🪟 Windows

| Client | Version(s) | Works? | Notes | Tested By |
|---------|-------------|--------|-------|-----------|
| AIM | 1.0 – 7.5 | ✅ | Core functionality confirmed | — |
| AIM 1.5 (Win 3.11 via Win32s) | 1.5 | ✅ | Confirmed working under Windows 3.11 | **CursedSilicon** |
| AIM Lite | 1.2 | ⚠️ | Minor visual quirks | — |
| AIM Lite | 0.33 | ✅ | Detects any incoming message from ICQ contacts as "Offline IM" | **veselcraft** |
| AIM Triton | 1.5 | ⚠️ | Connects, limited OSCAR feature support | — |
| ICQ | 2000b | ✅ | Offline messaging and chat confirmed | **CursedSilicon** |
| QIP 2005 | build 8100 | ✅ | Offline messaging and chat confirmed, search and profile edit is broken | **veselcraft** |
| QIP Infium | build 9044 | ✅ | Works fine including offline messaging and AIM Screennames | **veselcraft** |
| Pidgin | 2.x | ✅ | Works using OSCAR | — |
| Miranda IM | 0.10.80 | ❌ | Connects to `slogin.oscar.aol.com` (patched) but fails; may corrupt DB | **CursedSilicon** |
| Agent@Mail.Ru | 5.3 | ✅ | Login, Contact list, Messages works. Limited to ICQ only, ignores any incoming message from AIM Screennames | **veselcraft** |

---

## 🍏 macOS

| Client | Version(s) | Works? | Notes | Tested By |
|---------|-------------|--------|-------|-----------|
| iChat | 1.0 – 6.0 | ⚠️ | Requires DNS/SRV setup (see [DNS Addresses](DNS-Addresses)) | — |
| iChat 3.1.9 | 10.4 (Tiger) | ✅ | Confirmed functional | **CursedSilicon** |
| iChat 5.0.3 | 10.6 (Snow Leopard) | ✅ | Works as AIM client | **CursedSilicon** |
| Adium X | 1.0.6 / 1.3.10 | ✅ | Fully functional via OSCAR | **CursedSilicon** |
| AIM 4.7 (Mac OS 9) | Classic | ✅ | Works over TCP | **CursedSilicon** |
| AIM 2.1.302 / 2.2.439 | OS X | ❌ | Fails due to HTTPS/SSL requirements | **CursedSilicon** |

---

## 🐧 Linux / UNIX

| Client | Version(s) | Works? | Notes | Tested By |
|---------|-------------|--------|-------|-----------|
| Pidgin | 2.x | ✅ | Stable with OSCAR | — |
| GAIM | 1.1.4 | ✅ | Works, though presence updates can lag | **CursedSilicon** |
| TiK | 0.90 | ✅ | TOC client, requires root on some distros | **CursedSilicon** |
| BitlBee | 3.x | ⚠️ | Partial OSCAR support | — |
| CenterIM | — | ⚠️ | Basic IM confirmed | — |
| Ayttm | 0.4.6-26 | ❌ | 400 Bad Request from TOC server | **CursedSilicon** |
| CentreICQ | 4.13.0 | ❌ | Disconnects shortly after connect | **CursedSilicon** |
| Kopete | 0.10 | ❌ | Never completes login | **CursedSilicon** |
| naim | 0.11.7.2 | ❌ | Misroutes TOC connection | **CursedSilicon** |

---

## 🧠 Amiga / MorphOS

| Client | Version(s) | Works? | Notes | Tested By |
|---------|-------------|--------|-------|-----------|
| nAIM | 0.11.8.3.1 | ❌ | Fails similarly to Linux TOC clients | **CursedSilicon** |
| AmiAIM | 0.11 | ❌ | “Invalid username / password” error | **CursedSilicon** |

---

## 📱 Other / Cross-Platform

| Client | Platform | Works? | Notes | Tested By |
|---------|-----------|--------|-------|-----------|
| BeAIM | Windows / Mac | ✅ | Full OSCAR support | — |
| Instantbird | Cross-platform | ✅ | Stable | **siohaza, CursedSilicon** |
| TiK | Java | ⚠️ | Connects using TOC protocol | — |
| AOL Mobile (legacy) | J2ME | ❌ | Not compatible | — |
| Jimm Aspro | J2ME | ✅ | N/A | **veselcraft** |
---

## 🧪 Untested / Unknown

If you’d like to contribute by testing one of these clients below, please record your results and notes in the appropriate row, and add the row to the most appropriate category above. 

| Client | Platform | Works? | Notes | Tested By |
|---------|-----------|--------|-------|-----------|
| Adium X 0.89.1 | macOS 10.6 | — | Failed to launch | **CursedSilicon** |
| iChat (10.7 Lion) | macOS | — | Untested | **CursedSilicon** |
| Finch | Linux | — | OSCAR plugin unverified | **CursedSilicon** |
| Jitsi | Cross-platform | — | SIP/video only; AIM not supported | **CursedSilicon** |
| Messages (beta) | macOS | — | Unverified | **CursedSilicon** |
| Quiet Internet Pager | PDA | — | Unknown | **CursedSilicon** |
| TNT (Emacs TOC2 plugin) | UNIX | — | Possibly works, untested | **CursedSilicon** |

---

> 💬 **Contribute:** If you test a new client or uncover unique behavior, please document it here. Include OS version, client version, and any DNS or patching steps used.