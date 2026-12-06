---
layout: default
title: "Endianness: A Concise Guide"
description: "Byte order in computing: origin, examples, hardware, protocols, and an interactive byte-layout explorer."
---

<style>
  :root {
    --be: #2563eb;      /* big-endian: blue   */
    --le: #ea580c;      /* little-endian: orange */
    --mid: #7c3aed;     /* middle-endian: purple */
    --warn: #dc2626;    /* attention: red     */
    --ok: #16a34a;      /* good / safe: green */
    --muted: #6b7280;
    --line: #e5e7eb;
    --card: #f9fafb;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --be: #60a5fa; --le: #fb923c; --mid: #a78bfa; --warn: #f87171;
      --ok: #4ade80; --muted: #9ca3af; --line: #374151; --card: #111827;
    }
  }
  .be { color: var(--be); font-weight: 600; }
  .le { color: var(--le); font-weight: 600; }
  .mid { color: var(--mid); font-weight: 600; }
  .warn { color: var(--warn); font-weight: 600; }
  .ok { color: var(--ok); font-weight: 600; }
  .muted { color: var(--muted); }
  .note { border-left: 3px solid var(--warn); background: var(--card); padding: .6rem .9rem; border-radius: 0 6px 6px 0; margin: 1rem 0; }
  .note.info { border-left-color: var(--be); }
  .note.good { border-left-color: var(--ok); }
  .endian-demo { border: 1px solid var(--line); background: var(--card); border-radius: 10px; padding: 1rem 1.2rem; margin: 1.5rem 0; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
  .endian-demo label { font-size: .85rem; color: var(--muted); display: block; margin-bottom: .3rem; }
  .endian-demo input { font: inherit; padding: .4rem .6rem; border: 1px solid var(--line); border-radius: 6px; background: transparent; color: inherit; width: 11ch; }
  .endian-demo .row { display: flex; align-items: center; gap: .5rem; margin: .8rem 0 .2rem; flex-wrap: wrap; }
  .endian-demo .tag { width: 7.5rem; font-size: .8rem; font-weight: 600; }
  .endian-demo .cell { min-width: 3.2rem; text-align: center; padding: .45rem .3rem; border-radius: 6px; border: 2px solid; font-weight: 600; transition: all .2s; }
  .endian-demo .addr { display: flex; gap: .5rem; margin-left: 8.0rem; font-size: .72rem; color: var(--muted); }
  .endian-demo .addr span { min-width: 3.2rem; text-align: center; }
  .endian-demo .msb-b { border-color: var(--warn); color: var(--warn); }
  .endian-demo .mid-b { border-color: var(--mid); color: var(--mid); }
  .endian-demo .lsb-b { border-color: var(--ok); color: var(--ok); }
  .endian-demo .err { color: var(--warn); font-size: .85rem; min-height: 1.1rem; }
  .endian-demo button { font: inherit; font-size: .8rem; padding: .25rem .6rem; border: 1px solid var(--line); border-radius: 6px; background: transparent; color: inherit; cursor: pointer; }
  .endian-demo button:hover { border-color: var(--be); }
  .legend { font-size: .8rem; margin-top: .8rem; }
  .cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 1rem; margin: 1.2rem 0; }
  .card { border: 1px solid var(--line); border-top: 4px solid var(--accent); background: var(--card); border-radius: 10px; padding: .9rem 1rem; }
  .card h4 { margin: 0 0 .15rem; color: var(--accent); font-size: 1.05rem; }
  .card .sub { color: var(--muted); font-size: .8rem; margin-bottom: .6rem; }
  .card dl { margin: 0; }
  .card dt { font-size: .7rem; text-transform: uppercase; letter-spacing: .05em; color: var(--muted); margin-top: .6rem; }
  .card dd { margin: .1rem 0 0; font-size: .9rem; }
  .card code { font-size: .82rem; }
  .card.be { --accent: var(--be); }
  .card.le { --accent: var(--le); }
  .card.ne { --accent: var(--mid); }
</style>

# Endianness

*A concise guide to byte order in computing.*

> **In one line:** endianness is the order in which the bytes of a multi-byte value are stored in memory or sent over a wire, and the two main flavours are <span class="be">big-endian</span> and <span class="le">little-endian</span>.

---

## 1. What it is

Computers address memory in small units, usually 8-bit **bytes**. Values larger than one byte (16, 32, 64 bits) therefore occupy several consecutive addresses, and a choice must be made about which end of the number goes first.

| | Stores first (lowest address) | Mnemonic |
|---|---|---|
| <span class="be">Big-endian (BE)</span> | **Most** significant byte | Reads like written numbers, big end first |
| <span class="le">Little-endian (LE)</span> | **Least** significant byte | Little end first |

The "end" in the name refers to the end of the number that sits at the lowest address.

<div class="note info">
<b>Good to know.</b> The initial choice for a new design is often arbitrary, but later revisions keep it for backward compatibility. Both orders remain in wide use today.
</div>

### At a glance

<div class="cards">
<div class="card be">
<h4>Big-endian (BE)</h4>
<div class="sub">Big end first</div>
<dl>
<dt>Lowest address holds</dt><dd>Most significant byte</dd>
<dt><code>0x0A0B0C0D</code> in memory</dt><dd><code>0A 0B 0C 0D</code></dd>
<dt><code>JOHN</code> in a hex dump</dt><dd><code>J O H N</code> (reads naturally)</dd>
<dt>Typical users</dt><dd>IBM z/Architecture, Motorola 68000, OpenRISC, <b>network order</b></dd>
<dt>Strengths</dt><dd>Comparison, division and string ordering are marginally simpler</dd>
<dt>Watch out</dt><dd><span class="warn">Needs swapping on little-endian hosts; <code>htonl</code> is a no-op here</span></dd>
</dl>
</div>
<div class="card le">
<h4>Little-endian (LE)</h4>
<div class="sub">Little end first</div>
<dl>
<dt>Lowest address holds</dt><dd>Least significant byte</dd>
<dt><code>0x0A0B0C0D</code> in memory</dt><dd><code>0D 0C 0B 0A</code></dd>
<dt><code>JOHN</code> in a hex dump</dt><dd><code>N H O J</code> (looks reversed)</dd>
<dt>Typical users</dt><dd>x86 / x86-64, most ARM, base RISC-V, PDP-11, VAX; SMB, CANopen, FAT</dd>
<dt>Strengths</dt><dd>Add, subtract and multiply (carry propagation) are marginally simpler; same address readable at 8/16/32 bits</dd>
<dt>Watch out</dt><dd><span class="warn">Hex dumps look backwards; swap needed for network order</span></dd>
</dl>
</div>
<div class="card ne">
<h4>Middle / mixed (NE)</h4>
<div class="sub">Neither pure BE nor LE</div>
<dl>
<dt>Lowest address holds</dt><dd>Depends: words and bytes follow different orders</dd>
<dt><code>0x0A0B0C0D</code> in memory</dt><dd><code>0B 0A 0D 0C</code> (PDP-endian)</dd>
<dt><code>JOHN</code> in a hex dump</dt><dd><code>O J N H</code> (PDP-11)</dd>
<dt>Typical users</dt><dd>PDP-11 32-bit longs, some ARM doubles, VAX floating point, IA-32 segment descriptors</dd>
<dt>Strengths</dt><dd>Mostly historical; arose from combining 16-bit words with a different word order</dd>
<dt>Watch out</dt><dd><span class="warn">Rare and easy to misread; always check the platform manual</span></dd>
</dl>
</div>
</div>

<span class="muted">Bi-endian CPUs (PowerPC, MIPS, SPARC V9, ARM v3+, RISC-V) can switch between BE and LE, so they are not a separate order.</span>

---

## 2. Origin of the names

The terms <span class="be">big-endian</span> and <span class="le">little-endian</span> were introduced by **Danny Cohen** in a 1980 Internet Experiment Note, *"On Holy Wars and a Plea for Peace"* (IEN 137), also published in *IEEE Computer* in 1981.

He borrowed them from Jonathan Swift's satirical novel ***Gulliver's Travels*** (1726). On the island of Lilliput, scholars are split by an endless feud over how to correctly crack a boiled egg:

- **Big-Endians** break the big end of the shell.
- **Little-Endians** break the small end.

Cohen's point was that the computing debate over byte order was just as arbitrary and just as heated.

---

## 3. A worked example

Take the 32-bit value `0x0A0B0C0D`. Its bytes, from most to least significant, are `0A 0B 0C 0D`.

| Address | +0 | +1 | +2 | +3 |
|---|:-:|:-:|:-:|:-:|
| <span class="be">Big-endian</span> | `0A` | `0B` | `0C` | `0D` |
| <span class="le">Little-endian</span> | `0D` | `0C` | `0B` | `0A` |
| <span class="mid">PDP-endian (middle)</span> | `0B` | `0A` | `0D` | `0C` |

### The "JOHN" example

Pack the ASCII string `JOHN` into a 32-bit integer (as FourCC-style codes do), then look at it in a hex dump:

| Machine | Reading memory left to right |
|---|---|
| <span class="be">Big-endian</span> | `J O H N` (looks right) |
| <span class="le">Little-endian</span> | `N H O J` (appears reversed) |
| <span class="mid">PDP-11 (middle-endian)</span> | `O J N H` |

<div class="note">
<b class="warn">Gotcha.</b> In a left-to-right hex dump, little-endian numbers look backwards. That is correct behaviour, just visually counterintuitive.
</div>

### A famous bug

When early Unix was ported to an IBM Series/1 (big-endian), a program meant to print `Unix` printed **`nUxi`** instead, a classic symptom of mixing byte orders.

---

## 4. Try it yourself

Enter any hex value up to 8 digits and see how it is laid out in memory.

<div class="endian-demo" id="endian-demo"></div>
<script>
(function () {
  var root = document.getElementById('endian-demo');
  root.innerHTML =
    '<label for="hexin">32-bit value (hex)</label>' +
    '<input id="hexin" value="0A0B0C0D" maxlength="8" spellcheck="false" autocomplete="off"> ' +
    '<button id="b1" type="button">0A0B0C0D</button> ' +
    '<button id="b2" type="button">4A000000</button> ' +
    '<button id="b3" type="button">4A4F484E (JOHN)</button>' +
    '<div class="err" id="hexerr"></div>' +
    '<div class="addr"><span>+0</span><span>+1</span><span>+2</span><span>+3</span></div>' +
    '<div class="row"><span class="tag be">Big-endian</span><span id="r-be"></span></div>' +
    '<div class="row"><span class="tag le">Little-endian</span><span id="r-le"></span></div>' +
    '<div class="row"><span class="tag mid">PDP-endian</span><span id="r-mid"></span></div>' +
    '<div class="row"><span class="tag muted">As ASCII</span><span id="asc" class="muted"></span></div>' +
    '<div class="legend"><span class="warn">&#9632; most significant byte</span> &nbsp; <span class="mid">&#9632; middle bytes</span> &nbsp; <span class="ok">&#9632; least significant byte</span></div>';
  var inp = document.getElementById('hexin'), err = document.getElementById('hexerr');
  function cls(i) { return i === 0 ? 'msb-b' : (i === 3 ? 'lsb-b' : 'mid-b'); }
  function cells(order, bytes) {
    return order.map(function (i) {
      return '<span class="cell ' + cls(i) + '">' + bytes[i] + '</span>';
    }).join('');
  }
  function asciiOf(order, bytes) {
    return order.map(function (i) {
      var c = parseInt(bytes[i], 16);
      return (c >= 32 && c < 127) ? String.fromCharCode(c) : '.';
    }).join(' ');
  }
  function render() {
    var v = inp.value.trim().toUpperCase();
    if (!/^[0-9A-F]{1,8}$/.test(v)) { err.textContent = 'Enter 1-8 hex digits (0-9, A-F).'; return; }
    err.textContent = '';
    v = ('00000000' + v).slice(-8);
    var b = [v.slice(0, 2), v.slice(2, 4), v.slice(4, 6), v.slice(6, 8)];
    document.getElementById('r-be').innerHTML = cells([0, 1, 2, 3], b);
    document.getElementById('r-le').innerHTML = cells([3, 2, 1, 0], b);
    document.getElementById('r-mid').innerHTML = cells([1, 0, 3, 2], b);
    document.getElementById('asc').textContent = 'BE: ' + asciiOf([0, 1, 2, 3], b) + '   |   LE: ' + asciiOf([3, 2, 1, 0], b);
  }
  inp.addEventListener('input', render);
  [['b1', '0A0B0C0D'], ['b2', '4A000000'], ['b3', '4A4F484E']].forEach(function (p) {
    document.getElementById(p[0]).addEventListener('click', function () { inp.value = p[1]; render(); });
  });
  render();
})();
</script>

<span class="muted">Tip: try `4A000000`. In little-endian, the same address can be read as 8-, 16-, 24- or 32-bit and still yield the value `0x4A`. See section 6.</span>

---

## 5. Who uses what

| Order | Examples |
|---|---|
| <span class="be">**Big-endian**</span> | IBM System/360 and successors (z/Architecture), Motorola 6800 / 68000 series, OpenRISC, PDP-10 byte instructions, IBM Series/1; **network protocols** (Internet protocol suite) |
| <span class="le">**Little-endian**</span> | x86 / x86-64, most ARM implementations, base RISC-V, PDP-11 and VAX, MOS 6502, Z80, Atmel AVR, Nios II, Qualcomm Hexagon |
| <span class="ok">**Bi-endian** (switchable)</span> | PowerPC / Power ISA, SPARC V9, ARM v3+, MIPS, DEC Alpha, PA-RISC, SuperH SH-4, IA-64, RISC-V |

### Why x86 is little-endian

The Datapoint 2200 used bit-serial logic and stored data little-endian so that **carry propagation** (which starts at the least significant digit) was easy. Intel's 8008 copied the order for compatibility, and the choice carried through the 8086 and every x86 successor.

### "Bi-endian" is not always what it seems

- **ARM, C-Sky, RISC-V** are bi-endian on paper but effectively little-endian in practice.
- **SPARC** is bi-endian on paper but effectively big-endian in practice.
- **IBM Power**: AIX and IBM i run big-endian; Linux moved to little-endian (around 2019) to ease porting from x86.
- Some chips allow endianness to be chosen **per page** or even **per load/store instruction** (SPARC V9).
- ARM offers two big-endian modes: **BE-32** (word-invariant) and **BE-8** (byte-invariant, ARMv6+).

---

## 6. Why it matters for software

### Arithmetic and comparison

- **Addition, subtraction, multiplication** start at the least significant digit, which is marginally simpler on <span class="le">little-endian</span> machines.
- **Comparison and division** start at the most significant digit, which is marginally simpler on <span class="be">big-endian</span> machines.
- High-performance CPUs fetch multi-byte operands as fast as single bytes, so in practice the hardware cost difference is negligible.

### Reading the same address at different widths

On little-endian, a small value stored as `4A 00 00 00` can be read at the same address as 8, 16, 24 or 32 bits and keep its value. This is occasionally exploited by optimizers and assembly programmers. Type punning of this kind is **not allowed in C++** and is implementation-defined in C11.

### Byte swapping

Converting between orders is called **byte-swapping**. Common tools:

| Where | API |
|---|---|
| Sockets (16/32-bit) | `htons`, `htonl`, `ntohs`, `ntohl` (may be no-ops on big-endian hosts) |
| BSD / glibc | `<endian.h>`: `htobe*`, `htole*`, `be*toh`, `le*toh` (up to 64-bit) |
| macOS | `OSByteOrder.h` |
| GCC / Clang | `__builtin_bswap32` and friends |
| C++23 | `std::byteswap` |
| CPU instructions | x86 `bswap` and `movbe`, ARM `rev` |

```cpp
// C++20: detect host endianness at compile time
#include <bit>

constexpr bool is_little = std::endian::native == std::endian::little;
static_assert(is_little || std::endian::native == std::endian::big,
              "mixed-endian platform");

// C++23: swap byte order of an integer
#include <cstdint>
uint32_t x = 0x0A0B0C0Du;
uint32_t y = std::byteswap(x);   // 0x0D0C0B0A
```

<div class="note good">
<b class="ok">Rule of thumb.</b> A plain assignment like <code>a = b</code> is independent of endianness. Trouble only appears when bytes cross a boundary: files, sockets, hardware registers, or casts between integer widths.
</div>

---

## 7. Files and formats

| Format | How it handles byte order |
|---|---|
| **TIFF** | Header begins `II` (<span class="le">Intel, little</span>) or `MM` (<span class="be">Motorola, big</span>). Both are palindromes, so they read the same either way. |
| **Unicode (UTF-16 / UTF-32)** | Optional **byte order mark** U+FEFF. UTF-32 BE starts `00 00 FE FF`; LE starts `FF FE 00 00`. |
| **FAT filesystem** | Always <span class="le">little-endian</span> (a legacy of the Intel 8080), even on big-endian platforms. |
| **ZFS** | Adaptive endianness; works with both. |
| **XLS (Excel)** | Fixed little-endian; big-endian Mac versions had to swap on load and save. |
| **MATLAB `.mat`, `.bil`** | Fixed order or a stored flag, so effectively endianness-independent. |
| **Fortran unformatted files** | <span class="warn">Not portable.</span> Record length markers are wrong when read on the other endianness, causing runtime errors. Compilers offer `CONVERT=` options to fix this. |

---

## 8. Networks

- **Network order** = <span class="be">big-endian</span> for the Internet protocol suite (RFC 1700).
- Not universal: **SMB**, **CANopen** and **Ethernet Powerlink** are <span class="le">little-endian</span>.
- Floating point has no network standard, so **XDR** uses big-endian IEEE 754.

### Bit order is a separate question

Bit order within a byte need not match byte order.

| Link | Bit order |
|---|---|
| RS-232 | Least significant bit first |
| I²C | Most significant bit first |
| SPI | Either |
| Ethernet | Bits least-significant-first, but bytes big-endian |

---

## 9. Mixed and unusual cases

- **Middle-endian / PDP-endian**: the PDP-11 stores a 32-bit integer as two little-endian 16-bit words in big-endian word order. `0x0A0B0C0D` becomes `0B 0A 0D 0C`.
- **Floating point** can differ from integers on some hardware: some ARM processors store each 32-bit half of a double little-endian but the high word first, and VAX floats store little-endian 16-bit words in big-endian order.
- **IEEE 754** itself does not specify endianness, though on modern machines floats and integers share the same order.
- **IA-32 segment descriptors** store a 32-bit base address in little-endian order, but split across four non-consecutive bytes.
- **Intel 8051** is mostly little-endian but expects `LJMP`/`LCALL` addresses in big-endian.
- **Mixed devices**: some chips use one order for registers and another for RAM (for example, the TI BQ27421 battery gauge).

---

## 10. Cheat sheet

<div class="note info">
<b>Remember</b>
<ol>
<li><span class="be">Big-endian</span> = most significant byte at the <b>lowest</b> address = network order.</li>
<li><span class="le">Little-endian</span> = least significant byte at the <b>lowest</b> address = x86, most ARM, RISC-V.</li>
<li>Convert at the <b>boundary</b> (file, socket, device), not in the middle of your logic.</li>
<li>Prefer fixed, documented byte orders in formats and protocols, or include a marker (BOM, <code>II</code>/<code>MM</code>).</li>
<li>Never assume <code>float</code> and <code>int</code> layouts match on exotic or embedded hardware.</li>
</ol>
</div>

---

## Source and further reading

Summarized from the Wikipedia article [**Endianness**](https://en.wikipedia.org/wiki/Endianness). Key primary sources cited there:

- Danny Cohen, [*On Holy Wars and a Plea for Peace*](https://www.rfc-editor.org/ien/ien137.txt) (IEN 137, 1980)
- Jonathan Swift, [*Gulliver's Travels*, Voyage to Lilliput, Ch. IV](https://en.wikisource.org/wiki/The_Works_of_the_Rev._Jonathan_Swift/Volume_6/A_Voyage_to_Lilliput/Chapter_4)
- [RFC 1700](https://datatracker.ietf.org/doc/html/rfc1700#page-3): network order is big-endian
- [`std::byteswap`](https://en.cppreference.com/w/cpp/numeric/byteswap) on cppreference
