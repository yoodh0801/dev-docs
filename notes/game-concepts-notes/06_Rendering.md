[← 이전: 05. 게임 알고리즘 & 자료구조](./05_Algorithms_Data_Structures.md) | [라이브러리 홈](./README.md) | [다음: 07. 물리 & 충돌 →](./07_Physics_Collision.md)

---

# 06. 렌더링 (`Rendering`) — 8개 개념

> **분야 설명:** 3D·2D 장면을 화면의 픽셀로 바꾸는 과정

---

## 1. 렌더링 입문 (`Introduction to Rendering`)

### 벡터 그래픽과 래스터 그래픽 (`Vector vs Raster Graphics`)
- **난이도:** 입문 | **선수 개념:** 없음 (바로 시작 가능)
- **핵심 문제:** 32px 아이콘을 4K 화면에 띄울 때 작은 PNG 래스터 이미지는 원본에 없는 정보가 생기지 않아 계단이 보이거나(최근접) 뿌옇게 번진다(바이리니어). 반면 곡선 수식으로 저장한 벡터는 매번 목표 크기에 맞춰 다시 그리므로 항상 매끈하다.

#### 1) 래스터 vs 벡터의 저장과 크기
- **래스터 그래픽 (Raster / Bitmap):** 가로 $W \times$ 세로 $H$ 픽셀 격자에 칸마다 색 값을 숫자로 저장한다.
  - 흔한 **RGBA8** 형식은 R·G·B·알파(불투명도) 각 1바이트씩 픽셀당 4바이트를 사용한다.
  - 메모리 오프셋 공식: $\text{offset} = (y \times W + x) \times 4$
  - 예: $1920 \times 1080$ 화면 한 장 $= 1920 \times 1080 \times 4 = 8,294,400$ 바이트(약 7.9 MB). $256 \times 256$ RGBA8 텍스처 $= 262,144$ 바이트(256 KB).
- **벡터 그래픽 (Vector):** 픽셀이 아니라 **경로(Path)** — 이동(`M`), 직선(`L`), 베지어 곡선(`C`), 닫기(`Z`) 같은 명령과 좌표, 채우기·선 두께 스타일을 저장한다.
- **벡터의 래스터화 (모니터 출력 변환):** 모니터는 픽셀 격자이므로 벡터도 그릴 때 픽셀로 변환된다.
  1. **평탄화(Flattening):** 곡선 위의 점을 여러 개 계산해 짧은 직선 조각으로 근사한다.
  2. **픽셀 판정:** 픽셀 중심이 다각형 안에 있으면 칠한다(비스듬한 변은 계단이 된다).
  3. **커버리지(Coverage):** 픽셀 안에 샘플을 여러 개 두고 덮인 비율만큼 칠하면 경계가 부드러워진다.
- **채우기 규칙 (Winding Number / 감김수):** 점 $P$에서 오른쪽으로 수평 반직선을 쏘아 경로의 변과 만날 때, 변이 아래로 지나가면 $+1$, 위로 지나가면 $-1$을 더해 **감김수**를 계산한다.
  - **Nonzero:** 감김수 $\neq 0$이면 안쪽(경로 방향이 중요. 도넛 모양처럼 구멍을 뚫으려면 안쪽 윤곽을 바깥과 반대 방향으로 그려 감김수가 $0$이 되게 해야 한다).
  - **Even-odd:** 교차 횟수가 홀수면 안쪽(방향 무시).

#### 2) 비교 및 하이브리드(SDF)
| 구분 | 래스터 (Raster) | 벡터 (Vector) |
|---|---|---|
| **저장 방식** | 픽셀마다 색 | 경로 명령 + 좌표 + 스타일 |
| **크기 비례** | 해상도(가로 $\times$ 세로)에 비례 | 복잡도(점·곡선 개수)에 비례 |
| **확대 시** | 계단·번짐 발생 | 다시 계산 $\to$ 항상 선명 |
| **그리기 비용** | 복사·샘플링만 하면 끝 | 매번 래스터화 계산 필요 |
| **잘 맞는 것** | 사진, 질감, 페인팅 | 아이콘, 글꼴, 로고, 도형 |
| **게임 속 예** | 텍스처, 스프라이트, 프레임 버퍼 | 글꼴 윤곽, UI 아이콘, 3D 메시의 정점 |

- **SDF (Signed Distance Field):** 픽셀에 색 대신 **가장 가까운 윤곽선까지의 거리**(안쪽 음수, 바깥 양수)를 저장하는 하이브리드 기법. 확대할 때 거리 값을 보간한 뒤 $0$을 기준으로 자르면 작은 텍스처로도 날카로운 경계를 얻고 외곽선·글로우 효과도 구현하기 쉽다(Unity TextMeshPro 등). 단, 원본 해상도가 너무 작으면 날카로운 모서리가 둥글게 뭉개지는 한계가 있다.

#### 3) 코드 예제 (3차 베지어 평탄화 & 감김수 채우기)
```csharp
static Vector2 Bezier(Vector2 p0, Vector2 p1, Vector2 p2,
                      Vector2 p3, float t)
{
    float u = 1 - t;                 // 3차 베지어 위의 점
    return u*u*u*p0 + 3*u*u*t*p1 + 3*u*t*t*p2 + t*t*t*p3;
}

static int Winding(List<Vector2> poly, Vector2 p)
{
    int w = 0;
    for (int i = 0; i < poly.Count; i++)
    {
        Vector2 a = poly[i], b = poly[(i + 1) % poly.Count];
        if ((a.Y <= p.Y) == (b.Y <= p.Y)) continue; // 수평선과 안 만남
        float x = a.X + (p.Y - a.Y) / (b.Y - a.Y) * (b.X - a.X);
        if (x > p.X) w += b.Y > a.Y ? 1 : -1;     // P보다 오른쪽만 계산
    }
    return w;
}

static bool Covers(List<Vector2> poly, int x, int y, bool evenOdd)
{
    int w = Winding(poly, new Vector2(x + 0.5f, y + 0.5f)); // 픽셀 중심
    return evenOdd ? (w & 1) != 0 : w != 0;
}
```

#### 4) 흔한 함정 (주의)
- **비정수 배율 픽셀 아트:** $2.5\times$ 같은 비정수 배율은 원본 픽셀 하나가 화면 픽셀 2칸이 되기도, 3칸이 되기도 해 픽셀 폭이 들쭉날쭉해진다. 픽셀 아트는 **정수 배율 + 남는 영역 여백**(예: Unity Pixel Perfect Camera)을 사용한다.
- **필터 설정 실수:** 픽셀 아트에 바이리니어 필터를 쓰면 뿌옇게 번지므로 텍스처 필터 모드를 **Point(최근접)**로 둔다.
- **벡터의 매 프레임 재래스터화:** 글꼴·벡터 UI를 매 프레임 다시 래스터화하면 비용이 크므로, 한 번 래스터화해 텍스처(아틀라스)에 캐시해 재사용한다.

#### 5) 정리
- **한 줄 요약:** *"래스터는 결과를, 벡터는 그리는 방법을 저장한다 — 그리고 화면에 닿는 순간 모두 픽셀이 된다."*

---

### 콘솔 창에 픽셀 그리기 (`Drawing Pixels in the Console`)
- **난이도:** 입문 | **선수 개념:** 벡터 그래픽과 래스터 그래픽, 추상 클래스
- **핵심 원리:** 글자만 출력되는 콘솔 창(.NET 9 콘솔 앱 기준)을 픽셀 화면으로 바꾸어 래스터(문자열 지도 픽셀 아트)와 벡터(원 수식 래스터화)를 직접 그린다.

#### 1) 콘솔 격자와 픽셀 버퍼
- **콘솔 칸 비율 문제:** 콘솔 칸 하나는 가로:세로가 약 1:2인 세로로 긴 직사각형이다. 칸 하나를 픽셀 하나로 쓰면 원이 세로로 늘어나므로, **공백 두 칸(`"  "`)에 배경색을 칠해 정사각형 픽셀 하나**로 취급한다(`Console.SetCursorPosition(x * 2, y)`).
- **16색 팔레트:** `ConsoleColor`는 0~15 번호에 색 이름을 붙인 팔레트 열거형이다.
- **픽셀 버퍼 (`PixelBuffer`):** 콘솔에 즉시 찍으면 그리는 과정이 노출되고 겹친 칸을 다시 칠하게 된다. 2차원 배열 `ConsoleColor[height, width]` (`[y, x]` 행 우선)에 모두 그린 뒤 `Present()`로 한 번에 출력한다.
- **래스터 vs 벡터 확대:** `RasterImage`는 저장된 문자열 지도의 칸을 `scale`배로 키워 계단 크기도 같이 커지지만, `Circle`은 반지름을 키워 픽셀 중심 $(px + 0.5, py + 0.5)$에서 원 중심까지 거리 $\sqrt{dx^2 + dy^2} \le r$을 다시 판정해 더 둥글어진다.

#### 2) 코드 예제 (픽셀 버퍼 · 래스터 · 벡터 원 · 통합 렌더러)
```csharp
class PixelBuffer(int width, int height)
{
    // 2차원 배열 [y, x] — 처음엔 모두 0 = Black
    readonly ConsoleColor[,] _pixels = new ConsoleColor[height, width];
    public int Width => _pixels.GetLength(1);    // 열 수 (가로)
    public int Height => _pixels.GetLength(0);   // 행 수 (세로)

    public void Set(int x, int y, ConsoleColor color)
    {
        if (x < 0 || x >= Width || y < 0 || y >= Height) return;
        _pixels[y, x] = color;                   // 행(y)이 먼저
    }

    public void Present()
    {
        for (int y = 0; y < Height; y++)
        {
            for (int x = 0; x < Width; x++)
            {
                Console.BackgroundColor = _pixels[y, x];
                Console.Write("  ");             // 칸 두 개 = 픽셀 하나
            }
            Console.ResetColor();                // 줄 끝으로 색이 번지지 않게
            Console.WriteLine();
        }
    }
}

interface IDrawable { void Draw(PixelBuffer buffer); }

abstract class Shape(int x, int y) : IDrawable
{
    public int X { get; } = x;
    public int Y { get; } = y;
    public abstract void Draw(PixelBuffer buffer);
}

class RasterImage(int x, int y, string[] rows, int scale = 1) : Shape(x, y)
{
    public override void Draw(PixelBuffer buffer)
    {
        for (int row = 0; row < rows.Length; row++)
            for (int col = 0; col < rows[row].Length; col++)
            {
                char c = rows[row][col];
                if (c == '.') continue;          // '.'은 투명
                for (int sy = 0; sy < scale; sy++)
                    for (int sx = 0; sx < scale; sx++)
                        buffer.Set(X + col * scale + sx,
                                   Y + row * scale + sy, ColorOf(c));
            }
    }
    static ConsoleColor ColorOf(char c) => c switch
    {
        'R' => ConsoleColor.Red,
        'W' => ConsoleColor.White,
        _ => ConsoleColor.Magenta,
    };
}

class Circle(int x, int y, double radius, ConsoleColor color) : Shape(x, y)
{
    public override void Draw(PixelBuffer buffer)
    {
        int r = (int)Math.Ceiling(radius);       // 원을 감싸는 사각형만 순회
        for (int py = Y - r; py <= Y + r; py++)
            for (int px = X - r; px <= X + r; px++)
            {
                double dx = px + 0.5 - X;
                double dy = py + 0.5 - Y;
                if (Math.Sqrt(dx * dx + dy * dy) <= radius)
                    buffer.Set(px, py, color);
            }
    }
}
```

#### 3) 흔한 함정 (주의)
- **칸 하나를 픽셀 하나로 사용:** 세로로 긴 타원이 되므로 반드시 공백 두 칸을 픽셀 하나로 쓴다.
- **`[x, y]`와 `[y, x]` 혼동:** `new ConsoleColor[높이, 너비]`로 선언하고 `[y, x]`로 읽고 써야 대각선 뒤집힘이나 범위 예외를 피한다.
- **경계 검사 누락:** 원이 화면 가장자리에 걸칠 때 `Set` 내부에서 범위 밖 좌표를 버리지 않으면 `IndexOutOfRangeException`이 발생한다.
- **줄 바꿈 전 `ResetColor()` 누락:** 배경색이 남은 채 줄을 바꾸면 새 줄이 그 색으로 채워질 수 있다.
- **`'█'` 같은 블록 문자 사용:** 한국어 Windows 인코딩·글꼴에 따라 물음표나 폭 불일치가 생길 수 있어, 배경색을 칠한 공백 두 칸이 가장 안전하다.

#### 4) 정리
- **한 줄 요약:** *"래스터는 칸을 옮겨 적고, 벡터는 칸마다 수식에 묻는다. 콘솔에서는 공백 두 칸이 그 칸이다."*

---

## 2. 파이프라인 기초 (`Pipeline Basics`)

### 렌더링 파이프라인 (`Rendering Pipeline`)
- **난이도:** 입문 | **선수 개념:** 없음 (바로 시작 가능)
- **핵심 문제:** 수십만~수백만 개의 삼각형·정점 목록을 60fps(한 프레임 16.67ms) 안에 1920×1080(2,073,600 픽셀) 색 배열로 바꾸어야 한다. 정점끼리, 픽셀끼리는 서로 독립이므로 GPU는 공장 조립 라인처럼 단계를 나누어 수천 개를 병렬 처리한다.

#### 1) 파이프라인 전체 단계
0. **애플리케이션 (CPU):** 무엇을 어떤 재질·상수(행렬·조명)로 그릴지 **드로우 콜(Draw Call)**을 보낸다.
1. **정점 셰이더 (프로그래머블):** 정점마다 한 번 실행되며 로컬 $\to$ 월드 $\to$ 뷰 $\to$ **클립 공간** 위치까지 행렬 곱을 계산한다. (이후 $\div w$ 원근 나눗셈과 화면 픽셀 변환은 하드웨어가 처리한다.)
2. **도형 조립 & 클리핑 & 뒷면 컬링 (고정 기능 / 설정 가능):**
   - 인덱스를 셋씩 묶어 삼각형을 조립한다.
   - **클리핑(Clipping):** 시야 밖(주로 카메라 뒤·근평면)으로 걸친 삼각형을 잘라 보이는 부분만 남긴다(측면은 가드 밴드로 처리).
   - **뒷면 컬링(Back-face Culling):** 화면에서 본 꼭짓점 순서로 앞/뒷면을 판정해 가려지는 뒷면 삼각형을 버린다(OpenGL 기본 반시계 앞면, Direct3D·Unity 시계 방향 앞면).
3. **래스터화 (고정 기능):** 남은 삼각형이 덮는 픽셀마다 정점 속성을 보간해 프래그먼트를 생성한다.
4. **프래그먼트 셰이더 (프로그래머블):** 프래그먼트마다 텍스처·조명·효과를 계산해 색을 정한다(보통 가장 비싼 단계).
5. **출력 병합 (Output Merger, 설정 가능):** 깊이·스텐실 테스트를 통과한 프래그먼트만 쓰며, 블렌딩이 켜져 있으면 기존 프레임버퍼 색과 섞는다(깊이 함수·블렌드 모드·쓰기 마스크 설정).

#### 2) 병목의 두 축 & CPU-GPU 병렬 실행
- **정점 수 vs 프래그먼트 수:** 정점 셰이더 호출 수는 **메시 정밀도**에, 프래그먼트 셰이더 호출 수는 **화면 해상도와 점유율**에 비례한다. 1080p에서 4K로 해상도를 올려도 정점 셰이더 호출 수는 변하지 않지만 프래그먼트 호출은 4배가 된다.
- **CPU와 GPU 병렬 실행:** CPU가 프레임 $N+1$의 드로우 콜 상태를 검증하고 명령을 기록하는 동안 GPU는 프레임 $N$을 그린다. 따라서 전체 프레임 시간은 **둘 중 더 느린 쪽**이 결정한다(예: CPU 8ms, GPU 14ms일 때 CPU를 5ms로 줄여도 프레임 시간은 여전히 14ms).

#### 3) 코드 예제 (드로우 콜 하나의 개념 모델)
```csharp
static void DrawCall(Mesh mesh, Uniforms u, FrameBuffer fb)
{
    // ① 정점 셰이더: 정점마다 한 번 → 클립 공간 위치
    var clip = Array.ConvertAll(mesh.Vertices, v => VertexShader(v, u));
    // ② 인덱스 3개씩 삼각형 조립 + 시야 밖은 잘라 낸다
    foreach (var tri in AssembleAndClip(clip, mesh.Indices))
    {
        // ③ ÷w + 뷰포트 변환 → 화면 좌표, 뒷면 컬링
        var s = ToScreen(tri, fb.Width, fb.Height);
        if (IsBackFacing(s)) continue;
        // ④ 래스터화: 덮인 픽셀마다 보간된 프래그먼트
        foreach (var frag in Rasterize(s))
        {
            // ⑤ 프래그먼트 셰이더: 색 계산
            Vector4 color = FragmentShader(frag.Attrs, u);
            // ⑥ 출력 병합: 깊이 테스트 → 블렌딩 → 쓰기
            int i = frag.Y * fb.Width + frag.X;
            if (frag.Z >= fb.Depth[i]) continue;
            fb.Depth[i] = frag.Z;
            fb.Color[i] = Blend(color, fb.Color[i]);
        }
    }
}
```

#### 4) 정리
- **한 줄 요약:** *"정점을 옮기고, 삼각형을 자르고, 픽셀로 쪼개고, 색칠하고, 가려진 것은 버린다."*

---

### 래스터화 (`Rasterization`)
- **난이도:** 입문 | **선수 개념:** 렌더링 파이프라인
- **핵심 질문:** 정점 셰이더를 지난 삼각형(세 좌표)이 **화면의 어떤 픽셀들을 덮는가?** 덮인 픽셀 하나하나를 **프래그먼트(Fragment)**로 만든다.

#### 1) 핵심 판정과 보간 원리
- **픽셀 중심 샘플링:** 계산을 단순화하기 위해 각 픽셀의 중심 $(x + 0.5, y + 0.5)$ 한 점이 삼각형 안에 있는지 판정한다.
- **엣지 함수 (Edge Function):** 변 $a \to b$와 점 $p$의 2D 외적으로 점이 변의 왼쪽인지 오른쪽인지 부호를 구한다.
  $$E(p) = (b - a) \times (p - a) = (b_x - a_x)(p_y - a_y) - (b_y - a_y)(p_x - a_x)$$
  - 세 변 $E_0, E_1, E_2$의 부호가 모두 같으면(양수 넓이 기준 모두 $\ge 0$) 점은 삼각형 내부다. 곱셈과 뺄셈뿐이라 하드웨어 구현에 매우 유리하다.
- **무게중심 좌표 (Barycentric Coordinates)와 보간:** 각 엣지 함수 값을 삼각형 전체 넓이로 나누면 세 꼭짓점 가중치 $w_0, w_1, w_2$가 된다($w_0 + w_1 + w_2 = 1$).
  $$\text{color} = w_0 \cdot c_0 + w_1 \cdot c_1 + w_2 \cdot c_2$$
  색, UV, 법선 같은 정점 속성을 픽셀마다 부드럽게 보간한다.
- **바운딩 박스 순회:** 화면 전체가 아니라 삼각형을 감싸는 최소 사각형 `[minX, maxX) × [minY, maxY)`만 순회한다.

#### 2) 경계 규칙과 계단 현상
- **Top-Left 규칙:** 공유 변 위에 픽셀 중심이 정확히 떨어질 때, 단순 $E \ge 0$은 두 번 그려져(반투명 시 진해짐) 문제고, $E > 0$은 틈(크랙)이 생긴다. 위쪽(수평이고 위쪽) 또는 왼쪽(위에서 아래로 내려가는) 변에 걸친 경우에만 그려 정확히 한 번만 그리도록 보장한다.
- **멀티샘플링 (MSAA):** 샘플 하나만 보면 비스듬한 변에 계단 현상(에일리어싱)이 생긴다. 픽셀 안에 샘플을 여러 개(4×, 16× 등) 두고 덮인 비율만큼 색을 섞으면 경계가 부드러워진다.

#### 3) 코드 예제 (바운딩 박스 순회 래스터화)
```csharp
static void Rasterize(Vector2 a, Vector2 b, Vector2 c,
                      Action<int, int, Vector3> shade)
{
    float area = Edge(a, b, c);
    if (area == 0) return;               // 넓이 0: 그릴 것이 없다
    // 1) 삼각형을 감싸는 사각형만 본다
    Vector2 lo = Vector2.Min(a, Vector2.Min(b, c));
    Vector2 hi = Vector2.Max(a, Vector2.Max(b, c));
    int minX = (int)MathF.Floor(lo.X), maxX = (int)MathF.Ceiling(hi.X);
    int minY = (int)MathF.Floor(lo.Y), maxY = (int)MathF.Ceiling(hi.Y);

    for (int y = minY; y < maxY; y++)
    {
        for (int x = minX; x < maxX; x++)
        {
            var p = new Vector2(x + 0.5f, y + 0.5f);   // 2) 픽셀 중심
            float w0 = Edge(b, c, p) / area;
            float w1 = Edge(c, a, p) / area;
            float w2 = Edge(a, b, p) / area;
            if (w0 >= 0 && w1 >= 0 && w2 >= 0)
                shade(x, y, new Vector3(w0, w1, w2));  // 3) 프래그먼트 생성
        }
    }
}
```

#### 4) 정리
- **한 줄 요약:** *"픽셀 중심마다 세 변의 어느 쪽인지 묻고, 모두 안쪽이면 칠한다."*

---

### 깊이 버퍼 (`Depth Buffer (Z-Buffer)`)
- **난이도:** 입문 | **선수 개념:** 래스터화
- **핵심 문제:** 게임은 재질·셰이더별로 묶어 그리기 때문에 거리 순서대로 그리지 않는다. 먼 물체부터 그리는 **화가 알고리즘(Painter's Algorithm)**은 물체 단위로 정렬하므로 **순환 겹침**이나 **서로 관통**하는 경우 올바른 순서가 존재하지 않는다.

#### 1) 깊이 테스트와 깊이 값($1/z$) 분포
- **핵심 아이디어:** 색 버퍼와 같은 크기의 깊이 버퍼를 두고 매 프레임 시작 시 가장 먼 값 `1.0`으로 초기화한다. 프래그먼트마다 비교해 `z < depth[x, y]`일 때만 깊이와 색을 덮어쓴다.
- **깊이 값의 비선형성:** 원근 투영 후 $z/w$ 나눗셈을 거치면 깊이 값 $d$는 거리가 아니라 $1/z$ 꼴이 된다($n$: 근평면, $f$: 원평면).
  $$d = \frac{f}{f - n} \cdot \left(1 - \frac{n}{z}\right) \in [0, 1]$$
  - OpenGL은 NDC $z \in [-1, 1]$이므로 $d = (z_{\text{ndc}} + 1) / 2$, D3D·Vulkan·Metal은 $z \in [0, 1] = d$.
- **정밀도 쏠림:** $d = 0.5$가 되는 거리는 $z = \frac{2nf}{f + n}$로, 깊이 범위의 절반이 근평면에서 $2n$ 거리 안에 다 쓰인다. 깊이 간격 $\Delta z \approx z^2 \cdot \frac{f - n}{f \cdot n} \cdot \Delta d$이므로 **정밀도는 $n$에 비례하고 $f$에는 거의 무관**하다.
- **Z-파이팅 (Z-Fighting):** 먼 곳에서 두 표면의 깊이 차가 깊이 버퍼 한 칸($\Delta z$)보다 작아지면 반올림 오차로 픽셀마다 이기는 면이 바뀌어 무늬가 지글거린다.

#### 2) 코드 예제 (깊이 초기화 · 테스트 · 상태 비교)
```csharp
// 프레임 시작: 가장 먼 값으로 지운다
void Clear()
{
    Array.Fill(_depth, 1.0f);
    Array.Fill(_color, ClearColor);
}

void WriteFragment(int x, int y, float z, uint rgba)
{
    int i = y * Width + x;
    if (!(z < _depth[i])) return;  // 깊이 테스트(Less) 실패
    _depth[i] = z;                 // 깊이 쓰기
    _color[i] = rgba;              // 색 쓰기
}

// 래스터화 루프 안: 화면 공간에서 z는 선형 보간해도 정확함
float z = w0 * a.Z + w1 * b.Z + w2 * c.Z;
WriteFragment(x, y, z, Shade(w0, w1, w2));

// GPU에서는 비교 방식을 상태로 선택
bool pass = depthFunc switch
{
    DepthFunc.Less    => z < stored,   // 기본값
    DepthFunc.Greater => z > stored,   // Reversed-Z
    DepthFunc.Always  => true,         // 테스트 끄기
    _                 => z <= stored,  // LessEqual
};
```

#### 3) 흔한 함정과 해결
- **근평면(`Near`)을 너무 가깝게 설정:** `near`를 `0.1`에서 `0.001`로 줄이면 모든 거리에서 깊이 간격이 100배 넓어져 Z-파이팅이 심해진다. 허용되는 한 멀리 둔다(Unity 기본 `0.3`).
- **겹친 면과 데칼:** 같은 평면에 붙인 데칼·그림자는 메시를 띄우기보다 **깊이 바이어스(Polygon Offset)**로 깊이만 살짝 당긴다.
- **반투명 물체:** 반투명 면이 깊이를 쓰면 뒤 물체가 사라진다. 불투명(대략 앞$\to$뒤 순서가 Early-Z에 유리)을 먼저 그린 뒤, 반투명은 **깊이 쓰기(`ZWrite`)를 끄고 뒤$\to$앞 정렬**로 그린다.
- **Early-Z 비활성화:** 셰이더가 깊이를 직접 덮어쓰거나 `discard`를 쓰면 프래그먼트 셰이더 전 깊이 테스트 최적화가 꺼질 수 있다.
- **Reversed-Z 해결법:** 근평면을 `1`, 원평면을 `0`으로 뒤집고 32비트 float 깊이(`Greater`)를 쓰면, $0$ 근처에 몰리는 부동소수점 정밀도가 $1/z$ 쏠림을 상쇄해 거리 전체에서 정밀도가 고르게 된다(Unity, Unreal 최신 엔진 기본).

#### 4) 정리
- **한 줄 요약:** *"픽셀마다 가장 가까운 깊이를 적어 두고, 더 가까운 것만 덮어쓴다."*

---

## 3. 2D 렌더링 (`2D Rendering`)

### 스프라이트와 텍스처 아틀라스 (`Sprites & Texture Atlases`)
- **난이도:** 입문 | **선수 개념:** 없음 (함께 보면 좋은: 벡터 그래픽과 래스터 그래픽)

#### 1) 스프라이트, UV, 피벗
- **스프라이트 (Sprite):** 투명 픽셀($\alpha = 0$)로 모양을 만드는 2D 사각형 그림(예전에는 컬러 키 사용, $0 < \alpha < 1$은 알파 블렌딩).
- **소스 사각형과 UV:** 큰 텍스처에서 잘라 낼 영역 $(x, y, w, h)$를 텍스처 크기로 나눈 비율 좌표($0 \sim 1$)로 변환해 GPU에 넘긴다. 해상도를 2배로 올려도 UV 비율은 변하지 않는다.
  $$u = \frac{x}{\text{텍스처 너비}}, \quad v = \frac{y}{\text{텍스처 높이}}$$
- **피벗 (Pivot):** 오브젝트 위치 $P$에 맞출 그림 속 기준점. 회전과 좌우 뒤집기(`scale x = -1`)가 피벗을 중심으로 일어난다. 왼쪽 위 `(0, 0)`이면 뒤집을 때 캐릭터가 옆으로 순간 이동하고, 발밑 `(0.5, 1)`이면 제자리에서 돌아선다.

#### 2) 드로우 콜 배칭 · 아틀라스 패킹 · 블리딩
- **왜 아틀라스로 모으나:** CPU가 GPU에 보내는 **드로우 콜(Draw Call)**은 텍스처가 바뀔 때마다 끊긴다. 2D는 겹침 순서를 맞추기 위해 뒤에서 앞으로 그려야 하므로 텍스처별로 마음대로 재정렬할 수 없다. 여러 그림을 한 장의 **텍스처 아틀라스(Atlas)**에 모으면 그리는 순서를 지키면서도 한 번의 드로우 콜로 묶어(배칭) 그릴 수 있다.
- **패킹 (Packing):** 크기가 다른 그림은 **높이순 선반(Shelf) 패킹**으로 빈 공간을 줄여 배치하고, 이름 $\to$ 소스 사각형 메타데이터를 함께 생성한다.
- **패딩(Padding)과 블리딩(Bleeding):** 확대·축소나 소수점 위치에서 쌍선형 필터링(Bilinear)을 쓰면 가장자리 바깥 텍셀까지 반 칸 섞여 이웃 그림 색이 줄처럼 번지는 **텍스처 블리딩**이 생긴다. 투명 패딩은 가장자리가 반투명해져 타일 틈이 비치므로, 아틀라스 각 그림 둘레에 **패딩을 두고 가장자리 색을 복제(Extrude)**한다.

#### 3) 코드 예제 (UV·피벗 계산 및 텍스처 배칭)
```csharp
using System.Numerics;

public readonly record struct SpriteRegion(int X, int Y, int Width, int Height);

public sealed class Sprite
{
    public Sprite(int texture, Vector2 texSize, SpriteRegion r, Vector2 pivot)
    {
        Texture = texture;
        Size = new Vector2(r.Width, r.Height);
        UvMin = new Vector2(r.X, r.Y) / texSize;   // float 나눗셈
        UvMax = UvMin + Size / texSize;
        Pivot = pivot;
    }
    public int Texture { get; }
    public Vector2 Size { get; }
    public Vector2 UvMin { get; }
    public Vector2 UvMax { get; }
    public Vector2 Pivot { get; }

    public Vector2 TopLeftAt(Vector2 position) => position - Pivot * Size;
}

public readonly record struct Quad(Vector2 Min, Vector2 Max, Vector2 UvMin, Vector2 UvMax);

public sealed class SpriteBatch
{
    private readonly List<Quad> _quads = new();
    private int _texture = -1;
    public int DrawCalls { get; private set; }

    public void Draw(Sprite sprite, Vector2 position)
    {
        if (sprite.Texture != _texture) Flush();   // 텍스처 바뀌면 끊기
        _texture = sprite.Texture;
        Vector2 min = sprite.TopLeftAt(position);
        _quads.Add(new Quad(min, min + sprite.Size, sprite.UvMin, sprite.UvMax));
    }

    public void Flush()
    {
        if (_quads.Count == 0) return;
        DrawCalls++;      // 모은 사각형을 한 번에 = 드로우 콜 1번
        _quads.Clear();
    }
}
```

#### 4) 흔한 함정 (주의)
- **정수 나눗셈 UV:** `r.X / texWidth`가 둘 다 `int`면 몫이 `0` 또는 `1`이 되어 스프라이트가 한 점이나 전체 텍스처로 그려진다.
- **UV 원점(상/하) 차이:** OpenGL 관례는 $v = 0$이 아래, Direct3D는 위다. 그림이 상하 반전되면 $1 - v$ 변환을 확인한다.
- **여백 잘라내기(Trim) 후 오프셋 누락:** 투명 여백을 잘라 내면 프레임마다 크기가 달라지므로, 원래 크기와 오프셋 메타데이터를 함께 적용하지 않으면 애니메이션이 흔들린다.
- **거대 아틀라스 남용:** 최대 텍스처 크기(예: 4096×4096) 한계가 있고 한 장만 써도 전체가 메모리에 올라가므로 장면·용도별로 묶는다(Unity Sprite Atlas, Godot AtlasTexture).

#### 5) 정리
- **한 줄 요약:** *"그림들을 한 장에 모아 두고, 사각형으로 잘라, 피벗에 맞춰 찍는다."*

---

### 타일맵 (`Tilemaps`)
- **난이도:** 입문 | **선수 개념:** 스프라이트와 텍스처 아틀라스
- **핵심 아이디어:** 큰 지도를 통째 이미지로 저장하면 메모리가 낭비되고 수정이 어렵다. 같은 그림은 **타일셋(Tileset)** 아틀라스에 한 번만 저장하고, 지도는 칸마다 타일 번호만 1차원/2차원 배열에 적는다(`0`은 빈칸 관례).

#### 1) 좌표 변환, 컬링, 속성·레이어
- **번호 $\to$ 아틀라스 사각형:** 1부터 시작하는 번호 `id`에 대해 $i = \text{id} - 1$, $\text{col} = i \bmod \text{columns}$, $\text{row} = \lfloor i / \text{columns} \rfloor$.
- **월드 좌표 $\leftrightarrow$ 타일 좌표:** 타일 크기 $s$, 지도 가로 칸 수 $W$일 때:
  $$t_x = \lfloor x \div s \rfloor, \quad t_y = \lfloor y \div s \rfloor, \quad \text{배열 인덱스} = t_y \times W + t_x$$
- **카메라 컬링 (Culling):** 카메라 사각형 왼쪽·위 모서리는 `Floor`, 오른쪽·아래 모서리는 `Ceiling`으로 구한 반열린 구간 `[x0, x1) × [y0, y1)`만 순회한다. 지도가 $1000 \times 1000$칸으로 커져도 $1920 \times 1080$ 화면(32px 타일)에서 그리는 칸은 최대 $61 \times 35 = 2,135$칸으로 지도 크기와 무관하다.
- **타일 속성과 충돌:** 막힘·피해 같은 성질은 칸마다가 아니라 **타일 종류별 성질표**에 한 번만 기록한다. 상자 충돌은 상자가 덮는 몇 칸만 조회하면 된다.
- **레이어 (Layers):** 지도를 `① 바닥 → ② 물체(벽·나무 줄기) → ③ 캐릭터 → ④ 위층(지붕·나뭇잎)` 순으로 그려 캐릭터가 지붕 밑으로 지나가게 하고, 그림과 분리된 **충돌 레이어**를 따로 둘 수 있다.

#### 2) 코드 예제 (타일 사각형 조회 & 보이는 타일만 그리기)
```csharp
static (int X, int Y, int W, int H) SourceRect(int id, int columns, int size)
{
    int i = id - 1;                     // 0부터 세는 순서
    int col = i % columns, row = i / columns;
    return (col * size, row * size, size, size);
}

public sealed class Tilemap
{
    private readonly ushort[] _tiles;   // 칸마다 타일 번호 (0 = 빈칸)
    public int Width { get; }
    public int Height { get; }
    public int TileSize { get; }

    public ushort Get(int tx, int ty)
    {
        if (tx < 0 || ty < 0 || tx >= Width || ty >= Height) return 0;
        return _tiles[ty * Width + tx]; // 줄 우선: y × 너비 + x
    }

    // 카메라(왼쪽 위 cam, 크기 view)에 걸친 칸만 그린다
    public void DrawVisible(Vector2 cam, Vector2 view)
    {
        int s = TileSize;
        Vector2 end = cam + view;
        int x0 = Math.Max(0, (int)MathF.Floor(cam.X / s));
        int y0 = Math.Max(0, (int)MathF.Floor(cam.Y / s));
        int x1 = Math.Min(Width, (int)MathF.Ceiling(end.X / s));
        int y1 = Math.Min(Height, (int)MathF.Ceiling(end.Y / s));
        for (int ty = y0; ty < y1; ty++)
            for (int tx = x0; tx < x1; tx++)
                DrawTile(Get(tx, ty), tx * s, ty * s);
    }
}
```

#### 3) 흔한 함정 (주의)
- **음수 좌표를 `(int)`로 자르기:** `(int)(-5 / 16f)`는 `0`이 되지만 실제 위치는 `-1`번 칸이다. 음수 좌표에서도 일관되도록 반드시 `MathF.Floor`를 사용한다.
- **타일 사이의 가는 줄(심 라인):** 소수 픽셀 카메라 위치 + 선형 필터링 조합에서 아틀라스 옆 타일 색이 섞인다. 그릴 위치를 정수 픽셀로 맞추고, 타일 둘레에 가장자리 픽셀을 1~2px **extrude**하고, 픽셀 아트는 **점(Point) 샘플링**을 쓴다.
- **상자의 마지막 칸 오프바이원:** 오른쪽 끝 칸은 $\lceil (x + w) \div s \rceil - 1$이다. `- 1`을 빼먹으면 벽에 딱 붙기만 해도 막혔다고 판정한다.
- **타일마다 드로우 콜 1번:** 2,000칸을 따로 호출하면 느리므로 같은 아틀라스 타일을 배칭한다. 초대형·무한 맵은 $32 \times 32$칸 등 **청크(Chunk)** 단위로 관리·컬링한다.

#### 4) 정리
- **한 줄 요약:** *"그림은 한 번, 지도는 번호로 — 보이는 칸만 그리고, 막힘은 칸을 조회한다."*

---

### 2D 게임의 UI와 스프라이트 (`UI vs Sprites in 2D Games`)
- **난이도:** 입문 | **선수 개념:** 스프라이트와 텍스처 아틀라스, 벡터 그래픽과 래스터 그래픽, HUD와 게임 UI

#### 1) 월드 공간 vs 화면 공간 & 렌더링 패스
- **두 좌표 공식:**
  - **스프라이트 (월드 공간):** 카메라 이동·줌·흔들림을 적용한다.
    $$\text{화면} = (\text{월드} - \text{카메라}) \times \text{줌} + \text{화면 중심}$$
  - **화면 UI (화면 공간):** 카메라와 무관하게 화면 비율 지점(**앵커**, `0~1`)과 픽셀 **오프셋**으로 배치해 해상도·종횡비(16:9, 4:3, 21:9)가 바뀌어도 모서리 자리를 지킨다.
    $$\text{화면} = \text{앵커} \times \text{화면 크기} + \text{오프셋}$$
- **한 프레임의 패스 순서:** `① 월드 패스(레이어 → y 정렬) → ② 후처리(블러·비네트 등) → ③ UI 패스(카메라 없음, 깊이 검사 없이 계층 순서) → ④ 화면 표시`. UI를 맨 마지막에 그려야 후처리나 카메라 흔들림에 영향을 받지 않는다(Unity Screen Space - Overlay, Godot CanvasLayer).
- **픽셀 아트 해상도 딜레마:** 월드를 $320 \times 180$처럼 작게 그려 $\times 6$ 정수 배율로 키울 때, UI를 월드와 같은 저해상도에 그리면 화풍은 통일되나 한글 같은 복잡한 글자가 뭉개지고, 화면 해상도로 그리면 읽기 쉽지만 픽셀 크기가 섞이는 **믹셀(Mixel)**이 생긴다.
- **UI 부품별 그래픽 기법:** 패널·버튼은 **9-슬라이스(Nine-Slice)** 래스터(모서리 고정·변만 늘림), 글자는 크기별 캐시 래스터 또는 **SDF**, 게이지·선은 코드 도형으로 그린다.
- **정렬과 입력 우선순위:** 클릭 판정은 **UI가 계층 위쪽부터 먼저** 받고, 아무 UI도 받지 않았을 때만 화면 좌표를 월드로 역변환해 스프라이트를 찾는다.

#### 2) 비교 표 및 코드 예제
| 구분 | 스프라이트 | 화면 UI (HUD·메뉴) | 월드 공간 UI |
|---|---|---|---|
| **놓이는 곳** | 월드 좌표 | 화면 좌표 (앵커 + 오프셋) | 월드 좌표 (대상 위) |
| **카메라 영향** | 받는다 | 받지 않는다 | 받는다 |
| **화면 비율 변화** | 보이는 월드 폭이 바뀜 | 앵커 기준으로 재배치 | 대상과 함께 이동 |
| **그리는 순서** | 월드 패스 (레이어 $\to$ $y$ 정렬) | UI 패스 (마지막, 계층 순서) | 월드 패스 안 또는 직후 |
| **클릭 판정** | 화면 $\to$ 월드 변환 후 검사 | 화면 좌표로 먼저 검사 | 화면 $\to$ 월드 변환 후 검사 |
| **주요 기법** | 래스터 (아틀라스) | 9-슬라이스, 벡터 글꼴·SDF, 도형 | 작은 막대·숫자 |

```csharp
using System.Numerics;
var cam = new Camera2D(Position: new(10f, 5f), Zoom: 32f); // 1칸 = 32px
var screen = new Vector2(640f, 360f);

// 스프라이트: 월드 좌표 → 카메라 → 화면 픽셀
Vector2 WorldToScreen(Vector2 w) =>
    (w - cam.Position) * cam.Zoom + screen / 2;

// UI: 앵커(0~1) × 화면 크기 + 오프셋(픽셀)
Vector2 AnchorToScreen(Vector2 anchor, Vector2 offset) =>
    anchor * screen + offset;

Sprite[] sprites = [new("나무", new(11f, 6f)), new("용사", new(10f, 5.5f))];

// ① 월드 패스: 카메라를 거치고, y가 작은 것부터 그린다 (화면 아래가 +y일 때)
foreach (var s in sprites.OrderBy(s => s.Pos.Y))
    Console.WriteLine($"월드 {s.Name}: {WorldToScreen(s.Pos)}");

// ② UI 패스: 카메라 없이, 맨 마지막에 그린다
var score = AnchorToScreen(new(1f, 0f), new(-120f, 16f));
Console.WriteLine($"UI 점수: {score}");

record Camera2D(Vector2 Position, float Zoom);
record Sprite(string Name, Vector2 Pos);
```

#### 3) 흔한 함정 (주의)
- **HUD를 월드에 배치하거나 후처리 전에 그리기:** 카메라 흔들림·줌·블러가 체력 막대와 메뉴 글자에까지 걸린다.
- **엔진별 $y$축 방향 혼동:** Unity 월드는 위가 $+y$, 화면 픽셀은 아래가 $+y$인 경우가 많으므로 변환 시 $y$ 반전 여부를 확인한다.
- **UI 클릭이 월드로 통과:** 공격 버튼을 눌렀는데 뒤의 월드가 클릭을 받아 캐릭터가 이동한다. UI가 소비한 입력은 월드로 넘기지 않는다.
- **동적 UI와 정적 UI 같은 캔버스에 섞기:** Unity Canvas는 요소 하나만 바뀌어도 해당 캔버스 그리기 묶음 전체를 재빌드하므로, 매 프레임 변하는 타이머·점수와 고정 패널을 분리한다.

#### 4) 정리
- **한 줄 요약:** *"스프라이트는 세계에 놓고 카메라로 찍는다. UI는 카메라가 찍은 사진 위에 붙인다."*
