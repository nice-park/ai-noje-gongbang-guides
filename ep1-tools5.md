# 릴스 보고 진짜 깔아봤다 1편 — 무료 툴 5개 설치 설명서

> 「다 알려줌」 시리즈: 릴스에서 본 AI 툴을 실제로 깔아보고, 판정과 설치법을 전부 공개합니다.
> **DM 미끼 아닙니다. 댓글 달 필요도, DM 보낼 필요도 없어요. 이 설명서에 전부 적어뒀습니다.**

1편 최종 판정: **4개 설치**(motion-design-skill, hyperframes, librosa, Blender), **1개 패스**(whisperX → 대신 faster-whisper).

아래 내용은 전부 저희 컴퓨터(Linux, GPU 없음)에서 실제로 설치·실행해 본 기록입니다.
Windows/Mac에서 직접 검증하지 못한 부분은 그렇게 표시했으니, 그 부분은 공식 문서를 확인하세요.

---

## 1. motion-design-skill — 설치 ✅

**뭐 하는 건지 한 줄:** AI에게 모션(움직임) 타이밍·easing 표를 가르쳐 주는 스킬 문서입니다. 자막이 팝인하는 속도, 버튼 눌림 피드백 같은 걸 감이 아니라 표로 정하게 해줘요.

**준비물**
- GitHub 접속 (계정 없어도 다운로드 가능), git이 있으면 clone으로 받을 수 있습니다.
- 스킬 문서를 읽어 쓰는 AI 도구 (저희는 AI 에이전트의 스킬 폴더에 넣고 씁니다)

**설치**

```bash
git clone https://github.com/LottieFiles/motion-design-skill.git
```

git이 없으면 GitHub 저장소 페이지(https://github.com/LottieFiles/motion-design-skill)에서 ZIP으로 받아 압축을 풀어도 됩니다.

받은 `motion-design-skill` 폴더를 쓰는 AI 도구의 스킬 폴더 안에 복사하세요. 예를 들어 스킬 폴더가 `~/.내AI도구/skills/`라면 복사 대상은 `~/.내AI도구/skills/motion-design-skill/` 입니다. (저희는 이 원본을 공방 용도로 다시 써서 `motion_design` 스킬로 쓰고 있어요.)

> ⚠️ 스킬 폴더 위치는 AI 도구마다 다릅니다. 위 경로는 형태를 보여주는 예시이고, 특정 도구의 정확한 경로는 검증 못했습니다. 쓰는 도구의 공식 문서에서 "스킬/규칙 파일 위치"를 확인하세요.

**설치 확인**
- AI에게 "자막 팝인 모션 duration이랑 easing 정해줘"처럼 물어봤을 때, 막연한 답이 아니라 ms 단위 숫자와 easing 이름(예: ease-out-back)이 표 형태로 나오면 제대로 읽히고 있는 겁니다.

**막히는 지점**
- 이건 프로그램이 아니라 문서라서, 설치해도 화면에 뭔가 뜨지 않습니다. "깔렸는지"는 위 확인 질문으로 판단하세요.
- 원본은 MIT 라이선스입니다. 원본 전체 가이드가 필요하면 저장소를 보세요.

---

## 2. hyperframes — 설치 ✅

**뭐 하는 건지 한 줄:** HTML/CSS로 화면을 짜면 설명 영상·타이틀·자막 영상을 MP4로 렌더해 주는 도구입니다. (HeyGen 제작, Apache-2.0, 렌더당 과금 없음)

**준비물**
- Node.js (저희는 Node 24에서 검증)
- FFmpeg (저희 컴퓨터에 이미 설치돼 있던 상태에서 검증)
- 디스크 여유: 첫 실행 때 headless Chromium 약 291MB + npx 캐시 약 177MB가 내려받아집니다.

**설치 명령어 (복붙)**

```bash
npx -y hyperframes@0.10.72 init my-project --example blank --resolution portrait --non-interactive --skip-skills
cd my-project
```

전역 설치 없이 npx로 고정 버전(0.10.72)을 쓰는 방식입니다. 저희가 검증한 버전이 이거예요. 프로젝트 폴더로 들어간 뒤 흐름은 이렇습니다:

```bash
npx -y hyperframes@0.10.72 check    # 린트/레이아웃/모션/대비 검사 — 실패하면 렌더하지 마세요
npx -y hyperframes@0.10.72 render   # MP4 렌더
```

**설치 확인**
- `init`이 끝나고 프로젝트 폴더가 생기면 1차 성공입니다.
- 저희 스모크 테스트: 세로 1080×1920, 2초짜리 한글 타이틀 영상이 `check` 통과 후 약 10초 만에 MP4로 렌더됐고, 프레임을 뽑아 보니 한글이 정상 표시됐습니다. 비슷한 결과(한글 깨짐 없이 MP4 생성)가 나오면 성공이에요.

**막히는 지점과 해결**
- **캐시 권한 오류 (실제로 겪음):** HyperFrames는 다른 사용자도 쓸 수 있게 열린(group/other 쓰기 가능) 캐시 경로를 거부합니다. 홈 폴더 권한이 열려 있는 환경이면 기본 캐시에서 막혀요. 해결은 캐시 폴더를 본인만 접근 가능한 경로로 따로 지정하는 겁니다.

  ```bash
  mkdir -p ~/hyperframes-cache
  chmod 700 ~/hyperframes-cache
  export HYPERFRAMES_CACHE_DIR="$HOME/hyperframes-cache"
  npx -y hyperframes@0.10.72 init my-project --example blank --resolution portrait --non-interactive --skip-skills
  ```

  부모 폴더(홈) 자체가 다른 사용자에게 열려 있는 환경이면 위 예시로도 막힐 수 있습니다. 그럴 땐 부모까지 본인 전용인 다른 경로를 골라 같은 방식으로 지정하세요. (저희 환경에서는 `/root/hyperframes-cache`로 우회했지만, 이건 관리자 권한이 있는 환경 얘기입니다. 일반 사용자 계정에서는 `/root` 아래에 폴더를 만들 수 없으니, 본인 계정 전용 경로를 쓰세요.)
- **텔레메트리/스킬 자동 설치 끄기:** 아래처럼 `export`로 먼저 선언해 두면 이후 명령에 계속 적용됩니다. init이 스킬을 멋대로 설치하지 않게 막는 용도예요.

  ```bash
  export HYPERFRAMES_NO_TELEMETRY=1
  export DO_NOT_TRACK=1
  export HYPERFRAMES_SKIP_SKILLS=1
  ```
- Windows/Mac에서의 설치·실행은 검증 못했습니다. Node와 FFmpeg가 있으면 원리는 같을 것으로 보이지만, 공식 문서를 확인하세요.

---

## 3. librosa — 설치 ✅

**뭐 하는 건지 한 줄:** 음악 파일에서 BPM과 비트(박자) 시각을 뽑아 주는 Python 라이브러리입니다. 릴스 컷·자막 등장을 박자에 맞출 때 씁니다.

**준비물**
- Python 3 (venv를 만들 수 있는 환경)
- FFmpeg 권장: mp3 같은 압축 음원을 읽을 때 디코더가 필요합니다. 저희 환경엔 FFmpeg가 이미 있었고, FFmpeg 없는 환경에서 mp3 로딩이 되는지는 검증 못했습니다.
- 디스크 여유 **499MB**: librosa 본체보다 의존성(numpy/scipy/numba/scikit-learn 등)이 큽니다. 저희 실측으로 전용 환경 전체가 499MB였어요. 그래서 기존 환경과 섞지 않고 전용 venv를 따로 만들었습니다(의존성 충돌 방지).

**설치 명령어 (복붙)**

```bash
python3 -m venv .venv-audio
.venv-audio/bin/pip install librosa==1.0.1
```

저희가 검증한 버전은 librosa 1.0.1이라 버전을 고정했습니다.

> ⚠️ 위 두 번째 줄의 경로(`.venv-audio/bin/...`)는 Linux 기준입니다. Windows에서는 venv 안 실행 파일 위치가 다릅니다(`.venv-audio\Scripts\...` 형태) — Windows 경로는 직접 검증 못했으니 Python 공식 문서를 확인하세요.

**설치 확인**

아래 코드를 `beats.py`로 저장하고 음악 파일을 넣어 실행해 보세요.

```python
import librosa, json, sys
y, sr = librosa.load(sys.argv[1], sr=22050, mono=True)
tempo, beats = librosa.beat.beat_track(y=y, sr=sr, units="time")
json.dump({"tempo": float(tempo), "beats": [round(float(b),3) for b in beats]},
          open("beats.json","w"))
```

```bash
.venv-audio/bin/python beats.py 음악파일.mp3   # 음악파일.mp3는 본인 파일명으로 바꾸세요
```

- `beats.json`이 생기고 안에 tempo 숫자와 beats 시각 배열이 들어 있으면 성공입니다.
- 저희 스모크 테스트: 120BPM 합성 클릭 소리를 넣었더니 tempo 117.45, 비트 간격 0.50초로 나왔습니다. 아래 주의사항 참고.

**막히는 지점과 주의**
- **tempo 숫자는 몇 % 어긋날 수 있습니다.** 격자 양자화 때문이에요(120 → 117.45 실측). 컷 정렬에는 beats 시각 배열을 쓰고, BPM 표시는 반올림해서 말하세요.
- **마디 첫 박(다운비트)은 모릅니다.** 비트는 찾지만 프레이즈 시작점은 귀로 확인해 오프셋을 잡아야 해요.
- 조용한 인트로/브레이크다운 구간에서는 비트가 흔들립니다. 그 구간 컷은 수동 확인하세요.
- 음악 라이선스는 별개입니다. 비트를 뽑았다고 그 음원을 릴스에 써도 되는 건 아니에요.

---

## 4. Blender — 보류했다가 결국 설치 ✅

**뭐 하는 건지 한 줄:** 무료 3D 제작·렌더 프로그램입니다. 제품 360도 회전 영상, 캐릭터 턴테이블 같은 걸 뽑을 때 씁니다.

1편에서는 "무겁다"며 보류했다가 결국 설치했습니다. 설치 과정 전체(다운로드 403 함정, libEGL 오류, 실측 렌더 시간)는 **[2편 설명서](ep2-blender.md)**에 자세히 적어뒀으니 그쪽을 보세요. 핵심만 요약하면:

- blender.org에서 자기 OS용 공식 파일을 받으면 됩니다. 저희는 Blender 5.3.1(Linux x64), 다운로드 388MB → 압축 풀면 1.3GB, 다운로드 파일을 안 지우면 합계 약 1.7GB였습니다.
- 공식 다운로드가 막히면(저희는 Cloudflare 403을 맞았습니다) 공식 미러에서 받아 **sha256 해시값으로 검증**하세요. 검증 없이 미러 파일을 실행하지 마세요.
- GPU 없는 컴퓨터 실측: Workbench 턴테이블 프레임당 0.23~0.55초, EEVEE 스틸 한 장 169.2초. 미리보기·턴테이블은 가볍고, 실사 렌더는 느립니다.

---

## 5. whisperX — 패스 ❌ (대신 faster-whisper)

**뭐 하는 건지 한 줄:** 음성을 자막으로 바꾸고 단어 단위 타이밍까지 맞춰 주는 도구입니다. 기능 자체는 좋아요. 그런데 저희는 패스했습니다.

**왜 패스했나**
- 의존성으로 torch(약 2.8 버전 고정)를 깔아야 해서 설치 용량이 **수 GB**입니다. GPU 없는 컴퓨터에 그걸 얹을 이유가 없었어요.
- 한국어 정렬(alignment) 모델 품질이 검증되지 않았습니다.
- 화자 분리 기능을 쓰려면 Hugging Face 토큰이 따로 필요합니다.
- 릴스 자막 타이밍 용도라면 아래 대안으로 충분했습니다.

**대안: faster-whisper 설치**

**준비물**
- Python 3 (venv를 만들 수 있는 환경)
- FFmpeg (아래 코드가 디코드에 씁니다. 없으면 동작하지 않습니다)

저희는 전용 venv에 faster-whisper 1.2.1을 설치해 검증했습니다. 같은 방식으로 설치하세요.

```bash
python3 -m venv .venv-whisper
.venv-whisper/bin/pip install faster-whisper==1.2.1
```

> ⚠️ 위 경로는 Linux 기준입니다. Windows에서는 venv 안 실행 파일 위치가 다릅니다(`.venv-whisper\Scripts\...` 형태) — 직접 검증 못했으니 Python 공식 문서를 확인하세요.

**모델 크기 권장**
- `tiny` 모델(약 75MB): 빠른 확인용. 저희 검증에서는 15초짜리 한국어 샘플을 CPU에서 3.3초 만에 단어 단위 타임스탬프까지 뽑았습니다.
- 실제 작업용으로는 `base`나 `small` 모델을 권장합니다. (모델별 정확한 다운로드 용량은 여기서 검증 못했으니, 받을 때 표시되는 크기를 확인하세요.)

**사용 코드 (복붙)**

아래 코드를 `transcribe.py`로 저장하세요. 저희가 검증한 방식 그대로입니다: FFmpeg로 먼저 디코드해서 float32 배열로 넘기고, 단어 단위 타임스탬프를 뽑습니다. (이유는 아래 "막히는 지점" 참고)

```python
import subprocess, sys, tempfile, os
import numpy as np
from faster_whisper import WhisperModel

src = sys.argv[1]
model_name = sys.argv[2] if len(sys.argv) > 2 else "tiny"

# 1) FFmpeg로 먼저 디코드 (PyAV 버그 우회): 16kHz mono float32 PCM 파일
with tempfile.NamedTemporaryFile(suffix=".pcm", delete=False) as f:
    pcm_path = f.name
subprocess.run(
    ["ffmpeg", "-y", "-v", "error", "-i", src, "-ar", "16000", "-ac", "1", "-f", "f32le", pcm_path],
    check=True,
)
audio = np.fromfile(pcm_path, dtype=np.float32)
os.unlink(pcm_path)

# 2) 모델 로드 + 전사 (단어 단위 타임스탬프)
model = WhisperModel(model_name)
segments, info = model.transcribe(audio, word_timestamps=True)
for seg in segments:
    print(f"[{seg.start:6.2f} -> {seg.end:6.2f}] {seg.text.strip()}")
    for w in seg.words:
        print(f"    {w.start:6.2f} -> {w.end:6.2f}  {w.word}")
```

실행:

```bash
.venv-whisper/bin/python transcribe.py 음성파일.mp3   # 음성파일.mp3는 본인 파일명으로 바꾸세요
# 실제 작업용 모델로 바꾸려면:
.venv-whisper/bin/python transcribe.py 음성파일.mp3 small
```

**설치 확인**
- 위 명령을 실행하면 구간별 전사 텍스트와 단어별 시작/끝 시간이 줄줄이 출력됩니다. 그게 나오면 성공입니다. (첫 실행 때는 모델을 내려받느라 시간이 걸릴 수 있습니다.)
- 저희 검증: tiny 모델로 15초 한국어 샘플이 CPU 3.3초에 전사됐습니다.

**막히는 지점과 해결 (실제로 겪음)**
- **파일 경로를 바로 넘기면 크래시:** faster-whisper가 내부적으로 쓰는 PyAV 버그로, `model.transcribe("파일.mp3")`처럼 경로를 그대로 넘기면 `av.open() got an unexpected keyword argument 'metadata_errors'` 오류가 납니다. 그래서 위 코드처럼 FFmpeg로 먼저 디코드(`ffmpeg -i 입력.mp3 -ar 16000 -ac 1 -f f32le 출력.pcm`)한 뒤 float32 numpy 배열로 넘기는 겁니다. 코드를 고칠 때도 이 구조는 유지하세요.
- **이름·숫자 검수는 꼭 하세요 (실례 있음):** 저희 검증 샘플에서 "앱 속"이 "앱속"으로 붙어 나오는 띄어쓰기 오류가 실제로 나왔고, 단어 형태를 잘못 듣는 경우도 있었습니다. 고유명사(제품명, 사람 이름)와 숫자는 사람이 한 번 읽고 고쳐야 합니다. 자막을 영상에 굽기 전에 꼭 검수하세요.

---

## 정리

| 툴 | 판정 | 한 줄 이유 |
|---|---|---|
| motion-design-skill | 설치 | 모션 타이밍·easing 표가 쓸모 있음 |
| hyperframes | 설치 | HTML로 설명 영상 렌더, 과금 없음 |
| librosa | 설치 | 비트 추출로 컷 맞추기, 단 499MB |
| Blender | 설치 (2편) | 무겁지만 턴테이블은 가볍게 됨 |
| whisperX | 패스 | 수 GB 설치, faster-whisper로 충분 |

다음에 보고 싶은 릴스 있으면 댓글로 남겨주세요. 또 깔아보고 다 알려드릴게요.

