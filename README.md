# SafeNet Authentication Client (SAC) — Enterprise PKI Smart Card & USB Token Middleware


**SafeNet Authentication Client (`SAC`)** is the official **PKI middleware and cryptographic driver suite** for **Thales / Gemalto SafeNet** USB tokens and smart cards on Windows. Built for enterprise security teams, Active Directory environments, and regulated industries, it bridges hardware cryptographic authenticators (`eToken 5110`, `eToken 5300`, `IDPrime`) with Windows Smart Card Logon, SSL/TLS VPN clients, email signing (`S/MIME`), and document digital signatures.

[Architecture](#cryptographic-middleware-architecture) • [Supported Tokens](#supported-hardware-authenticators) • [Silent MSI Deployment](#silent-enterprise-deployment-msi--intune) • [CLI & Registry](#core-binaries--registry-paths) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Cryptographic Middleware Architecture

SafeNet Authentication Client exposes hardware-protected private keys through standard Windows and cross-platform cryptographic interfaces without ever allowing keys to leave the secure element:

```text
[ Windows Applications & OS Services ]
  ├── Windows Smart Card Logon / RDP / BitLocker ──► Microsoft Base Smart Card CSP / KSP (CNG)
  ├── VPN Clients (F5 BIG-IP, Cisco AnyConnect)  ──► Windows Certificate Store (CAPI / CNG)
  └── Browsers, OpenSSL, Java, Adobe Acrobat     ──► eTPKCS11.dll (PKCS#11 v2.40 / v3.0)
                                                               │
                                              [ SafeNet Authentication Client ]
                                                SACMonitor.exe / SACSrv.exe
                                                               │
                                              [ Hardware Secure Element (CC EAL5+) ]
                                                eToken 5110 / 5300 / IDPrime Smart Card
```

---

### Supported Hardware Authenticators

* **USB Tokens:** SafeNet **eToken 5110**, **eToken 5110 CC (Common Criteria)**, **eToken 5110+ FIPS**, **eToken 5300** (Mini / Micro / USB-C), and legacy **eToken PRO**.
* **Smart Cards & Badges:** Thales **SafeNet IDPrime MD** (`830`, `840`, `930`, `940`, `3940 FIDO`), **eToken 4100**, and dual-interface NFC/contactless cards.
* **Cryptographic Algorithms:** Hardware-accelerated **RSA (2048 / 4096-bit)**, **ECDSA (`P-256`, `P-384`, `P-521`)**, **SHA-256 / SHA-384 / SHA-512**, and **Post-Quantum Cryptography (PQC)** readiness on supported firmware.

---

### Silent Enterprise Deployment (MSI / Intune)

Deploy `SafeNetAuthenticationClient-x64.msi` across managed Windows 10/11 endpoints via **Microsoft Intune**, **SCCM/MECM**, or **Group Policy** without user interaction:

```cmd
:: 1. Standard silent installation (recommended for Intune / SCCM)
msiexec.exe /i "SafeNetAuthenticationClient-x64.msi" /qn /norestart /L*v "%ProgramData%\SAC_Install.log"

:: 2. Silent installation with specific UI language (e.g., English = 1033)
msiexec.exe /i "SafeNetAuthenticationClient-x64.msi" /qn /norestart TRANSFORMS=1033.mst

:: 3. Silent installation without automatic system tray monitor startup
msiexec.exe /i "SafeNetAuthenticationClient-x64.msi" /qn /norestart SACMONITORAUTOSTART=0

:: 4. Clean silent uninstallation
msiexec.exe /x "SafeNetAuthenticationClient-x64.msi" /qn /norestart
```

---

### Core Binaries & Registry Paths

| Component / Path | Role & Integration |
| :--- | :--- |
| `SACMonitor.exe` | System tray token status monitor, PIN change dialog, and certificate viewer. |
| `SACSrv.exe` | Background Windows service (`SafeNet Authentication Service`) managing token events. |
| `C:\Windows\System32\eTPKCS11.dll` | Standard 64-bit **PKCS#11** library path for OpenSSL, VPNs, and custom apps. |
| `C:\Windows\SysWOW64\eTPKCS11.dll` | 32-bit **PKCS#11** library path for legacy x86 applications. |
| `HKLM\SOFTWARE\SafeNet\Authentication\SAC` | Enterprise registry hive for PIN caching policies, token polling, and UI customization. |

---

### Troubleshooting & FAQ

**How do I resolve `"No readers found"` or Windows not detecting an inserted SafeNet eToken?**
Ensure the native **Smart Card (`SCardSvr`)** service is set to **Automatic** and running, then restart the SafeNet background service via elevated CMD:
```cmd
sc config SCardSvr start= auto
net start SCardSvr
net stop SACSrv && net start SACSrv
```

**Why does Windows 11 Credential Guard / Smart Card Logon fail with `"The smart card requires drivers that are not present"`?**
Windows isolates smart card minidrivers inside the LSA process when Credential Guard is active. Install the full **64-bit** MSI package (`SafeNetAuthenticationClient-x64.msi`) rather than the 32-bit build so the **SafeNet Minidriver** registers properly under `HKLM\SOFTWARE\Microsoft\Cryptography\Calais\SmartCards`.

**Where is the PKCS#11 module located for configuring SSH, OpenVPN, or Firefox?**
Point third-party applications to `C:\Windows\System32\eTPKCS11.dll` on 64-bit Windows.

---

> **Search Keywords & Related Topics:** `SafeNet Authentication Client` • `Thales SAC` • `eToken 5110 Driver Windows 11` • `SafeNet eToken 5300` • `eTPKCS11.dll` • `PKI Smart Card Middleware` • `Windows Smart Card Logon` • `SafeNet Minidriver` • `Silent Install SafeNet MSI` • `IDPrime Smart Card` • `FIPS 140-2 Token` • `Enterprise MFA Windows`
