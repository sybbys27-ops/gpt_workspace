# Create a SingMap song with 6.3 Astra

[한국어·English README](README.md) · [한국어 안내서](ASTRA_KO.md)

## 1. Analyze the app first

Attach [SingMap.html](SingMap.html) to a conversation with 6.3 Astra and paste the prompt below. Wait to send the MP3.

```text
Read the attached SingMap.html. Inspect the built-in example (seed), validation
(valid), timing calculations (sync), and lyric highlighting (locate). Leave the
HTML unchanged. Briefly explain the JSON structure and validation rules, then
wait for my MP3.

When I send the MP3, transcribe the lyrics and lead melody from this recording.
Return one downloadable UTF-8 JSON file that SingMap can import. Use the MP3
only for analysis. Do not embed or publish the audio. Set sourceStem to the
original filename without its extension and append .json for the output file.

- Follow the example structure for title, artist, duration, first lyric onset,
  beat times, lyric lines, and each syllable's text, start, end and MIDI pitch.
- Measure time in milliseconds from the start of the recording, including the
  intro. Keep the first vocal at its actual offset. Split Korean into syllables
  and English into sung fragments. Each fragment must match the original line
  in order, with identical spelling and case.
- Include every chorus occurrence. Follow one lead voice where singers overlap.
  Leave rests as gaps between syllables.
- Run valid and check that syllables never overlap, last at least 50 ms, and
  agree with the line boundaries and first lyric onset.
- Do not copy timing or pitch values from the example. If you cannot analyze
  the recording, ask for what you need. Flag uncertain words, pitch and timing
  by timestamp and report which checks you actually ran.
```

## 2. Send the MP3

After Astra explains the format, attach an MP3 you have permission to use **in the same conversation**. Ask “Please create the JSON from this recording using the instructions above.” Supply verified lyrics if transcription is difficult.

## 3. Check the result

Put the JSON and MP3 in one folder. Open **곡 목록 → 음악 폴더 선택** (Song list → Select music folder). Compare the opening line, a middle chorus and the last line against the recording. For a consistent offset, shift all lyrics in **가사·음정·싱크** (Lyrics, pitch and timing). For local errors, adjust one line or syllable. Click **JSON 저장** to download your corrections.
