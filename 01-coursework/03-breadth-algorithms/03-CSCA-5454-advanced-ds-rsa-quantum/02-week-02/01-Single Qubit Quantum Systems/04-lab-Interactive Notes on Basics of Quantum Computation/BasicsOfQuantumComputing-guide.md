# Walkthrough — Basics of Quantum Computing

Self-contained: đọc từ trên xuống là **xong nội dung**, không cần mở
notebook. Source gốc là `BasicsOfQuantumComputing.ipynb` (2 cells: Cell 0
markdown lý thuyết, Cell 1 code Qiskit) — anchor dưới đây khớp theo nó nếu
bạn muốn map ngược.

---

## Big picture (đọc trước, 2 phút)

Đây là **first principles** của quantum computing — không phải "qubit hoạt
động thế nào về vật lý", mà là **ngôn ngữ toán** để mô tả qubit: một
**unit vector phức 2 chiều**.

Đọc xong bài này bạn làm được:

1. Viết qubit dạng $\alpha|0\rangle + \beta|1\rangle$, check chuẩn hoá
   $|\alpha|^2 + |\beta|^2 = 1$.
2. Tính xác suất measurement collapse ($=|\alpha|^2, |\beta|^2$ — Born rule).
3. Áp 3 gate: **Hadamard $H$**, **NOT $X$**, **Phase $P(\theta)$** — cả ket
   lẫn ma trận $2\times2$.
4. Verify ma trận unitary bằng $U^\dagger U = I$.
5. Tự tay derive mạch `H → T → H → measure` và khớp với mô phỏng Qiskit
   ($P(|0\rangle)\approx 0.8536$).

Bài là **notes-style, không có bài chấm điểm** — vài chỗ "verify that…"
chỉ là warm-up. Derive đầy đủ thoải mái.

---

## 📍 Cell 0 § Classical vs Quantum Computer

**Nội dung.** Máy cổ điển map bit vào trạng thái vật lý: điện áp
$V \ge 2.5\text{V}$ = `1`, $V < 2.3\text{V}$ = `0`; gate (AND/OR/NOT…) dựng
từ transistor, memory từ flip-flop. Máy quantum cũng map `0/1` vào trạng
thái vật lý (vd. ion Ytterbium bị bẫy trong trường điện từ dao động, làm
lạnh về ground state = $0$; điều khiển bằng xung laser), nhưng vận hành ở
điều kiện áp dụng cơ học lượng tử, nên có 2 tính chất máy cổ điển không có:

- **Superposition**: 1 qubit có thể "đồng thời" 0 và 1; $n$ qubit đồng
  thời ở $2^n$ trạng thái → có thể thao tác song song trên cả $2^n$ →
  tiềm năng song song mũ.
- **Measurement collapse**: khi *đọc* state, superposition **sụp** về 1
  trạng thái duy nhất → chỉ đọc được 1 trong $2^n$ outcome mỗi lần.

**Key idea.** Cặp "song song mũ nhưng đọc ra chỉ 1" chính là **constraint
trung tâm** — thuật toán quantum phải khéo dồn xác suất vào đáp án đúng
*trước khi* đo.

**Pitfall.** Đừng hiểu "qubit thật sự là cả 0 và 1" theo nghĩa ngây thơ.
Đúng hơn: state là vector phức 2 chiều; "đồng thời 0 và 1" chỉ là cách
diễn nôm.

---

## 📍 Cell 0 § Recall: Complex Numbers

*Trước khi mô tả qubit bằng toán, cần 2 mảnh nền: số phức (mục này) và
vector phức (mục sau). Quen rồi thì lướt nhanh.*

**Nội dung.** Số phức $z = a + ib$ với $i = \sqrt{-1}$:

- Modulus: $|z| = \sqrt{a^2 + b^2}$. Argument (phase): $\arg(z) = \tan^{-1}(b/a)$.
- Conjugate: $\bar z = a - ib$. Quan trọng: $|z|^2 = z\bar z = a^2 + b^2$.
- Nhân: $z_1 z_2 = (a_1a_2 - b_1b_2) + i(a_1b_2 + a_2b_1)$.
- Dạng polar: $z = r\cos\varphi + i\,r\sin\varphi = r e^{i\varphi}$ với
  $r = |z|$, $\varphi = \arg(z)$.

**Trick (dùng cực nhiều dưới đây).** Để tính xác suất luôn cần $|z|^2$,
**không** cần khai triển $z$. Vd. $\beta = \frac{1+i}{2\sqrt2}$:
$$|\beta|^2 = \frac{|1+i|^2}{(2\sqrt2)^2} = \frac{1^2+1^2}{8} = \frac14.$$

---

## 📍 Cell 0 § Recall: Vectors & Dot Products

**Nội dung.** Với 2 vector phức $\vec a, \vec b \in \mathbb{C}^n$, inner
product có **conjugate ở bên trái**:
$$\vec a \cdot \vec b = \sum_{i=1}^n \overline{a_i}\, b_i.$$

- Norm: $\|\vec a\| = \sqrt{\vec a \cdot \vec a} = \sqrt{\sum_i |a_i|^2}$
  (luôn thực, không âm — đó là *lý do* phải conjugate).
- **Unit vector**: $\|\vec a\| = 1$.
- Góc: $\cos\theta = \frac{\vec a\cdot\vec b}{\|\vec a\|\,\|\vec b\|}$.
- **Orthogonal** (vuông góc): $\vec a \cdot \vec b = 0$.

**Pitfall.** Inner product phức **không đối xứng**:
$\vec a\cdot\vec b = \overline{\vec b\cdot\vec a}$. Đảo thứ tự thì
conjugate kết quả.

---

## 📍 Cell 0 § Qubit (ket notation)

*Có nền số phức + vector phức rồi → giờ đặt tên qubit theo ngôn ngữ vector.*

**Nội dung.** Ký hiệu $|\varphi\rangle$ ("ket phi") = trạng thái $\varphi$,
về mặt toán là **column vector phức** (chính xác là phần tử của không gian
Hilbert, nhưng coi như column vector là đủ). Inner product 2 state viết là
$\langle\varphi|\psi\rangle$ ("quantum bracket"). Norm $= \sqrt{\langle\varphi|\varphi\rangle}$.

- **Mọi qubit là unit vector**: $\sqrt{\langle\varphi|\varphi\rangle} = 1$.

**Trick.** $\langle\varphi|$ (bra) = conjugate-transpose của $|\varphi\rangle$:
$\langle\varphi| = |\varphi\rangle^\dagger$. Nên $\langle\varphi|\psi\rangle$
= nhân row-vector (đã conjugate) với column-vector, đúng kiểu ma trận.

---

## 📍 Cell 0 § Pure States + Superposition

**Nội dung.** Hai **pure state** $|0\rangle, |1\rangle$ (ứng với bit 0, 1) là
**orthogonal**: $\langle 0|1\rangle = \langle 1|0\rangle = 0$. Chúng là
basis. Qubit tổng quát là superposition:
$$|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle, \qquad |\alpha|^2 + |\beta|^2 = 1.$$
Ràng buộc đó đúng là điều kiện norm: $\langle\varphi|\varphi\rangle = |\alpha|^2 + |\beta|^2 = 1$.

**Key idea.** $\alpha,\beta$ là **số phức bất kỳ**, không cần thực/dương —
chỉ cần tổng modulus-bình-phương = 1. Lý do ràng buộc: $|\alpha|^2, |\beta|^2$
sắp tới là **xác suất**, mà tổng xác suất phải = 1. Đây là cầu nối
**physics ↔ math** của toàn bộ QM.

---

## 📍 Cell 0 § Measurement (Born rule)

*Có state rồi → làm gì với nó? Hai thao tác: đo (mục này) và áp gate (các
mục sau). Đo là thao tác "phá huỷ".*

**Nội dung.** Đây là **postulate** (chấp nhận, không chứng minh). Đo
$|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle$ trong basis $\{|0\rangle, |1\rangle\}$:
$$|0\rangle \text{ với xác suất } |\alpha|^2, \qquad |1\rangle \text{ với xác suất } |\beta|^2.$$
State **collapse** về outcome đo được — đo lại ra cùng kết quả.

**Ví dụ (làm đủ).**
1. $|0\rangle$: ra $|0\rangle$ xs $1$, $|1\rangle$ xs $0$.
2. $|+\rangle = \tfrac1{\sqrt2}|0\rangle + \tfrac1{\sqrt2}|1\rangle$: mỗi outcome
   xs $|\tfrac1{\sqrt2}|^2 = \tfrac12$.
3. $|\phi\rangle = \tfrac{\sqrt3}{2}|0\rangle - \tfrac{1+i}{2\sqrt2}|1\rangle$:
   $|\alpha|^2 = \tfrac34$, $|\beta|^2 = \tfrac{|1+i|^2}{8} = \tfrac14$.
   Tổng $= 1$ ✓. Ra $|0\rangle$ xs $3/4$, $|1\rangle$ xs $1/4$.

**Pitfall.** Dấu $-$ và phase $i$ trước $\beta$ **không** ảnh hưởng xác
suất (biến mất khi lấy $|\beta|^2$). Phase chỉ "phát huy" sau khi áp gate
khác (interference), không khi đo trực tiếp.

---

## 📍 Cell 0 § Vì sao gate phải Unitary

**Nội dung (chuỗi suy luận).** Gate $U$ biến qubit → qubit. Vì $U$
**linear**, chỉ cần định nghĩa nó trên basis: $|0'\rangle = U|0\rangle$,
$|1'\rangle = U|1\rangle$; mọi superposition tự suy ra:
$$U(\alpha|0\rangle + \beta|1\rangle) = \alpha|0'\rangle + \beta|1'\rangle.$$
Để output luôn là qubit hợp lệ, cần:
1. $\langle 0'|0'\rangle = 1$ và $\langle 1'|1'\rangle = 1$ (giữ norm), và
2. $\langle 0'|1'\rangle = 0$ (giữ vuông góc).

Hai điều kiện này gộp lại ⟺ $U$ **unitary**: $U^\dagger U = I$.

**Trick nhớ.** Unitary = "xoay/lật trong không gian phức" — giữ nguyên độ
dài và góc, chỉ đổi hướng.

---

## 📍 Cell 0 § Example 1 — Hadamard Gate $H$

*Biết gate phải unitary rồi → xem 3 gate cụ thể ($H, X, P$). $H$ trước.*

**Nội dung.** Gate **quan trọng nhất** — tạo superposition đều từ pure state:
$$H|0\rangle = |+\rangle = \tfrac1{\sqrt2}(|0\rangle + |1\rangle), \qquad
  H|1\rangle = |-\rangle = \tfrac1{\sqrt2}(|0\rangle - |1\rangle).$$
Ma trận:
$$H = \frac1{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}.$$

*Check unitary qua bra-ket* (notebook làm sẵn):
$\langle +|+\rangle = \tfrac12(1+0+0+1) = 1$;
$\langle -|-\rangle = \tfrac12(1+1) = 1$;
$\langle +|-\rangle = \tfrac12 - \tfrac12 = 0$ ✓.

*Áp lên state cụ thể* $|\varphi\rangle = \tfrac{\sqrt3}{2}|0\rangle + \tfrac12|1\rangle$:
$$H|\varphi\rangle = \tfrac{\sqrt3}{2}|+\rangle + \tfrac12|-\rangle
= \frac{\sqrt3+1}{2\sqrt2}|0\rangle + \frac{\sqrt3-1}{2\sqrt2}|1\rangle,$$
đo ra $|0\rangle$ xs $\tfrac12 + \tfrac{\sqrt3}{4}$, $|1\rangle$ xs $\tfrac12 - \tfrac{\sqrt3}{4}$.

**Tính chất rất hay.** $H = H^\dagger$ và $H^2 = I$ → $H$ là **nghịch đảo
của chính nó**. Áp $H$ hai lần = không làm gì. Mạch ở Cell 1 lợi dụng điều
này: sandwich `H … H`, nhưng chèn $T$ vào giữa làm lệch pha nên kết quả
khác input.

**Pitfall.** $|+\rangle, |-\rangle$ chỉ là **tên**, không mang nghĩa "+/−"
gì khác.

---

## 📍 Cell 0 § Example 2 — Quantum NOT Gate $X$

**Nội dung.** Gate đơn giản nhất, analog của NOT cổ điển — **swap**
$|0\rangle \leftrightarrow |1\rangle$:
$$X|0\rangle = |1\rangle, \quad X|1\rangle = |0\rangle, \qquad
  X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}\ (\text{Pauli-}X).$$
Trên superposition: $X(\alpha|0\rangle + \beta|1\rangle) = \beta|0\rangle + \alpha|1\rangle$
(hoán đổi coefficient).

**Câu hỏi tự kiểm tra.** $X^2 = ?$
<details><summary>Đáp</summary>
$X^2 = I$ — swap hai lần về chỗ cũ → $X$ self-inverse.
</details>

---

## 📍 Cell 0 § Example 3 — Phase Gate $P(\theta)$

**Nội dung.** Gate đầu tiên thực sự dùng tính phức — "xoay pha" thành phần
$|1\rangle$, để $|0\rangle$ nguyên:
$$P(\theta)|0\rangle = |0\rangle, \quad P(\theta)|1\rangle = e^{i\theta}|1\rangle, \qquad
  P(\theta) = \begin{pmatrix} 1 & 0 \\ 0 & e^{i\theta} \end{pmatrix}.$$

**Special cases cần thuộc:**
- $T = P(\pi/4)$ — dùng ở Cell 1. Lưu ý $e^{i\pi/4} = \tfrac{1+i}{\sqrt2}$.
- $S = P(\pi/2)$.
- $Z = P(\pi)$ — Pauli-$Z$, đổi dấu $|1\rangle$.

**Quan trọng.** Áp $P(\theta)$ rồi **đo ngay → xác suất không đổi** vì
$|e^{i\theta}|^2 = 1$. Phase chỉ hiện ra khi gate sau (như $H$) trộn
$|1\rangle$ với $|0\rangle$ → interference.

---

## 📍 Cell 0 § Unitary Matrices (formalism)

*Nãy giờ viết gate bằng ket. Giờ đóng gói thành ma trận — dạng mà code
(Qiskit) thật sự dùng, và cho cách test unitary máy móc.*

**Nội dung.** Mọi gate ↔ ma trận $2\times2$ phức $U = \begin{pmatrix} U_{11} & U_{12} \\ U_{21} & U_{22} \end{pmatrix}$.

- Cột 1 $= U|0\rangle$, cột 2 $= U|1\rangle$.
- Áp gate = nhân ma trận: $\binom{\alpha'}{\beta'} = U\binom{\alpha}{\beta}$.
- Adjoint $U^\dagger$ = transpose **rồi** conjugate từng entry.
- **Test unitary**: $U^\dagger U = U U^\dagger = I$.

*Worked: $H$ unitary.* $H^\dagger = H$, và
$$H H^\dagger = \frac12\begin{pmatrix} 1\cdot1 + 1\cdot1 & 1\cdot1 - 1\cdot1 \\ 1\cdot1 - 1\cdot1 & 1\cdot1 + 1\cdot1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I\ ✓.$$

**Trick check nhanh** (khỏi nhân ma trận): 2 cột của $U$ phải **orthonormal**
— (a) mỗi cột norm 1, (b) inner product 2 cột $= 0$.

*Worked: 3 warm-up của notebook.*
- $T = \text{diag}(1, \tfrac{1+i}{\sqrt2})$: cột 1 $=(1,0)$ norm 1; cột 2
  $=(0,\tfrac{1+i}{\sqrt2})$ norm $= |\tfrac{1+i}{\sqrt2}| = \tfrac{\sqrt2}{\sqrt2} = 1$;
  inner product $= 0$ (đỉnh khác nhau) → unitary ✓.
- $X$: 2 cột $(0,1), (1,0)$ — basis chuẩn đảo chỗ, hiển nhiên orthonormal ✓.

---

## 📍 Cell 0 § Computing with a Single Qubit — Derivation

*Giờ ráp mọi thứ lại: state + measurement + 3 gate → tính tay 1 mạch hoàn
chỉnh. Cell 1 sẽ chạy đúng mạch này để đối chiếu.*

**Nội dung.** Mạch: bắt đầu $|0\rangle$, áp $H$, rồi $T = P(\pi/4)$, rồi $H$,
rồi đo. Tức $|\psi\rangle = H\,T\,H\,|0\rangle$. Derive đủ từng bước:

$$\begin{aligned}
H|0\rangle &= \tfrac1{\sqrt2}(|0\rangle + |1\rangle) \\
T(\cdot) &= \tfrac1{\sqrt2}\big(|0\rangle + e^{i\pi/4}|1\rangle\big)
          = \tfrac1{\sqrt2}|0\rangle + \tfrac{1+i}{2}|1\rangle
          &&\big(e^{i\pi/4} = \tfrac{1+i}{\sqrt2}\big) \\
H(\cdot) &= \tfrac1{\sqrt2}\cdot\tfrac1{\sqrt2}(|0\rangle + |1\rangle)
          + \tfrac{1+i}{2}\cdot\tfrac1{\sqrt2}(|0\rangle - |1\rangle) \\
&= \frac{\sqrt2 + 1 + i}{2\sqrt2}\,|0\rangle + \frac{\sqrt2 - 1 - i}{2\sqrt2}\,|1\rangle.
\end{aligned}$$

Xác suất đo $|0\rangle$ (dùng $|a+bi|^2 = a^2+b^2$ với tử $= (\sqrt2+1) + i$):
$$P(|0\rangle) = \left|\frac{\sqrt2+1+i}{2\sqrt2}\right|^2
= \frac{(\sqrt2+1)^2 + 1^2}{8} = \frac{4 + 2\sqrt2}{8}
= \frac12 + \frac1{2\sqrt2} \approx 0.8536,$$
và $P(|1\rangle) \approx 0.1464$.

**Pitfall.** Bước $T$ chỉ nhân $e^{i\pi/4}$ vào **thành phần $|1\rangle$**,
không phải cả state. Lỗi phổ biến: nhân vào cả $|0\rangle$.

---

## 📍 Cell 1 — Qiskit Simulation (xác minh)

**Nội dung.** Code dựng đúng mạch trên, chạy 10 000 shot, in xác suất:

```python
import numpy as np
from qiskit import QuantumCircuit
from qiskit.primitives.sampler import Sampler

qc0 = QuantumCircuit(1)   # 1 qubit, mặc định |0>
qc0.h(0)                  # H
qc0.p(np.pi/4, 0)         # P(pi/4) = T
qc0.h(0)                  # H
qc_measured = qc0.measure_all(inplace=False)

sampler = Sampler()
job = sampler.run(qc_measured, shots=10000)
result = job.result()
print(result.quasi_dists[0])
```

**Output thực tế:**
```
 > Probability distribution: Probability of |0> : 0.8525  Probability of |1> : 0.1475
```
Circuit diagram in ra: `q —[H]—[P π/4]—[H]—[measure]`.

**Khớp lý thuyết.** Derive cho $0.8536$, mô phỏng cho $0.8525$ — lệch
$\sim0.001$, đúng kỳ vọng: với $N = 10^4$ shot, standard error
$\approx \sqrt{p(1-p)/N} \approx 0.0035$.

**Map code ↔ lý thuyết:**

| Qiskit | Lý thuyết |
|---|---|
| `QuantumCircuit(1)` | 1 qubit, init $|0\rangle$ |
| `qc0.h(0)` | $H$ |
| `qc0.p(np.pi/4, 0)` | $P(\pi/4) = T$ |
| `measure_all` | thêm đo, trả mạch mới |
| `Sampler().run(..., shots=10000)` | 10 000 shot mô phỏng |

**Câu hỏi tự kiểm tra.** Thay $T$ bằng $Z = P(\pi)$ thì $P(|0\rangle) = ?$
<details><summary>Đáp</summary>
Có identity $HZH = X$. Nên `H → Z → H` trên $|0\rangle$ ra $X|0\rangle = |1\rangle$
→ $P(|0\rangle) = 0$.
</details>

---

## How to actually run this

**Read order**: trên xuống, không nhảy cóc — lý thuyết build theo chuỗi
nhân quả, bỏ một mục là hổng phần sau.

**Time**: 60–90 phút nếu lần đầu gặp bra-ket; 30 phút nếu đã quen linear
algebra phức.

**Hardest part:**
1. **Derivation $HTH|0\rangle$** — đại số phức cồng kềnh. Tự làm lại bằng
   tay một lần, đừng chỉ đọc.
2. **Vì sao phase chỉ "hiện ra" sau Hadamard** — điểm phân biệt
   quantum vs classical đầu tiên. Chưa thấy "wow" thì derive lại Example 1
   với $\theta = 0$ vs $\pi/4$ vs $\pi$, so xác suất.

**Sau khi xong:**
- Xem video lectures cùng tuần (Single Qubit Quantum Systems) để thêm
  intuition.
- Thử thay $T$ bằng gate khác trong code, xem xác suất đổi.
- Chỉ sang notebook multi-qubit / tensor product khi đã thoải mái mọi
  anchor trên.

*(Reading material, không có bài nộp → không cần commit gì sau khi học.)*
