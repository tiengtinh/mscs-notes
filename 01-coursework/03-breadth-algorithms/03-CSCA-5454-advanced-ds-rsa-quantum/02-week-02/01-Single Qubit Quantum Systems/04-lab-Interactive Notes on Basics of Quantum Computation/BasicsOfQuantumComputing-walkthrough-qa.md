# Q&A — BasicsOfQuantumComputing.ipynb

Companion log for [`BasicsOfQuantumComputing.ipynb`](BasicsOfQuantumComputing.ipynb). Auto-logged during study sessions.

---

## 2026-06-02 — Hilbert space dimension

**Q:** Hilbert space is 2D?

**A:** Cho **1 qubit**: yes, 2D (basis $|0\rangle, |1\rangle$). Tổng quát thì Hilbert space có thể vô hạn chiều — nhưng trong quantum computing với $n$ qubit thì là $2^n$ chiều, hữu hạn.

---

## 2026-06-02 — Modulus của số phức

**Q:** Modulus là gì? Visualize giúp tôi — độ dài thế nào, và tại sao `i` biến mất khi tính?

**A:** **Modulus** của số phức $z = a + ib$ là **độ dài** của nó: $|z| = \sqrt{a^2 + b^2}$.

Hình dung trên mặt phẳng phức (trục hoành = real, trục tung = imaginary). $z$ là một **điểm**, modulus = khoảng cách từ gốc tới điểm đó:

```
   Im (i)
    ^
    |
  b +- - - - - * z = a + ib
    |       . |
    |     .   |
    |   .|z|  |   <- modulus = độ dài mũi tên
    | .       |
    +---------+------> Re
    0         a
```

Pythagoras: cạnh ngang $a$, cạnh dọc $b$, cạnh huyền $|z| = \sqrt{a^2 + b^2}$.

Ví dụ:
- $z = 1 + i$ → điểm $(1, 1)$, độ dài $\sqrt{2}$.
- $z = e^{i\pi/4} = \tfrac{1+i}{\sqrt{2}}$ (xuất hiện trong gate $T$) → nằm trên **đường tròn đơn vị**, modulus = 1, chỉ "xoay" $45°$. Đây là lý do gate phase **không đổi xác suất** — chỉ xoay điểm trên vòng tròn, không đổi khoảng cách tới gốc.

**Tại sao `i` biến mất?** Vì modulus là **số thực** (độ dài không thể có phần ảo). Công thức gọn: $|z|^2 = z \cdot \bar{z}$ — nhân với conjugate, $i$ tự triệt tiêu:

$$ (a + ib)(a - ib) = a^2 - (ib)^2 = a^2 - i^2 b^2 = a^2 + b^2 $$

Vì $i^2 = -1$ nên dấu trừ thành cộng → kết quả thuần thực, rồi $|z| = \sqrt{a^2 + b^2}$.

**Intuition**: `i` chỉ là "nhãn trục" cho chiều imaginary. Khi đo độ dài thì chỉ cần con số $b$ (toạ độ trên trục đó), không cần kéo nhãn `i` theo.

---

## 2026-06-06 — Conjugate của số phức

**Q:** Conjugate là gì?

**A:** **Conjugate** của $z = a + ib$ là $\bar{z} = a - ib$ — chỉ **đổi dấu phần ảo**. Geometrically: **phản xạ qua trục thực** (lật điểm xuống dưới).

```
   Im
    ^
    |
  b +-----* z = a + ib
    |    /|
    |   / |
    |  /  |
    | /   |
    +-----+------> Re
    | \   | a
    |  \  |
    |   \ |
    |    \|
 -b +-----* z̄ = a - ib   <- reflection
```

**Tính chất hay dùng**:

- $z \cdot \bar{z} = a^2 + b^2 = |z|^2$ — nhân với conjugate ra modulus bình phương.
- $\overline{e^{i\theta}} = e^{-i\theta}$ — conjugate trên đường tròn đơn vị = xoay ngược chiều.
- Trong inner product $\langle \varphi | \psi \rangle = \sum_i \overline{a_i} b_i$ — bra **luôn** conjugate ket trái.

---

## 2026-06-06 — Identity $|z|^2 = z\bar{z} = a^2 + b^2$

**Q:** Giải thích $|z|^2 = z\bar{z} = a^2 + b^2$.

**A:** Ba cách viết cùng một đại lượng — modulus bình phương.

**Vế giữa → vế phải** (chứng minh bằng phép nhân):

$$ z \cdot \bar{z} = (a + ib)(a - ib) = a^2 - iab + iab - i^2 b^2 = a^2 - i^2 b^2 = a^2 + b^2 $$

Hai term $\pm iab$ triệt tiêu — đó là **lý do** conjugate hoạt động: nó được thiết kế để khử phần ảo. Rồi $i^2 = -1$ biến dấu trừ thành cộng.

**Vì sao có cả 3 dạng?** Mỗi dạng tiện cho một việc:

| Dạng | Dùng khi |
|---|---|
| $\|z\|^2$ | nói về "xác suất" hay "độ dài bình phương" |
| $z \bar{z}$ | đại số — biến đổi biểu thức phức gọn lại |
| $a^2 + b^2$ | tính số cụ thể từ phần thực/ảo |

**Ví dụ Born rule**: với $\alpha = \tfrac{1+i}{2\sqrt{2}}$, đi qua $z\bar{z}$ nhanh hơn tách $a, b$:

$$ |\alpha|^2 = \alpha \bar{\alpha} = \tfrac{(1+i)(1-i)}{8} = \tfrac{1 - i^2}{8} = \tfrac{2}{8} = \tfrac{1}{4} $$

---

## 2026-06-06 — Dạng polar của số phức

**Q:** Dạng polar là gì?

**A:** Cách viết số phức bằng **(độ dài, góc)** thay vì **(real, imaginary)**.

$$ z = r e^{i\varphi} = r(\cos\varphi + i \sin\varphi) $$

- $r = |z| = \sqrt{a^2 + b^2}$ — modulus (độ dài).
- $\varphi = \arg(z) = \arctan(b/a)$ — argument (góc với trục thực).

**Visualize**:

```
   Im
    ^
    |
  b +----- * z
    |    / |
    |   /  |
    |  /r  |     (a, b)    <- Cartesian: chiều ngang a, chiều dọc b
    | /    |
    |/  φ  |     (r, φ)    <- Polar:    độ dài r, góc φ
    +------+----> Re
    0      a
```

**Khi nào dùng dạng nào?**

| Dạng | Mạnh ở |
|---|---|
| $a + ib$ | **cộng/trừ** (cộng từng thành phần) |
| $r e^{i\varphi}$ | **nhân/chia/lũy thừa** (nhân $r$, cộng $\varphi$) |

**Quy tắc nhân polar**:

$$ r_1 e^{i\varphi_1} \cdot r_2 e^{i\varphi_2} = (r_1 r_2) \, e^{i(\varphi_1 + \varphi_2)} $$

Nhân hai số phức = **nhân độ dài + cộng góc**. Đây là lý do gate $P(\theta)$ "nhân pha" = xoay $|1\rangle$ đi $\theta$ trên đường tròn đơn vị.

**Ví dụ then chốt** (xuất hiện trong gate $T$):

$$ e^{i\pi/4} = \cos(\pi/4) + i\sin(\pi/4) = \tfrac{1}{\sqrt{2}} + i\tfrac{1}{\sqrt{2}} = \tfrac{1+i}{\sqrt{2}} $$

**Conjugate trong polar**: $\overline{re^{i\varphi}} = re^{-i\varphi}$ — giữ độ dài, **đảo dấu góc** (khớp với reflection qua trục thực).

---

## 2026-06-06 — Reciprocate (nghịch đảo) số phức

**Q:** Reciprocate $\frac{1}{z}$ tính thế nào?

**A:** **Trick**: nhân tử mẫu với conjugate để mẫu thành số thực.

$$ \frac{1}{z} = \frac{1}{a + ib} \cdot \frac{a - ib}{a - ib} = \frac{a - ib}{(a+ib)(a-ib)} = \frac{a - ib}{a^2 + b^2} = \frac{\bar{z}}{|z|^2} $$

**Công thức nhớ gọn**:

$$ \frac{1}{z} = \frac{\bar{z}}{|z|^2} $$

**Trong polar còn gọn hơn**:

$$ \frac{1}{re^{i\varphi}} = \tfrac{1}{r} e^{-i\varphi} $$

Nghịch đảo = **nghịch đảo độ dài + đảo dấu góc**.

**Đặc biệt cho unit vector** ($r = 1$, ví dụ $e^{i\theta}$ trong gate phase):

$$ \frac{1}{e^{i\theta}} = e^{-i\theta} = \overline{e^{i\theta}} $$

→ nghịch đảo **trùng** conjugate. Đây là lý do với gate unitary $U$, ta thấy $U^{-1} = U^\dagger$ (inverse = adjoint).

**Ví dụ tay nhanh**: $\tfrac{1}{1+i} = \tfrac{1-i}{2} = \tfrac{1}{2} - \tfrac{i}{2}$ (vì $\bar{z} = 1-i$, $|z|^2 = 2$).

**Visualize trên space graph** — reciprocate = 2 phép biến đổi:

1. **Conjugate** $z \to \bar z$ — phản xạ qua trục thực.
2. **Đảo độ dài** $r \to 1/r$ — co/giãn dọc theo tia từ gốc.

```
   Im
    ^
    |
    |       * z = r·e^{iφ}        (xa khỏi gốc nếu r > 1)
    |      /
    |    /
    |  /  φ
    +/-----+--------> Re
    |\  -φ
    |  \
    |    *  z̄ = r·e^{-iφ}         (sau bước 1: lật xuống)
    |   /
    |  *  1/z = (1/r)·e^{-iφ}     (sau bước 2: kéo về gần gốc)
```

**Đường tròn đơn vị là "gương"**:

- $r > 1$ (ngoài unit circle) → $1/r < 1$ (chui vào trong).
- $r < 1$ (trong) → $1/r > 1$ (bị bắn ra ngoài).
- $r = 1$ → đứng yên về độ dài, chỉ đảo góc → $1/z = \bar z$.

**Một câu để nhớ**: reciprocate = **lật + lộn vào trong**. Lật qua trục thực, lộn qua đường tròn đơn vị.

---

## 2026-06-06 — Inner product vs dot product, $\sum \overline{a_i} b_i$

**Q:** Inner product cũng là dot product? Visualize giúp công thức $\vec a \cdot \vec b = \sum_i \overline{a_i} b_i$.

**A:** Yes — trong context này hai từ dùng thay nhau được. Phân biệt nhỏ:

| Term | Phạm vi | Công thức |
|---|---|---|
| **Dot product** | thường cho vector **thực** | $\vec a \cdot \vec b = \sum a_i b_i$ |
| **Inner product** | tổng quát, kể cả vector **phức** | $\langle \vec a, \vec b \rangle = \sum \overline{a_i}\,b_i$ |

Vector phức **bắt buộc** conjugate $\overline{a_i}$ phía trái. Nếu không, $\vec a \cdot \vec a$ có thể ra phức → không xài làm "độ dài bình phương" được.

**Visualize cho real vectors** (cách hiểu hình học gốc):

```
         y
         ^
         |
       b * ⃗ b
        /|
       / |
      /  |  <- "bóng" của b lên a
     /   |
    / θ  |
   +----*------> x
   0    ⃗ a
        \___________/
           proj_a(b)
```

$\vec a \cdot \vec b = |\vec a||\vec b|\cos\theta$

- $\cos\theta = 0$ → vuông góc → dot product = $0$ (**orthogonal**).
- $\cos\theta = \pm 1$ → song song/ngược → dot product max/min.

Geometric meaning: **"bao nhiêu phần của b nằm dọc theo a"** × độ dài $a$ — đo **sự thẳng hàng**.

**Tách công thức $\sum \overline{a_i} b_i$**:

```
   ⃗a · ⃗b  =  ā₁·b₁  +  ā₂·b₂  +  ...  +  āₙ·bₙ
              chiều 1    chiều 2        chiều n
```

Mỗi term = "đóng góp của chiều $i$" vào tổng alignment. Conjugate đảm bảo $\vec a = \vec b$ ra norm bình phương thực dương:

$$ \langle a | a \rangle = \sum_i |a_i|^2 = \|\vec a\|^2 $$

Đây là **lý do** qubit cần $|\alpha|^2 + |\beta|^2 = 1$ — chính là $\langle \varphi | \varphi \rangle = 1$.

**Ví dụ qubit**:

- $\langle 0 | 1 \rangle = \overline{1}\cdot 0 + \overline{0}\cdot 1 = 0$ ← orthogonal.
- $\langle + | + \rangle = 1/2 + 1/2 = 1$ ← unit norm.
- $\langle 0 | + \rangle = 1/\sqrt 2$ → Born rule: $|\langle 0 | + \rangle|^2 = 1/2$. **Inner product = biên độ xác suất**.

---

## 2026-06-06 — Conjugate symmetry: $\vec a \cdot \vec b = \overline{\vec b \cdot \vec a}$

**Q:** $\vec a \cdot \vec b = \overline{\vec b \cdot \vec a}$ — đúng không?

**A:** **True** — đây là **conjugate symmetry** (Hermitian symmetry) của inner product phức.

**Chứng minh** (1 dòng):

$$ \overline{\vec b \cdot \vec a} = \overline{\sum_i \overline{b_i}\, a_i} = \sum_i b_i\, \overline{a_i} = \sum_i \overline{a_i}\, b_i = \vec a \cdot \vec b \,\checkmark $$

Conjugate phân phối qua tổng + qua tích, và $\overline{\overline{b_i}} = b_i$.

**Khác real vectors**: vector thực thì $\vec a \cdot \vec b = \vec b \cdot \vec a$ (đối xứng thẳng). Phức thì **không đối xứng** mà đối xứng-có-conjugate.

**Hệ quả**: thế $\vec a = \vec b$ → $\langle a | a \rangle = \overline{\langle a | a \rangle}$ → self-product **luôn thực**. Đây là lý do $\|\vec a\|^2 = \langle a | a \rangle$ là số dương thực dùng làm norm bình phương được.

**Bra-ket**: $\langle \varphi | \psi \rangle = \overline{\langle \psi | \varphi \rangle}$ — đảo bra/ket = conjugate kết quả.

---

## 2026-06-06 — Norm của vector — định nghĩa & vì sao cần

**Q:** Norm của vector là gì? Tại sao cần nó? Visualize.

**A:** **Norm** = **độ dài** của vector — generalization của "độ dài" từ vector 2D real.

$$ \|\vec a\| = \sqrt{\langle a | a \rangle} = \sqrt{\sum_i |a_i|^2} $$

**Visualize 2D real**:

```
   y
   ^
   |
 3 +- - - - * ⃗ a = (4, 3)
   |      / |
   |     /  |
   |    /   |    ‖ ⃗a‖ = √(4² + 3²) = 5
   |   /    |
   |  /     |
   | /      |
   |/  θ    |
   +--------+----> x
   0        4
```

Tổng quát n chiều phức: $\|\vec a\|^2 = |a_1|^2 + \dots + |a_n|^2$. Mỗi chiều đóng góp modulus bình phương (đã thực dương).

**Tại sao cần — 4 lý do**:

1. **Định nghĩa khoảng cách**: $d(\vec a, \vec b) = \|\vec a - \vec b\|$. Không có norm → không có topology, không hội tụ, không giải tích.

2. **Normalize**: chia cho $\|\vec a\|$ → unit vector cùng hướng. So hướng mà bỏ độ lớn.

3. **Cốt lõi quantum**: Born rule yêu cầu $|\alpha|^2 + |\beta|^2 = 1$ — chính là $\||\varphi\rangle\|^2 = 1$. Ràng buộc "qubit phải unit norm" **chính là** "tổng xác suất = 1".

4. **Unitary bảo toàn norm**: $\|U|\varphi\rangle\| = \||\varphi\rangle\| = 1$ → output vẫn là qubit hợp lệ. Phép nào đổi norm = vi phạm xác suất = không physical.

**Một câu**: norm = thước đo độ dài, và trong quantum nó **chính là** xác suất khi bình phương lên.

---

## 2026-06-06 — Unit vector

**Q:** Unit vector?

**A:** Vector có norm = 1. Tức là **độ dài đúng bằng 1**. Quy ước: chữ có mũ $\hat a$ thường là unit vector.

**Visualize**: mọi unit vector 2D real nằm trên **đường tròn đơn vị** — chỉ hướng đổi, độ dài luôn = 1.

```
   y
   ^
   |        ∗ ∗ ∗
   |     ∗         ∗
 1 +  ∗               ∗      <- mọi vector từ gốc
   | ∗   → ⃗a           ∗       đến chu vi đều là
---+-∗-------+----------∗--> x
   | ∗      1           ∗
   |  ∗                ∗
   |    ∗ ∗ ∗ ∗ ∗ ∗ ∗
```

**Normalize** vector bất kì:

$$ \hat a = \frac{\vec a}{\|\vec a\|} $$

Ví dụ: $\vec a = (4, 3)$, $\|\vec a\| = 5$ → $\hat a = (0.8, 0.6)$. Check: $0.8^2 + 0.6^2 = 1$ ✓.

**Trong quantum** — mọi qubit là unit vector:

- $|0\rangle, |1\rangle$ sẵn là unit vector.
- $|+\rangle = \tfrac{1}{\sqrt 2}(|0\rangle + |1\rangle)$ — hệ số $\tfrac{1}{\sqrt 2}$ là normalization để biến $\binom{1}{1}$ (norm $\sqrt 2$) thành unit vector.

Mọi điểm trên vòng tròn đơn vị (với hệ số real) = một qubit hợp lệ. Bức tranh đầy đủ với hệ số phức = **Bloch sphere** 3D (học sau).

---

## 2026-06-06 — Norm vs modulus

**Q:** Norm cũng là modulus?

**A:** **Cùng họ, khác cấp**: norm là tổng quát hóa của modulus.

| | Áp dụng cho | Công thức |
|---|---|---|
| **Modulus** $\|z\|$ | **1 số phức** | $\sqrt{a^2 + b^2}$ |
| **Norm** $\|\vec a\|$ | **vector** phức | $\sqrt{\sum_i \|a_i\|^2}$ |

Công thức norm **gồm các modulus** ở bên trong — nó tổng "modulus bình phương của từng thành phần" rồi căn.

**Quan hệ**: 1 số phức = vector phức 1 chiều → **norm = modulus**. Vector n chiều = "Pythagoras trên các modulus của components".

**Trong notebook**:

- $|\alpha|$ = modulus của số phức $\alpha$.
- $\||\varphi\rangle\|$ = norm của vector qubit.
- $\||\varphi\rangle\|^2 = |\alpha|^2 + |\beta|^2$ — vế trái norm bình phương, vế phải tổng modulus bình phương. Cây cầu nối hai khái niệm.

---

## 2026-06-06 — Bra-ket render sai: `⟨φ⟩ψ` vs `⟨φ|ψ⟩`

**Q:** `⟨φ⟩ψ = inner product (bra-ket pairing)` — sai?

**A:** **Yes, sai (typo render)**. Đúng phải là $\langle\varphi|\psi\rangle$.

Cấu trúc đúng: bra `⟨φ|` ghép với ket `|ψ⟩`, dấu `|` ở giữa **một lần**.

```
⟨φ|ψ⟩    = bra ⟨φ| + ket |ψ⟩
 │  │
 │  └─ ket
 └──── bra
```

**Root cause**: walkthrough.md dùng macro `\braket{...}{...}`, `\ket{...}`, `\bra{...}` — các macro này **chỉ define trong notebook** (qua `\newcommand` ở cell markdown đầu tiên), **không inherit** sang markdown file độc lập. Renderer ngoài notebook gặp `\braket` không biết → fallback ra `⟨φ⟩ψ` méo mó.

**Fix**: expand macro ra explicit LaTeX trong mọi markdown file đứng độc lập:

| Macro (notebook only) | Explicit (portable) |
|---|---|
| `\braket{a}{b}` | `\langle a \| b \rangle` |
| `\ket{a}` | `\|a\rangle` |
| `\bra{a}` | `\langle a\|` |

---

## 2026-06-06 — $\langle\varphi|\varphi\rangle = 1$ thiếu dấu căn?

**Q:** `Qubit luôn là unit vector: ⟨φ|φ⟩ = 1` — sai, thiếu square?

**A:** **Không sai** — hai cách viết tương đương, chỉ khác chỗ "đã bình phương sẵn hay chưa".

| Cách viết | Ý nghĩa |
|---|---|
| $\||\varphi\rangle\| = 1$ | norm bằng 1 |
| $\sqrt{\langle\varphi\|\varphi\rangle} = 1$ | norm bằng 1 (notebook dùng) |
| $\langle\varphi\|\varphi\rangle = 1$ | norm **bình phương** bằng 1 (walkthrough dùng) |

Cả ba tương đương vì **$1^2 = 1$**.

**Tại sao $\langle\varphi|\varphi\rangle$ = norm bình phương?** Định nghĩa norm $\||\varphi\rangle\| = \sqrt{\langle\varphi|\varphi\rangle}$ → bình phương 2 vế → $\||\varphi\rangle\|^2 = \langle\varphi|\varphi\rangle$. Inner product với chính nó **đã là** norm bình phương.

Khai triển: $\langle\varphi|\varphi\rangle = |\alpha|^2 + |\beta|^2 = 1$ (Born rule).

**Lưu ý**: nếu norm khác 1 (vd. norm = 2) thì hai cách **khác nhau**: $\|\varphi\| = 2$ vs $\langle\varphi|\varphi\rangle = 4$. Chỉ ở $1$ mới trùng — sự may mắn của số 1.

---

## 2026-06-06 — Orthogonal ↔ inner product = 0, double-pipe `⟨0||1⟩`

**Q:** `|0⟩ and |1⟩ are orthogonal: ⟨0||1⟩=⟨1||0⟩=0` — dot product when orthogonal is 0?

**A:** **Đúng, đó chính là định nghĩa**: $\vec a \perp \vec b \iff \langle a | b \rangle = 0$.

Real intuition: $\vec a \cdot \vec b = |\vec a||\vec b|\cos\theta$ → góc $90°$ → $\cos = 0$ → tích = 0.

Trong qubit space: $\langle 0|1\rangle = 0$ nói pure states không trộn lẫn — đo $|0\rangle$ xác suất ra $|1\rangle$ bằng 0. Đây là lý do dùng chúng làm **basis** (2 trục vuông góc, span space).

**Bonus — về `⟨0||1⟩` với 2 dấu pipe**: chỉ là **rendering quirk**. Notation chính tắc là $\langle 0|1\rangle$ với **1 pipe**. Hai pipe xuất hiện khi renderer không merge `\right|` của bra với `\left|` của ket. Cả hai có cùng nghĩa toán học.

---

## 2026-06-06 — Postulate là gì?

**Q:** Postulate là gì?

**A:** **Tiên đề / giả thiết nền tảng** — phát biểu được **chấp nhận đúng mà không cần chứng minh**. Mọi định lý khác build từ postulates.

**Trong physics quantum**: postulate = "luật chơi" của vũ trụ chưa ai derive được từ thứ cơ bản hơn. Chỉ biết: thí nghiệm khớp → tin nó.

**Notebook gặp 2 postulates**:

| Postulate | Phát biểu | Tại sao không derive |
|---|---|---|
| **State** | Trạng thái lượng tử = unit vector trong Hilbert space | Chưa ai nói "vì sao" tự nhiên dùng vector phức + Hilbert. |
| **Born rule** | Đo $\alpha\|0\rangle + \beta\|1\rangle$ ra $\|0\rangle$ xác suất $\|\alpha\|^2$ | Vì sao **bình phương modulus**? Không lý do gốc — accept thôi. |

**So với định lý**:
- $H$ unitary → định lý (chứng minh $H^\dagger H = I$).
- Đo collapse với xác suất $\|\alpha\|^2$ → postulate (không suy ra từ đâu).

**Điểm khác**: postulate **có thể sai** nếu thí nghiệm chứng minh ngược lại. Định lý sai chỉ khi đại số sai.

**Một câu**: postulate = "rules of the game, given by nature". Định lý = "consequences of the rules, provable on paper".

---

## 2026-06-06 — Phát âm "postulate" cho người Việt

**Q:** How to pronounce "postulate" for a Vietnamese?

**A:** 3 âm tiết, **nhấn âm đầu**.

| | IPA | Việt |
|---|---|---|
| Anh-Mỹ (noun) | /ˈpɑːs.tʃə.lət/ | **PÁS**-chờ-lịt |
| Anh-Anh (noun) | /ˈpɒs.tʃə.lət/ | **PỐS**-chờ-lệt |
| (verb) | /ˈpɑːs.tʃə.leɪt/ | **PÁS**-chờ-lệyt |

**Tips**:
1. Nhấn âm đầu mạnh, kéo dài hơn 2 âm sau.
2. "tu" → **"chờ"** (vì "stu" → "stch" trong English).
3. Âm cuối "late" trong noun nuốt nhẹ thành "lịt".

Lười nhớ phiên âm: **"PÁT-chờ-lịt"** là đủ để native hiểu.

---

## 2026-06-06 — Unitary là gì (refresh)

**Q:** Unitary là gì nhỉ, quên rồi?

**A:** "**Xoay/lật mà không đổi độ dài**" trong không gian phức. Generalization của rotation matrix sang vector phức.

**Định nghĩa**: $U^\dagger U = U U^\dagger = I$ ($U^\dagger$ = conjugate transpose).

**Property cốt lõi**: bảo toàn norm + inner product → qubit vẫn là qubit, orthogonal vẫn orthogonal.

**Tại sao gate BẮT BUỘC unitary**:
1. State phải unit norm → phép biến đổi phải giữ norm.
2. **Reversible**: $U^{-1} = U^\dagger$ luôn tồn tại — khác classical AND/OR (mất info, không reversible).

**3 gate đã gặp**:

| Gate | Matrix | Đặc trưng |
|---|---|---|
| $H$ | $\frac{1}{\sqrt 2}\begin{pmatrix}1 & 1\\1 & -1\end{pmatrix}$ | $H^\dagger = H$, $H^2 = I$ |
| $X$ | $\begin{pmatrix}0 & 1\\1 & 0\end{pmatrix}$ | Swap $\|0\rangle \leftrightarrow \|1\rangle$ |
| $P(\theta)$ | $\begin{pmatrix}1 & 0\\0 & e^{i\theta}\end{pmatrix}$ | Xoay pha $\|1\rangle$ |

**Check nhanh**: 2 cột phải **orthonormal** — mỗi cột norm 1, hai cột inner product = 0.

**Một câu**: unitary = "xoay/lật trong Hilbert space, giữ độ dài + góc, luôn đảo ngược được".

---

