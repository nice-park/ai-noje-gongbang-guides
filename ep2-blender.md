# 릴스 보고 진짜 깔아봤다 2편 — Blender 설치 설명서

> 「다 알려줌」 시리즈: 릴스에서 본 AI 툴을 실제로 깔아보고, 판정과 설치법을 전부 공개합니다.
> **DM 미끼 아닙니다. 댓글 달 필요도, DM 보낼 필요도 없어요. 이 설명서에 전부 적어뒀습니다.**

Blender는 용량 크고 무거워서 1편에서는 보류했었습니다. 게다가 저희 컴퓨터엔 GPU가 없어요.
그래서 사용법 문서(스킬)만 세팅해두고 설치는 안 했었는데, 결국 깔았습니다. 그 전 과정을 그대로 적습니다.

아래 내용은 저희 컴퓨터(Linux x64, GPU 없음)에서 실제로 설치·실행한 기록입니다.
Windows/Mac 설치는 직접 검증하지 못했으니, 그 부분은 그렇게 표시했습니다.

---

## Blender가 뭐 하는 건지 한 줄

무료 3D 제작·렌더 프로그램입니다. 제품 360도 회전 영상, 캐릭터 턴테이블, 3D 로고 회전 컷 같은 걸 뽑을 때 씁니다. 무료/GPL이고, 만든 결과물은 본인 것입니다.

## 준비물

- 디스크 여유: 다운로드 파일 388MB, 압축 풀면 1.3GB (다운로드 파일을 안 지우면 합계 약 **1.7GB**) (저희 실측, Blender 5.3.1 Linux x64 기준)
- FFmpeg (렌더한 PNG 프레임들을 MP4 영상으로 합칠 때 씁니다. 스틸 한 장만 확인할 거면 없어도 됩니다)
- GPU는 없어도 됩니다. 다만 렌더 속도는 아래 실측 숫자를 보고 판단하세요.
- 계정은 필요 없습니다.

## 설치 (따라 하기)

### 1단계. 공식 파일 다운로드

blender.org에서 자기 OS용 최신 안정 버전을 받으세요. 저희가 받은 건 **Blender 5.3.1 (Linux x64)** 공식 tarball입니다. 아래 명령어의 파일명에 들어간 `5.3.1`은 저희가 받은 버전이니, 다른 버전을 받았다면 파일명 속 버전 숫자를 받은 파일에 맞게 바꾸세요.

> ⚠️ Windows/Mac용 설치 파일(.msi/.dmg 등)의 설치 과정은 직접 검증 못했습니다. 보통은 받아서 설치 마법사를 따라가면 되지만, 정확한 절차는 blender.org 공식 안내를 확인하세요. 아래 2~4단계의 함정(libEGL 등)은 Linux 헤드리스 환경 얘기라 Windows/Mac에서는 보통 해당 없습니다.

### 2단계. 공식 다운로드가 막히면 — 공식 미러 + sha256 검증 (실제로 겪음)

저희는 공식 다운로드 서버(download.blender.org)에서 **Cloudflare 403** 오류로 막혔습니다. 그래서 Blender 공식 미러 서비스 중 하나인 Berkeley OCF 미러(mirrors.ocf.berkeley.edu/blender)에서 받았고, **sha256 해시값을 공식 값과 대조해 검증한 뒤** 사용했습니다.

미러에서 받을 때 꼭 지킬 것:

1. 아무 사이트나 검색해서 받지 말고, **Blender 공식 미러 목록에 있는 미러**에서 받으세요.
2. 해시 파일도 같이 받으세요. 미러의 같은 버전 폴더 안에 `blender-5.3.1.sha256` 같은 이름의 파일이 함께 들어 있습니다. (blender.org 다운로드 페이지에서도 받을 수 있습니다.)
3. 받은 파일의 sha256 해시를 계산해, 공식 sha256 파일에 적힌 값과 **글자 하나까지 같은지** 확인하세요.

   ```bash
   cd ~/Downloads   # 파일을 받은 폴더로 이동 (경로는 본인 환경에 맞게)
   sha256sum blender-5.3.1-linux-x64.tar.xz
   grep blender-5.3.1-linux-x64.tar.xz blender-5.3.1.sha256
   ```

   두 출력의 해시 문자열이 일치하면 검증 완료입니다. 하나라도 다르면 그 파일은 버리고 다시 받으세요. **검증 없이 미러 파일을 실행하지 마세요.**

### 3단계. 압축 풀기 (시스템 설치 없이)

저희는 시스템에 설치하지 않고, 작업 폴더에 압축만 풀어서 씁니다. 먼저 다운로드한 파일이 있는 폴더로 이동한 뒤 푸세요.

```bash
cd ~/Downloads   # tarball을 받은 폴더 (경로는 본인 환경에 맞게)
mkdir -p ~/tools/blender
tar -xf blender-5.3.1-linux-x64.tar.xz -C ~/tools/blender/
```

풀고 나면 실행 파일은 `~/tools/blender/blender-5.3.1-linux-x64/blender` 입니다. (폴더 경로는 본인 환경에 맞게 바꿔도 됩니다. 단, 아래 래퍼 스크립트의 경로도 같이 바꿔야 합니다.)

### 4단계. 첫 실행에서 막힌 함정 — libEGL.so.1 없음 (실제로 겪음)

저희 환경에서 그냥 실행하면 이 에러가 났습니다.

```
Couldn't open libEGL.so.1
```

시스템에 libEGL이 없어서 EEVEE도 Workbench도 둘 다 렌더가 실패했어요. 해결 방법은 두 가지입니다.

**방법 A. 시스템 패키지 설치 (일반적인 Linux 데스크톱이라면 이쪽)**
Ubuntu 기준으로 `libegl1` 패키지를 설치하면 됩니다. 저희는 시스템 설치를 하지 않는 환경이라 이 방법을 쓰지 않았고, 그래서 아래 방법 B를 썼습니다. (방법 A 자체는 저희가 직접 검증한 게 아니니, 본인 배포판 패키지 이름을 확인하세요.)

**방법 B. 패키지를 설치하지 않고 풀어서 쓰기 (저희가 실제로 한 방법)**

1. Ubuntu 패키지 `libegl1`, `libegl-mesa0` 의 .deb 파일을 받습니다. 저희는 archive.ubuntu.com에서 직접 내려받았습니다. (저희가 받은 파일은 `libegl1_1.7.0-1build1_amd64.deb`, `libegl-mesa0_25.2.8-0ubuntu0.24.04.5_amd64.deb` — Ubuntu 24.04 기준이라, 본인 Ubuntu 버전에 맞는 파일을 받아야 합니다.) Ubuntu가 설치된 컴퓨터라면 아래 명령으로도 받을 수 있지만, 이 방법은 저희가 직접 검증 못했습니다.

   ```bash
   apt download libegl1 libegl-mesa0   # 검증 못함 — 저희는 archive.ubuntu.com에서 직접 받음
   mkdir -p ~/tools/blender/egl-libs
   mv libegl1_*.deb libegl-mesa0_*.deb ~/tools/blender/egl-libs/
   ```

   `apt download`는 현재 폴더에 .deb를 내려받으니, 위처럼 `egl-libs/` 폴더로 옮겨두세요. archive.ubuntu.com에서 직접 받은 경우에도 .deb 두 개를 같은 폴더에 넣어두면 됩니다.

2. .deb 두 개를 `~/tools/blender/egl-libs/` 폴더에 두고, 설치하지 않고 압축만 풉니다. 풀린 결과는 `egl-libs/extracted/` 아래에 들어갑니다. (.deb 원본은 `egl-libs/`, 풀린 라이브러리는 `egl-libs/extracted/usr/lib/...` — 아래 래퍼가 가리키는 경로가 이 `extracted` 쪽입니다.)

   ```bash
   mkdir -p ~/tools/blender/egl-libs/extracted
   # 받은 .deb 두 개를 ~/tools/blender/egl-libs/ 에 넣어둔 상태에서:
   dpkg-deb -x ~/tools/blender/egl-libs/libegl1_*.deb ~/tools/blender/egl-libs/extracted
   dpkg-deb -x ~/tools/blender/egl-libs/libegl-mesa0_*.deb ~/tools/blender/egl-libs/extracted
   ls ~/tools/blender/egl-libs/extracted/usr/lib/x86_64-linux-gnu/libEGL.so.1
   ```

   마지막 `ls`에서 파일 경로가 출력되면 제대로 풀린 겁니다. "No such file"이 나오면 .deb 위치나 파일명을 확인하세요.

3. 래퍼 스크립트를 만들어 저장합니다. 아래 블록을 통째로 복붙하면 `~/tools/blender/blender-headless.sh` 파일이 만들어지고 실행 권한까지 붙습니다.

```bash
cat > ~/tools/blender/blender-headless.sh <<'EOF'
#!/bin/bash
export LD_LIBRARY_PATH="$HOME/tools/blender/egl-libs/extracted/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export __EGL_VENDOR_LIBRARY_FILENAMES="$HOME/tools/blender/egl-libs/extracted/usr/share/glvnd/egl_vendor.d/50_mesa.json"
export LIBGL_ALWAYS_SOFTWARE=1
exec "$HOME/tools/blender/blender-5.3.1-linux-x64/blender" "$@"
EOF
chmod +x ~/tools/blender/blender-headless.sh
```

   핵심은 `LD_LIBRARY_PATH`로 풀어둔 라이브러리 위치(`egl-libs/extracted/...`)를 알려주는 것과, `LIBGL_ALWAYS_SOFTWARE=1`로 소프트웨어 렌더(Mesa llvmpipe)를 강제하는 것입니다. Blender를 다른 폴더에 풀었다면 마지막 줄 경로를 그에 맞게 고치세요.

4. 이후로는 Blender를 직접 실행하지 않고 래퍼로 실행합니다.

   ```bash
   ~/tools/blender/blender-headless.sh -b --factory-startup -P smoke.py   # smoke.py는 아래 '설치 확인'의 테스트 스크립트
   ```

   (`-b`는 화면 없이 렌더만 하는 헤드리스 모드입니다. GUI로 쓰는 분은 이 단계가 필요 없을 수 있어요.)

로그에 `EGL_BAD_MATCH` 경고나 Vulkan 초기화 경고가 떠도 렌더 자체는 성공했습니다. 경고만 보고 실패로 판단하지 마세요.

## 설치 확인 (성공하면 뭐가 보이는지)

저희가 실제로 돌린 스모크 테스트 스크립트 전문입니다. 아래 코드를 `smoke.py`로 저장하세요. (저희 원본은 출력 폴더가 작업 폴더였는데, 여기서는 `~/blender-smoke`로 바꿔뒀습니다. 그 외 내용은 동일합니다.)

```python
import bpy, math, os, sys, time
from mathutils import Vector

argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
mode = argv[0] if argv else "still"          # still | turntable
engine_req = argv[1] if len(argv) > 1 else "EEVEE"
out_dir = os.path.expanduser("~/blender-smoke")
os.makedirs(out_dir, exist_ok=True)

# clean scene
bpy.ops.object.select_all(action="SELECT")
bpy.ops.object.delete()

# cube with bevel + orange material
bpy.ops.mesh.primitive_cube_add(size=2, location=(0, 0, 1))
cube = bpy.context.active_object
bev = cube.modifiers.new("bev", "BEVEL"); bev.width = 0.08; bev.segments = 3
mat = bpy.data.materials.new("orange"); mat.use_nodes = True
bsdf = mat.node_tree.nodes["Principled BSDF"]
bsdf.inputs["Base Color"].default_value = (1.0, 0.45, 0.1, 1)
bsdf.inputs["Roughness"].default_value = 0.35
mat.diffuse_color=(1.0,0.45,0.1,1)
cube.data.materials.append(mat)

# ground
bpy.ops.mesh.primitive_plane_add(size=14, location=(0, 0, 0))
ground = bpy.context.active_object
gmat = bpy.data.materials.new("ground"); gmat.use_nodes = True
gmat.node_tree.nodes["Principled BSDF"].inputs["Base Color"].default_value = (0.16, 0.18, 0.22, 1)
gmat.diffuse_color=(0.16,0.18,0.22,1)
ground.data.materials.append(gmat)

# sun
bpy.ops.object.light_add(type="SUN", location=(4, -3, 6))
sun = bpy.context.active_object
sun.data.energy = 4
sun.rotation_euler = (math.radians(50), math.radians(10), math.radians(35))

# camera on orbit rig
bpy.ops.object.empty_add(location=(0, 0, 1))
rig = bpy.context.active_object
bpy.ops.object.camera_add(location=(4.6, -4.6, 3.4))
cam = bpy.context.active_object
direction = Vector((0, 0, 1)) - cam.location
cam.rotation_euler = direction.to_track_quat("-Z", "Y").to_euler()
cam.parent = rig
bpy.context.scene.camera = cam

# world background
world = bpy.data.worlds.new("W"); bpy.context.scene.world = world
world.use_nodes = True
world.node_tree.nodes["Background"].inputs[0].default_value = (0.05, 0.07, 0.11, 1)
world.node_tree.nodes["Background"].inputs[1].default_value = 0.6

scene = bpy.context.scene
engines = {"EEVEE": "BLENDER_EEVEE", "WORKBENCH": "BLENDER_WORKBENCH", "CYCLES": "CYCLES"}
try:
    scene.render.engine = engines[engine_req]
except Exception as e:
    print(f"ENGINE_SET_FAIL {engine_req}: {e}")
    scene.render.engine = "BLENDER_WORKBENCH"
if scene.render.engine == "BLENDER_WORKBENCH":
    sh = scene.display.shading
    sh.light = "STUDIO"
    sh.color_type = "MATERIAL"
    sh.show_cavity = True
    scene.display.render_aa = "FXAA"
print(f"ENGINE_USED {scene.render.engine}")
scene.render.image_settings.file_format = "PNG"

if mode == "still":
    scene.render.resolution_x = 512
    scene.render.resolution_y = 512
    scene.render.filepath = os.path.join(out_dir, "cube-still.png")
    t0 = time.time()
    bpy.ops.render.render(write_still=True)
    print(f"RENDER_TIME still {time.time()-t0:.2f}s")
else:
    scene.render.resolution_x = 540
    scene.render.resolution_y = 960
    scene.frame_start = 1
    scene.frame_end = 24
    scene.render.fps = 24
    rig.rotation_euler = (0, 0, 0)
    rig.keyframe_insert("rotation_euler", frame=1)
    rig.rotation_euler = (0, 0, math.radians(360 * 23 / 24))
    rig.keyframe_insert("rotation_euler", frame=24)
    frames_dir = os.path.join(out_dir, "frames")
    os.makedirs(frames_dir, exist_ok=True)
    scene.render.filepath = os.path.join(frames_dir, "frame_")
    t0 = time.time()
    bpy.ops.render.render(animation=True)
    dt = time.time() - t0
    print(f"RENDER_TIME turntable24 {dt:.2f}s per_frame {dt/24:.2f}s")
```

실행 (smoke.py를 저장한 폴더에서):

```bash
# 1) 가벼운 확인: Workbench 스틸 한 장 (저희 실측 2.34초)
~/tools/blender/blender-headless.sh -b --factory-startup -P smoke.py -- still WORKBENCH

# 2) 턴테이블 24프레임 (저희 실측 총 5.4~13.2초, 프레임당 0.23~0.55초)
~/tools/blender/blender-headless.sh -b --factory-startup -P smoke.py -- turntable WORKBENCH

# 3) EEVEE 스틸 한 장 (저희 실측 169.2초 — 오래 걸리니 각오하고)
~/tools/blender/blender-headless.sh -b --factory-startup -P smoke.py -- still EEVEE
```

성공하면 콘솔에 `ENGINE_USED BLENDER_WORKBENCH`와 `RENDER_TIME ...` 줄이 찍히고, `~/blender-smoke/cube-still.png`(주황 큐브 이미지)나 `~/blender-smoke/frames/frame_0001.png` ~ `frame_0024.png`가 생깁니다.

PNG 프레임들을 영상으로 합칠 때는 FFmpeg를 썼습니다. (`-stream_loop 2`는 24프레임을 총 3번 반복해 3초 영상으로 만드는 옵션입니다. 한 바퀴만 필요하면 이 옵션을 빼세요.)

```bash
ffmpeg -y -stream_loop 2 -framerate 24 -i ~/blender-smoke/frames/frame_%04d.png -c:v libx264 -crf 18 -pix_fmt yuv420p ~/blender-smoke/cube-turntable.mp4
```

## 실측 숫자 (GPU 없음, 소프트웨어 렌더)

| 작업 | 실측 |
|---|---|
| Workbench 턴테이블 540×960 | 프레임당 0.23~0.55초 (24프레임 한 바퀴 5~13초) |
| Workbench 스틸 512×512 | 2.34초 |
| EEVEE 스틸 512×512 한 장 | **169.2초** (첫 프레임 셰이더 컴파일이 대부분) |
| Cycles (CPU) | 아직 안 재봄. 프레임당 분 단위 예상이라 함부로 안 돌립니다 |

## 막히는 지점과 주의

- **Workbench에서 전부 회색으로 나올 때:** 재질 색을 쓰려면 `scene.display.shading.color_type="MATERIAL"` 설정과 재질의 `diffuse_color` 지정이 필요합니다. 안 하면 전부 회색으로 렌더돼요. (위 smoke.py에는 이미 들어 있습니다.)
- **EEVEE는 첫 장이 특히 느립니다.** 셰이더 컴파일 때문입니다. "멈춘 것 같다"고 중간에 끄지 말고, 한 장 기준으로 3분 가까이 걸릴 수 있다고 보고 기다리세요. (저희 실측 169.2초)
- **엔진 이름 주의 (5.3 기준):** 스크립트에서 EEVEE 엔진 enum은 `BLENDER_EEVEE`입니다. 옛 이름인 `BLENDER_EEVEE_NEXT`가 아니에요.
- 모델링/리깅을 처음부터 배우는 건 오후 한나절 일이 아니라 몇 주짜리 학습입니다. 캐릭터가 필요하면 Mixamo 자동 리깅 + 기존 모션을 가져오는 쪽을 권합니다. (Mixamo 사용법 자체는 이 설명서 범위 밖이라 다루지 않았습니다.)

## 결론

미리보기·턴테이블·제품 360도 같은 건 Workbench로 충분합니다. 실사 렌더(EEVEE/Cycles)는 시간을 각오하고 돌리는 걸로 정했어요. 무겁다고 미뤘던 것치고는, 깔고 나니 쓸 만합니다.

다음 편도 DM 말고 다 알려줍니다. 팔로우해두면 됩니다.

