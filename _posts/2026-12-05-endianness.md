---
layout: post
title: "Endianness: Byte Order in Computing"
date: 2026-12-05
tags: [computer-architecture, networking, memory, interactive]
summary: "How computers store multi-byte data in memory and transmit it across networks—covering origins, variants, real-world scenarios, and an interactive 32-bit Hex/ASCII memory playground."
---

<style>
.end-hero {
  background: linear-gradient(135deg, #2563eb 0%, #7c3aed 55%, #db2777 100%) !important;
  color: #ffffff !important;
  padding: 1.75rem !important;
  border-radius: 12px !important;
  margin: 1rem 0 1.75rem 0 !important;
  box-shadow: 0 8px 20px rgba(37, 99, 235, 0.25) !important;
}
.end-hero h2 {
  margin: 0 0 0.5rem 0 !important;
  color: #ffffff !important;
  font-size: 1.5rem !important;
  border: none !important;
}
.end-hero p {
  margin: 0 !important;
  color: #f8fafc !important;
  font-size: 1rem !important;
}
.end-grid {
  display: grid !important;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)) !important;
  gap: 1rem !important;
  margin: 1.25rem 0 1.75rem 0 !important;
}
.end-card {
  border-radius: 10px !important;
  padding: 1.15rem !important;
  border: 1px solid #cbd5e1 !important;
  background-color: rgba(148, 163, 184, 0.06) !important;
}
.end-card.be {
  border-top: 5px solid #3b82f6 !important;
  background: linear-gradient(180deg, rgba(59, 130, 246, 0.12), rgba(59, 130, 246, 0.02)) !important;
}
.end-card.le {
  border-top: 5px solid #10b981 !important;
  background: linear-gradient(180deg, rgba(16, 185, 129, 0.12), rgba(16, 185, 129, 0.02)) !important;
}
.end-card.me {
  border-top: 5px solid #f59e0b !important;
  background: linear-gradient(180deg, rgba(245, 158, 11, 0.12), rgba(245, 158, 11, 0.02)) !important;
}
.pill {
  display: inline-block !important;
  font-size: 0.72rem !important;
  font-weight: 800 !important;
  letter-spacing: 0.04em !important;
  padding: 0.25rem 0.65rem !important;
  border-radius: 999px !important;
  text-transform: uppercase !important;
  margin-bottom: 0.6rem !important;
}
.pill-be { background: #dbeafe !important; color: #1d4ed8 !important; }
.pill-le { background: #d1fae5 !important; color: #047857 !important; }
.pill-me { background: #fef3c7 !important; color: #b45309 !important; }
.playground {
  border: 2px solid #6366f1 !important;
  border-radius: 12px !important;
  padding: 1.35rem !important;
  margin: 1.5rem 0 !important;
  background: rgba(99, 102, 241, 0.04) !important;
}
.pg-toolbar {
  display: flex !important;
  flex-wrap: wrap !important;
  gap: 0.55rem !important;
  align-items: center !important;
  margin-bottom: 1.1rem !important;
}
.pg-input {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace !important;
  font-size: 1rem !important;
  font-weight: 700 !important;
  padding: 0.45rem 0.75rem !important;
  border-radius: 8px !important;
  border: 2px solid #6366f1 !important;
  background: #ffffff !important;
  color: #0f172a !important;
  width: 145px !important;
}
[data-theme="dark"] .pg-input {
  background: #0f172a !important;
  color: #f8fafc !important;
}
.pg-btn {
  padding: 0.45rem 0.75rem !important;
  border-radius: 8px !important;
  border: 1px solid #94a3b8 !important;
  background: #f1f5f9 !important;
  color: #0f172a !important;
  font-size: 0.82rem !important;
  font-weight: 600 !important;
  cursor: pointer !important;
}
[data-theme="dark"] .pg-btn {
  background: #1e293b !important;
  color: #f8fafc !important;
  border-color: #475569 !important;
}
.pg-btn:hover {
  border-color: #6366f1 !important;
  background: #6366f1 !important;
  color: #ffffff !important;
}
.byte-row {
  display: grid !important;
  grid-template-columns: 145px repeat(4, 1fr) !important;
  gap: 0.45rem !important;
  align-items: center !important;
  margin-bottom: 0.55rem !important;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace !important;
}
.byte-label {
  font-size: 0.85rem !important;
  font-weight: 700 !important;
}
.byte-cell {
  text-align: center !important;
  padding: 0.55rem 0.25rem !important;
  border-radius: 8px !important;
  font-weight: 700 !important;
  font-size: 0.95rem !important;
  border: 1px solid #cbd5e1 !important;
}
.byte-cell small {
  display: block !important;
  font-size: 0.72rem !important;
  opacity: 0.85 !important;
  font-weight: 600 !important;
}
.c-msb { background: rgba(59, 130, 246, 0.22) !important; border-color: #3b82f6 !important; color: #1d4ed8 !important; }
.c-mid1 { background: rgba(139, 92, 246, 0.20) !important; border-color: #8b5cf6 !important; color: #6d28d9 !important; }
.c-mid2 { background: rgba(236, 72, 153, 0.20) !important; border-color: #ec4899 !important; color: #be185d !important; }
.c-lsb { background: rgba(16, 185, 129, 0.22) !important; border-color: #10b981 !important; color: #047857 !important; }
[data-theme="dark"] .c-msb { color: #93c5fd !important; }
[data-theme="dark"] .c-mid1 { color: #c4b5fd !important; }
[data-theme="dark"] .c-mid2 { color: #f9a8d4 !important; }
[data-theme="dark"] .c-lsb { color: #6ee7b7 !important; }
.scenario-list {
  display: grid !important;
  gap: 0.75rem !important;
  margin-top: 1rem !important;
}
.scenario-item {
  padding: 0.9rem 1.1rem !important;
  border-left: 4px solid #8b5cf6 !important;
  background: rgba(139, 92, 246, 0.08) !important;
  border-radius: 0 8px 8px 0 !important;
}
@media (max-width: 600px) {
  .byte-row { grid-template-columns: 1fr repeat(4, 1fr) !important; font-size: 0.8rem !important; }
}
</style>

<div class="end-hero">
<h2>Overview &amp; Literary Origin</h2>
<p>In computing, <strong>endianness</strong> is the order in which bytes within a multi-byte data word (such as a 32-bit or 64-bit integer) are stored in computer memory or transmitted over a communication medium. Danny Cohen introduced the terms in 1980, borrowing them from Jonathan Swift's 1726 satirical novel <em>Gulliver's Travels</em>, in which two factions in Lilliput feud over whether to crack a boiled egg from the big end or the little end.</p>
</div>

## Big-Endian vs. Little-Endian

<div class="end-grid">
<div class="end-card be">
<span class="pill pill-be">Big-Endian (BE)</span>
<p>Stores the <strong>most significant byte (MSB)</strong> at the lowest memory address. Mirrors how numbers are written left-to-right in English.</p>
<ul>
<li>Standard for Internet protocols (<strong>Network Order</strong>, TCP/IP, IPv4/IPv6)</li>
<li>Used by IBM z/Architecture &amp; legacy Motorola 68k processors</li>
<li>Simplifies lexicographical sorting and multi-byte comparisons</li>
</ul>
</div>

<div class="end-card le">
<span class="pill pill-le">Little-Endian (LE)</span>
<p>Stores the <strong>least significant byte (LSB)</strong> at the lowest memory address. Simplifies low-level arithmetic carry propagation.</p>
<ul>
<li>Dominant in modern CPUs (<strong>x86, x86-64, ARM, RISC-V</strong>)</li>
<li>Used by FAT/NTFS filesystems, SMB, CANopen &amp; Ethernet Powerlink</li>
<li>Allows reading 8-, 16-, or 32-bit values from the same base pointer</li>
</ul>
</div>

<div class="end-card me">
<span class="pill pill-me">Bi-Endian &amp; Middle-Endian</span>
<p><strong>Bi-endian</strong> chips (ARM, Power ISA, SPARC V9, MIPS, RISC-V) can switch byte order via hardware or software settings.</p>
<ul>
<li><strong>Middle-endian (PDP-11):</strong> Stores 32-bit words as two little-endian 16-bit halves in big-endian order (<code>0B 0A 0D 0C</code>)</li>
<li><strong>Adaptive filesystems:</strong> ZFS works natively across both BE and LE hosts</li>
</ul>
</div>
</div>

## Interactive 32-Bit Memory & ASCII Playground

Enter an 8-digit hexadecimal value (or click a preset) to see how its four bytes map to ascending memory addresses (`+0` through `+3`) and how they render as ASCII characters in a hex dump:

<div class="playground">
<div class="pg-toolbar">
<label for="hexWord"><strong>32-bit Word: 0x</strong></label>
<input type="text" id="hexWord" class="pg-input" value="0A0B0C0D" maxlength="8" aria-label="32-bit Hex Input" />
<button type="button" class="pg-btn" data-hex="0A0B0C0D">Preset: 0x0A0B0C0D</button>
<button type="button" class="pg-btn" data-hex="4A4F484E">Preset: "JOHN"</button>
<button type="button" class="pg-btn" data-hex="0000FEFF">Preset: UTF-32 BOM</button>
<button type="button" class="pg-btn" id="swapBtn">⇄ Byte Swap (htonl)</button>
</div>

<div class="byte-row">
<div class="byte-label">Ordering</div>
<div class="byte-cell">Address +0</div>
<div class="byte-cell">Address +1</div>
<div class="byte-cell">Address +2</div>
<div class="byte-cell">Address +3</div>
</div>

<div class="byte-row" id="rowBE">
<div class="byte-label" style="color:#2563eb;">Big-Endian</div>
<div class="byte-cell c-msb" id="be-0">0A<small>0x0A</small></div>
<div class="byte-cell c-mid1" id="be-1">0B<small>0x0B</small></div>
<div class="byte-cell c-mid2" id="be-2">0C<small>0x0C</small></div>
<div class="byte-cell c-lsb" id="be-3">0D<small>0x0D</small></div>
</div>

<div class="byte-row" id="rowLE">
<div class="byte-label" style="color:#059669;">Little-Endian</div>
<div class="byte-cell c-lsb" id="le-0">0D<small>0x0D</small></div>
<div class="byte-cell c-mid2" id="le-1">0C<small>0x0C</small></div>
<div class="byte-cell c-mid1" id="le-2">0B<small>0x0B</small></div>
<div class="byte-cell c-msb" id="le-3">0A<small>0x0A</small></div>
</div>

<div class="byte-row" id="rowME">
<div class="byte-label" style="color:#d97706;">PDP-11 (Middle)</div>
<div class="byte-cell c-mid1" id="me-0">0B<small>0x0B</small></div>
<div class="byte-cell c-msb" id="me-1">0A<small>0x0A</small></div>
<div class="byte-cell c-lsb" id="me-2">0D<small>0x0D</small></div>
<div class="byte-cell c-mid2" id="me-3">0C<small>0x0C</small></div>
</div>
</div>

## Key Concepts & Variants

- **Bi-endianness:** Architectures like ARM (v3+), Power ISA, SPARC V9, MIPS, IA-64, and RISC-V can switch endianness via hardware configuration or software settings (for example, Linux on IBM Power transitioned to little-endian to simplify porting x86 software).
- **Middle-endian (Mixed-endian):** Legacy systems like the PDP-11 stored 32-bit values as two little-endian 16-bit words arranged in big-endian order (`0B 0A 0D 0C`). Similarly, IA-32 segment descriptors split a 32-bit base address across nonconsecutive bytes.
- **Byte Swapping:** Software converts between formats using functions like POSIX `htonl()` / `ntohl()`, BSD/Glibc `endian.h`, or C++23 `std::byteswap`, which compile down to native single-cycle CPU instructions (`BSWAP` / `MOVBE` on x86, `REV` on ARM).
- **Floating-Point & Bit Order:** While IEEE 754 does not mandate endianness, modern CPUs use the same byte order for floats and integers. At the physical layer, bit order can differ from byte order—for example, Ethernet transmits individual bits least-significant-bit first, while grouping bytes in big-endian order.
- **File Signatures:** Formats like UTF-32 use a Byte Order Mark (`00 00 FE FF` for BE vs. `FF FE 00 00` for LE), and TIFF headers start with `MM` (Motorola/BE) or `II` (Intel/LE) to signal byte order to readers.

## Real-World Use Cases & Scenarios

<div class="scenario-list">
<div class="scenario-item">
<strong>1. Network Packet Serialization (Network Byte Order):</strong> When a little-endian x86 laptop sends a port number or IP header over TCP/IP, it must convert integers to big-endian using POSIX <code>htons()</code> / <code>htonl()</code> so routers and remote hosts interpret multi-byte fields consistently.
</div>
<div class="scenario-item">
<strong>2. Cross-Platform File Formats &amp; Magic Headers:</strong> Image, spreadsheet, and text parsers inspect leading signature bytes to detect endianness—such as TIFF files starting with <code>II</code> (Intel/LE) vs. <code>MM</code> (Motorola/BE), UTF-32 BOMs, or legacy binary <code>.xls</code> files enforcing little-endian storage even on big-endian PowerPC Macs.
</div>
<div class="scenario-item">
<strong>3. Debugging Hex Dumps &amp; FourCC Tags:</strong> Packing 4 ASCII characters (like <code>"JOHN"</code> or media codec tags) into a 32-bit integer reads normally on big-endian dumps (<code>J O H N</code>), appears backwards on little-endian RAM dumps (<code>N H O J</code>), and scrambles into pairs on PDP-11 middle-endian systems (<code>O J N H</code>).
</div>
<div class="scenario-item">
<strong>4. Hardware Registers &amp; Type Punning:</strong> Little-endian memory allows low-level C code or microcontrollers to read a small value (e.g., <code>0x0000004A</code> stored as <code>4A 00 00 00</code>) from the exact same base address as an 8-bit, 16-bit, or 32-bit integer without changing pointer offsets.
</div>
</div>

---

*Summarized from [Wikipedia: Endianness](https://en.wikipedia.org/wiki/Endianness) (CC BY-SA 4.0).*

<script>
(function () {
var input = document.getElementById("hexWord");
var swapBtn = document.getElementById("swapBtn");
var presets = document.querySelectorAll("[data-hex]");
if (!input) return;

function toAscii(hexByte) {
var code = parseInt(hexByte, 16);
if (code >= 32 && code <= 126) {
var ch = String.fromCharCode(code)
.replace(/&/g, "&amp;")
.replace(/</g, "&lt;")
.replace(/>/g, "&gt;");
return "'" + ch + "'";
}
return "0x" + hexByte;
}

function render() {
var clean = input.value.replace(/[^0-9a-fA-F]/g, "").toUpperCase();
var pad = clean.padStart(8, "0");
var b = [pad.slice(0, 2), pad.slice(2, 4), pad.slice(4, 6), pad.slice(6, 8)];

var beOrder = [b[0], b[1], b[2], b[3]];
var leOrder = [b[3], b[2], b[1], b[0]];
var meOrder = [b[1], b[0], b[3], b[2]];

for (var i = 0; i < 4; i++) {
document.getElementById("be-" + i).innerHTML = beOrder[i] + "<small>" + toAscii(beOrder[i]) + "</small>";
document.getElementById("le-" + i).innerHTML = leOrder[i] + "<small>" + toAscii(leOrder[i]) + "</small>";
document.getElementById("me-" + i).innerHTML = meOrder[i] + "<small>" + toAscii(meOrder[i]) + "</small>";
}
}

input.addEventListener("input", render);

for (var j = 0; j < presets.length; j++) {
presets[j].addEventListener("click", function () {
input.value = this.getAttribute("data-hex");
render();
});
}

if (swapBtn) {
swapBtn.addEventListener("click", function () {
var pad = input.value.replace(/[^0-9a-fA-F]/g, "").toUpperCase().padStart(8, "0");
input.value = pad.slice(6, 8) + pad.slice(4, 6) + pad.slice(2, 4) + pad.slice(0, 2);
render();
});
}

render();
})();
</script>
