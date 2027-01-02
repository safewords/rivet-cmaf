# rivet-cmaf

Writes the packages players stream, for
**[rivet](https://github.com/safewords/rivet-transcoder)**. Imported as `cmaf`.

- **`CmafVideoMuxer`, `CmafAudioMuxer`**: coded packets in, `init.mp4` and
  `seg-NNNNN.m4s` out (fragmented MP4, ISO/IEC 23000-19).
- **`hls`**: the playlists, for a finished package and for a live one.
- **`webvtt`**: subtitles, cut on the video's segment grid.
- **`output_fs`**: `OutputFs`, where the files go. The plain file system by
  default; yours, if they must not lie on a disk.
- **`atomic`**: files that appear whole or not at all.

It encodes nothing: the packets come from an encoder, and the playlists'
`CODECS` strings from the caller. Whole files (MP4, WebM and so on) are
`rivet-container`'s, which re-exports all of this.

[How the crates fit together](https://github.com/safewords/rivet-transcoder/blob/develop/docs/crates.md)

## Committing

Formatting, clippy (with its pedantic lints) and the tests are checked before
a commit, so that what is pushed has passed them. Turn the hook on once in
each clone:

```sh
git config core.hooksPath .githooks
```

It runs the commands in [`.githooks/checks`](.githooks/checks) when a commit
stages something they could judge, and refuses the commit at the first that
fails.
