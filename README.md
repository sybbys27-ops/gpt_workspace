# SingMap
<img width="1872" height="909" alt="image" src="https://github.com/user-attachments/assets/a0949085-5e59-48e6-8873-d07f5f41981f" />


[한국어](#한국어) · [English](#english) · [SingMap.html](SingMap.html) · [Astra 한국어](ASTRA_KO.md) · [Astra English](ASTRA_EN.md)

## 한국어

SingMap은 가사를 보며 음높이와 박자를 익히는 노래 연습 앱입니다. 상단 두 칸이 번갈아 현재 가사를 보여 줍니다. 막대가 높을수록 높은 음이고, 길수록 오래 부릅니다. 막대 사이의 빈칸은 쉬는 시간입니다.

### 처음 사용하기

1. [SingMap.html](SingMap.html)을 열고 GitHub의 **Download raw file** 버튼으로 저장하세요. 파일 이름은 그대로 유지하세요.
2. 내려받은 파일을 브라우저에서 여세요. 설치 없이 내장곡 **꿈꾸던 어른이 되었나요?** 를 바로 연습할 수 있습니다.
3. **시작**을 누르면 첫 가사부터 1배속으로 진행됩니다. **두 박 준비**를 켜면 음절 시작점에서 두 박을 센 뒤 출발합니다.

### 곡 추가와 연속 재생

- **곡 목록 → JSON · MP3 파일 선택**에서 곡 정보를 추가하세요. JSON만 있으면 가이드음으로 연습할 수 있습니다. 새 곡을 만들려면 [6.3 Astra 안내서](ASTRA_KO.md)를 참고하세요.
- **음악 폴더 선택**은 하위 폴더까지 살펴보고 SingMap 형식의 JSON을 등록합니다. 자동 연결하려면 원본 이름을 유지하세요. 예를 들어 `Song.json`과 `Song.mp3`를 함께 두면 됩니다. JSON에 `sourceStem`이 있으면 이 값이 연결 기준입니다.
- **MP3 연결**로 직접 고른 파일은 이름과 관계없이 현재 곡에 연결됩니다. 하늘색 **♫ MP3**는 연결된 곡이고 민트색 배경의 **✓**는 현재 곡입니다.
- 원하는 곡을 체크하고 **선택 재생**을 누르세요. 목록의 위에서 아래 순서로 재생합니다. **1회 재생**은 마지막 곡에서 멈추고 **루프 재생**은 첫 곡으로 돌아갑니다. 두 곡 이상 선택하면 상단 곡명 옆에 현재 순서가 표시됩니다. 예를 들어 **2/3**은 선택한 세 곡 중 두 번째입니다.
- **선택 삭제**는 앱 목록과 해당 곡의 앱 내 수정 내용을 지웁니다. PC에 저장된 파일은 유지됩니다.

### 연습과 수정

| 하고 싶은 일 | 조작 |
| --- | --- |
| 재생·일시정지 | 하단 버튼, Enter 또는 스페이스바 |
| 원하는 부분부터 연습 | 가사나 음절을 클릭하거나 재생 막대를 움직이세요. 일시정지 중에는 위치만 바뀝니다. |
| 화면 조절 | 두 줄씩 묶기, 색 채우기, 글자 확대, 진행선, 전체화면 |
| 소리 선택 | 가이드음, 원곡 MP3 또는 무음. MP3 음량은 0~100%로 조절합니다. |
| 곡명·가사 수정 | 상단 제목을 클릭하거나 가사 음절을 더블클릭하세요. |
| 음정·시간 보정 | **가사·음정·싱크**에서 반음 단위로 음정을 바꾸고 0.05초 단위로 음절 시작·끝, 한 줄, 전체 가사를 조정하세요. **이 줄부터 확인**으로 들어 보세요. |

곡 목록과 수정 내용, 체크 상태, 반복 설정, MP3 음량은 브라우저에 저장됩니다. 지원 브라우저에서는 MP3 원본을 복사하지 않고 읽기용 파일·폴더 연결 정보만 저장합니다. 음악 폴더를 한 번 선택한 뒤 같은 브라우저에서 다시 열면 권한이 유지된 곡은 자동 연결됩니다. 필요하면 **곡 목록 → MP3 다시 연결**을 누르세요. 원본을 이동했거나 일반 파일 선택을 사용했다면 다시 선택하세요. **연결 정보 지우기**는 다음 실행부터 자동 연결을 해제합니다. 브라우저 저장 공간은 제한되어 있으므로 수정한 곡은 **JSON 저장**으로 백업하세요. 원곡 버전이 다르면 싱크가 어긋날 수 있습니다.

## English

SingMap helps you practice pitch and rhythm while following lyrics. The two live panels take turns showing the active line. Higher bars mean higher notes, longer bars mean longer notes, and gaps indicate rests. The controls are in Korean.

### Quick start

1. Open [SingMap.html](SingMap.html) on GitHub and click **Download raw file**. Keep the original filename.
2. Open the downloaded file in a browser. The built-in song **꿈꾸던 어른이 되었나요?** works without installation or extra files.
3. Click **시작** (Start) to play from the first lyric at normal speed. Enable **두 박 준비** for a two-beat count-in when starting on a syllable.

### Add songs and play a selection

- Open **곡 목록 → JSON · MP3 파일 선택** (Song list → Select files). A JSON file alone supports guide playback. To create one, follow the [6.3 Astra guide](ASTRA_EN.md).
- **음악 폴더 선택** scans the selected folder and its subfolders for compatible song maps. Keep matching filenames such as `Song.json` and `Song.mp3` for automatic linking. If the JSON specifies `sourceStem`, that name takes priority.
- **MP3 연결** links any manually selected MP3 to the current song regardless of filename. A blue **♫ MP3** marks a linked track. A mint background and **✓** mark the current song.
- Check songs and click **선택 재생** (Play selection). Songs play in list order. **1회 재생** stops after the last song. **루프 재생** returns to the first. With multiple songs selected, **2/3** beside the title means the second of three selected songs.
- **선택 삭제** removes checked songs and their edits from the app. Files on your computer stay intact.

### Practice and edit

| Task | Control |
| --- | --- |
| Play or pause | Use the playback button, Enter or Space. |
| Start at a specific point | Click a line or syllable, or drag the seek bar. Seeking while paused keeps playback paused. |
| Adjust the display | Pair lines, choose color fill, enlarged text or a moving cursor, or switch to full screen. |
| Choose audio | Select guide, original MP3 or silent mode. MP3 volume ranges from 0 to 100%. |
| Rename or fix lyrics | Click the title or double-click a syllable. |
| Adjust pitch and timing | Open **가사·음정·싱크**. Change pitch by semitones and adjust syllable boundaries, a line or all lyrics in 50 ms steps. Preview with **이 줄부터 확인**. |

The browser stores the song list, edits, checked songs, repeat setting and MP3 volume. Supported browsers remember read-only file or folder handles and relative paths without copying MP3 audio. Select your folder once. Reopening the app in the same browser reconnects originals if permission remains active. Use **곡 목록 → MP3 다시 연결** to renew access. Reselect moved files or files imported with the fallback picker. **연결 정보 지우기** forgets links for future sessions. Browser storage is limited, so use **JSON 저장** to download a backup of each edited song. Different recordings can have different timing.
