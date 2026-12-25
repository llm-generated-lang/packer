# Packer

Packer is a byte run-length compressor and decompressor written in BALL. It
uses the RLP1 format.

Part of [BALL](https://github.com/llm-generated-lang/ball), generated for
the [llm-generated-lang research record](https://github.com/llm-generated-lang).

Packer needs the BALL language runtime:
https://github.com/llm-generated-lang/ball

In a BALL checkout with submodules, this repository is at
`subprojects/compressor`.

## Run

From the BALL checkout root:

```
python3 ball subprojects/compressor/packer.rill compress notes.txt
python3 ball subprojects/compressor/packer.rill decompress notes.txt.rlp notes.restored.txt
echo hello | python3 ball subprojects/compressor/packer.rill compress -
```

## Files

- `packer.rill`: command line and host I/O
- `headers/rlp1.rillh`: RLP1 compressor and decompressor
- `governors/packer.rillgov`: resource governor for Packer

## License

MIT. See `LICENSE`.
