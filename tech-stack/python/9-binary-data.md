<a id="readme-top"></a>

## Binary data

When we read a network packet we start with bytes. We need to
know which bytes stand for text, which stand for numbers and
how the sender encoded each field.

### Encoding and decoding

```python
text = "té"
data = text.encode("utf-8")
print(data)  # => b't\xc3\xa9'
print(data[0], data[:1])  # => 116 b't'
print(data.decode("utf-8"))  # => té
```

`str.encode` produces bytes. `bytes.decode` produces text.
`str(data)` gives us the printable representation including `b`
and quotes. An invalid UTF-8 sequence raises `UnicodeDecodeError`
by default. Replacing malformed input with `errors="replace"`
loses information.

**What if a chunk ends after `0xc3`?** The next byte belongs
to the same character. Let a [text stream](./32-files-and-streams.md) handle boundaries
or use `codecs.getincrementaldecoder("utf-8")()` and finish with
`decoder.decode(b"", final=True)` to check for incomplete input.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Copies and views

| Type | Can we edit the bytes? | What does an ordinary slice do? |
|---|---|---|
| `bytes` | No | Produces a bytes value, usually a copy for part of the data |
| `bytearray` | Yes | Copies bytes into a new bytearray |
| `memoryview` | If the exporter allows it and the view is writable | Shares the buffer |

```python
packet = bytearray(b"00tea")
saved = packet[2:]
with memoryview(packet) as view, view[2:] as payload:
    payload[0] = ord("T")
    print(payload.tobytes())  # => b'Tea'

packet.append(33)
print(packet)  # => bytearray(b'00Tea!')
print(saved)  # => bytearray(b'tea')
```

<details>
<summary><strong>Under the hood</strong> · What did the view allocate?</summary>

The buffer protocol lets `bytearray` expose its storage. A view
needs metadata such as the format, length and stride. Taking the
slice creates a second view without copying the three bytes.
`tobytes` explicitly makes a bytes copy.

A small view can keep a large packet alive. Resizing a `bytearray`
while a view exports its buffer raises `BufferError`. Both `with`
blocks release their views before the append. A read-only view
can still see changes through another reference.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a binary field

```python
from struct import Struct

header = Struct("!BH")
packet = header.pack(1, 300) + b"tea"
print(packet.hex())  # => 01012c746561
print(header.size, header.unpack_from(packet))  # => 3 (1, 300)
print(int.from_bytes(packet[1:3], "big"))  # => 300
print((300).to_bytes(2, "little").hex())  # => 2c01
```

`!` selects network byte order, most significant byte first.
`B` reads an unsigned byte and `H` an unsigned two-byte integer.
`unpack_from` reads from the buffer without a header slice. It
raises `struct.error` for a short buffer. Use an explicit byte
order for a file format. The native layout can include padding.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Strings and Unicode](./8-strings-and-unicode.md) · [Contents](./README.md#contents) · [10. Lists, tuples and ranges](./10-lists-tuples-and-ranges.md) →
