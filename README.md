# blameline

**Blame, plus the prompt hash and the run id that produced the line.**

Maps a line to the prompt hash and run id that wrote it. The latest overlapping range wins.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_blameline.py
```

## API

`record`, `blame`

## License

MIT
