---
layout: post
title: "Endianness: Byte Order in Computing"
date: 2026-12-05
tags: [computer-architecture, networking, memory]
summary: "How computers store multi-byte data in memory and transmit it across networks, with an interactive 32-bit hex visualizer."
---

## Overview

In computing, **endianness** is the order in which bytes within a multi-byte data word (such as a 32-bit or 64-bit integer) are stored in computer memory or transmitted over a communication medium.

Danny Cohen introduced the terms in 1980, borrowing them from Jonathan Swift's 1726 novel *Gulliver's Travels*, in which two factions feud over whether to crack a boiled egg from the big end or the little end.

<div class="grid">
  <div class="card-box">
    <span class="badge badge-be">Big-Endian (BE)</span>
    <p>
      Stores the <strong>most significant byte (MSB)</strong> at the lowest memory address. Mirrors how numbers are written left-to-right in English.
    </p>
    <ul>
      <li>Standard for Internet protocols (<strong>Network Order</strong>)</li>
      <li>Used by IBM z/Architecture &amp; legacy Motorola 68k</li>
    </ul>
  </div>

  <div class="card-box">
    <span class="badge badge-le">Little-Endian (LE)</span>
    <p>
      Stores the <strong>least significant byte (LSB)</strong> at the lowest memory address. Simplifies low-level arithmetic carry propagation.
    </p>
    <ul>
      <li>Dominant in modern CPUs (<strong>x86, x86-64, ARM, RISC-V</strong>)</li>
      <li>Used by FAT filesystems &amp; SMB protocol</li>
    </ul>
  </div>
</div>

## Interactive 32-Bit Memory Visualizer

Enter an 8-digit hexadecimal value to see how its four bytes map to ascending memory addresses:

<div class="demo-box">
  <div class="demo-controls">
    <label for="hexInput"><strong>32-bit Word: 0x</strong></label>
    <input type="text" id="hexInput" value="0A0B0C0D" maxlength="8" aria-label="Hexadecimal value" />
  </div>

  <table class="mem-table">
    <thead>
      <tr>
        <th>Ordering</th>
        <th>Address +0</th>
        <th>Address +1</th>
        <th>Address +2</th>
        <th>Address +3</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Big-Endian</strong></td>
        <td id="be0" class="msb">0A</td>
        <td id="be1">0B</td>
        <td id="be2">0C</td>
        <td id="be3" class="lsb">0D</td>
      </tr>
      <tr>
        <td><strong>Little-Endian</strong></td>
        <td id="le0" class="lsb">0D</td>
        <td id="le1">0C</td>
        <td id="le2">0B</td>
        <td id="le3" class="msb">0A</td>
      </tr>
    </tbody>
  </table>
</div>

## Key Concepts &amp; Variants

- **Bi-endianness:** Architectures like ARM, Power ISA, MIPS, and RISC-V can switch endianness via hardware or software settings.
- **Middle-endian (Mixed-endian):** Legacy systems like the PDP-11 stored 32-bit values as two little-endian 16-bit words arranged in big-endian order (`0B 0A 0D 0C`).
- **Byte Swapping:** Software converts between formats using functions like POSIX `htonl()` / `ntohl()` or C++23 `std::byteswap`, often backed by native CPU instructions (`BSWAP` on x86, `REV` on ARM).
- **File Signatures:** Formats like UTF-32 use a Byte Order Mark (`00 00 FE FF` vs. `FF FE 00 00`) and TIFF headers start with `MM` (Motorola/BE) or `II` (Intel/LE) to signal byte order.

---

*Summarized from [Wikipedia: Endianness](https://wikipedia.org) (CC BY-SA 4.0).*

<script>
  (function () {
    const input = document.getElementById("hexInput");
    if (!input) return;

    function updateTable() {
      const cleaned = input.value.replace(/[^0-9a-fA-F]/g, "").toUpperCase();
      const padded = cleaned.padStart(8, "0");
      const bytes = [
        padded.slice(0, 2),
        padded.slice(2, 4),
        padded.slice(4, 6),
        padded.slice(6, 8)
      ];

      bytes.forEach((b, i) => {
        document.getElementById(`be${i}`).textContent = b;
        document.getElementById(`le${i}`).textContent = bytes[3 - i];
      });
    }

    input.addEventListener("input", updateTable);
  })();
</script>
