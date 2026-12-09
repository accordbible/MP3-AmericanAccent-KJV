# MP3-AmericanAccent-KJV

Verse-by-verse Bible audio dataset in MP3 format with an American English accent for the **King James Version (KJV)**.

## Dataset Overview

- **Translation:** King James Version (KJV)
- **Accent / Voice:** American English (`Easton`)
- **Coverage:** 66 books, 1,189 chapters (31,102 verse MP3 files)
- **Archives:** 68 `.zip` files (~1.9 GB total; each archive is under 99 MB to comply with GitHub file size limits, with longer books split by chapter range)
- **Format:** MP3 (`libmp3lame`, VBR `-qscale:a 2`)

### Directory & File Structure

Extracting all `.zip` archives into a single directory produces one folder per chapter and one MP3 file per verse:

```text
<book>_<chapter>/KJV_<book>_<chapter>_<verse>.mp3
```

For example, Genesis 1:1 is stored at:

```text
1_1/KJV_1_1_1.mp3
```

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio.sh`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio.sh), with [`phonon-mp3.sh`](https://github.com/accordbible/data/blob/main/scripts/audio/phonon-mp3.sh)
- **Speech Model:** [`phonon:40m-en`](https://ollama.com/library/phonon) running locally via [Ollama](https://ollama.com/) (voice: `Easton`)
- **Encoding:** Generated WAV output converted to MP3 using `ffmpeg` (`-codec:a libmp3lame -qscale:a 2`)
- **Source Text:** Plain verse text read from `KJV.bible` (`VersesPlain` table, falling back to `Verses`), with markup tags stripped before synthesis
- **Packaging:** [`package_audio.sh`](https://github.com/accordbible/data/blob/main/scripts/audio/package_audio.sh) archives one book per zip, splitting long books by chapter range to stay under the GitHub file-size limit

## License

<a href="https://accord.bible">AccordBible</a> © 2026 by <a href="https://github.com/accordbible">AccordBible Team</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;margin-left: .2em;">
