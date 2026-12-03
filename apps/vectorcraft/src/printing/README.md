# apps/vectorcraft/src/printing

## Overview
The `apps/vectorcraft/src/printing` directory currently contains a single module, `direct_pdf.rs`, which implements an opt-in Windows-specific escape hatch for submitting print-ready PDFs directly to a network printer's PDF interpreter over its RAW TCP/IP port. As documented in the module header, this bypasses large-format PCL drivers (such as the HP DesignJet Z5200ps V4 driver) that rewrite custom paper dimensions into a square page, allowing the printer to honour the paper size embedded in the PDF.

Architecturally, `direct_pdf.rs` bridges `vectorcraft_ui_egui::print::PrintJob` with Windows printer port configuration and raw TCP transport. On Windows (`#[cfg(windows)]`), it resolves the target printer (explicitly selected or system default via `craft::print::printers()`), inspects the Windows Registry under `HKEY_LOCAL_MACHINE` to locate the Standard TCP/IP RAW port host and port number, wraps the PDF payload in PJL framing (`@PJL ENTER LANGUAGE=PDF` ... `@PJL EOJ`), and streams it over a TCP socket. On non-Windows targets (`#[cfg(not(windows))]`), it exposes the same `print` signature as an explicit error stub.

## Interface
- [direct_pdf.rs:print] pub fn print(job: &vectorcraft_ui_egui::print::PrintJob) -> Result<String, String> (re-exported from imp::print on #[cfg(windows)]; stub returning Err on #[cfg(not(windows))])

## Invariants
- [direct_pdf.rs:print] On non-Windows targets (#[cfg(not(windows))]), unconditionally returns Err("direct PDF printing is only available on Windows".into()) without performing I/O.
- [direct_pdf.rs:print] On Windows, requires either job.printer or a default printer returned by craft::print::printers(), failing with Err("direct PDF needs a selected printer") if neither is present.
- [direct_pdf.rs:tcp_port] Requires the Windows printer's Standard TCP/IP Port Protocol registry value (defaulting to 1 if absent) to equal 1 (RAW TCP/IP), requires a non-empty trimmed HostName or fallback IPAddress, and validates PortNumber (defaulting to 9100) fits in u16.
- [direct_pdf.rs:pjl] Sanitizes the PJL JOB NAME to at most 80 characters, replacing characters outside (c.is_ascii_graphic() || c == ' ') && c != '"' with '_', substituting "VectorCraft" if empty, and framing pdf with PJL ENTER LANGUAGE=PDF and PJL EOJ sequences.
- [direct_pdf.rs:send] Uses a 10-second TCP connect timeout per resolved socket address and a 120-second write timeout, returning an Err if all addresses fail or write_all / shutdown(Shutdown::Write) errors.

## Side Effects
- [direct_pdf.rs:print] Queries the OS printer list via craft::print::printers() when job.printer is None.
- [direct_pdf.rs:tcp_port] Reads Windows Registry keys under HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Print\Printers\{printer} and ...\Monitors\Standard TCP/IP Port\Ports\{port_name} via winreg::RegKey.
- [direct_pdf.rs:send] Performs host/port socket address resolution (ToSocketAddrs), opens a network TcpStream to the printer, writes the PJL-framed PDF bytes, and calls Shutdown::Write.

## Verification
- Run: `cargo test -p vectorcraft`
