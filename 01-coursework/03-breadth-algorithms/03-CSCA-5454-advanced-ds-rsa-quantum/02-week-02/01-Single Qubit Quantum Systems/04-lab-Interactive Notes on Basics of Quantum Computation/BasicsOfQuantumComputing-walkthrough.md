# Walkthrough — Basics of Quantum Computing

Open side-by-side với `BasicsOfQuantumComputing.ipynb`. Notebook chỉ có
**2 cells**: một markdown cell khổng lồ (Cell 0) chứa toàn bộ lý thuyết,
và một code cell (Cell 1) chạy mạch Qiskit đầu tiên. Walkthrough này
bám theo các `##` subsection trong Cell 0 để dễ scroll theo.

---

## Big picture (đọc trước, 2 phút)

Đây là **first principles** của quantum computing — không phải một bài
"how qubits work in physics", mà là **một ngôn ngữ toán** để mô tả qubit:
vector unit trong không gian Hilbert 2-chiều với entries phức.

Đến cuối notebook bạn phải làm được:

1. Viết một qubit dưới dạng $\alpha|0\rangle + \beta|1\rangle$ và check
   normalization $|\alpha|^2 + |\beta|^2 = 1$.
2. Tính xác suất measurement collapse (chính là $|\alpha|^2, |\beta|^2$).
3. Áp dụng 3 gate cơ bản: **Hadamard $H$**, **NOT $X$**, **Phase $P(\theta)$**
   — cả ở dạng ket lẫn dạng ma trận $2\times 2$.
4. Verify một ma trận có unitary không bằng $U^\dagger U = I$.
5. Đọc hiểu mạch Qiskit đơn-qubit cuối bài: `H → T → H → measure`.

Tone của notebook: notes-style, **không có graded exercise** — có vài
chỗ "verify that…" nhưng chỉ là warm-up. Tự do derive đầy đủ trong đầu.

---

## 📍 Cell 0 § Intro + Classical/Quantum Computer

**Ngữ cảnh**: Setup motivational. Computer cổ điển map bit vào điện áp
(>2.5V = 1, <2.3V = 0), gate là transistor. Quantum computer cũng map
$0, 1$ vào physical states (vd. trapped ion Ytterbium), nhưng có thêm
**superposition** + **measurement collapse**.

**Key idea**: 1 qubit có thể "đồng thời" là 0 và 1; $n$ qubit "đồng thời"
ở $2^n$ trạng thái → tiềm năng song song mũ. Nhưng khi đo thì collapse,
chỉ đọc được 1 outcome → đây là **constraint trung tâm** của thiết kế
thuật toán quantum.

**Pitfall**: Đừng nghĩ qubit "thực sự là cả 0 và 1 cùng lúc" theo nghĩa
ngây thơ. Sau này khi quen với ket, hiểu đúng hơn: state vector của qubit
là một vector phức 2-chiều — "cùng lúc 0 và 1" chỉ là cách diễn nôm.

---

## 📍 Cell 0 § Recall: Complex Numbers

**Ngữ cảnh**: Quick refresher trước khi nhảy vào ket. Skip nhanh nếu đã
quen.

**Cheat sheet** (nhớ 3 cái này là đủ cho notebook):

- $z = a + ib$, modulus $|z| = \sqrt{a^2 + b^2}$, conjugate $\bar{z} = a - ib$.
- $|z|^2 = z \bar{z} = a^2 + b^2$ — **dùng cực nhiều** để tính xác suất.
- Dạng polar: $z = r e^{i\varphi}$ với $r = |z|, \varphi = \arg(z)$.

**Trick**: Khi gặp $\beta = \frac{1+i}{2\sqrt{2}}$ ở dưới, tính $|\beta|^2$ là
$\frac{|1+i|^2}{8} = \frac{1^2+1^2}{8} = \frac{1}{4}$. Không cần khai
triển nhân tay.

---

## 📍 Cell 0 § Recall: Vectors and Dot Products

**Ngữ cảnh**: Vector phức + inner product có **conjugate** ở bên trái.

**Key idea**: $\vec{a} \cdot \vec{b} = \sum_i \overline{a_i} b_i$ — khác
real-vector ở chỗ phải conjugate $a_i$. Lý do: muốn $\vec{a} \cdot \vec{a}$
luôn là số thực không-âm ($= \sum |a_i|^2$), để định nghĩa norm tử tế.

**Pitfall**: Inner product **không đối xứng** trong trường phức:
$\vec{a} \cdot \vec{b} = \overline{\vec{b} \cdot \vec{a}}$. Đảo thứ tự
thì conjugate cả kết quả. Notation $\langle \varphi | \psi \rangle$ ở dưới có
quy ước "bra trái conjugate, ket phải nguyên".

---

## 📍 Cell 0 § Qubit (định nghĩa ket)

**Ngữ cảnh**: Notation đổi từ $\vec{a}$ sang $|\varphi\rangle$ (ket).
Về mặt toán **giống hệt** column vector phức, chỉ là cách viết.

**Key idea**:

- $|\varphi\rangle$ = column vector.
- $\langle \varphi | \psi \rangle$ = inner product (bra-ket pairing).
- Qubit **luôn là unit vector**: $\langle \varphi | \varphi \rangle = 1$.

**Trick**: Khi đọc $\langle \varphi | \psi \rangle$, hình dung $\langle \varphi|$ là
row-vector đã conjugate-transpose của $|\varphi\rangle$, rồi nhân với
$|\psi\rangle$ kiểu ma trận. Tức là $\langle \varphi| = |\varphi\rangle^\dagger$.

---

## 📍 Cell 0 § Pure States + Superposition

**Ngữ cảnh**: Định nghĩa $|0\rangle, |1\rangle$ — hai pure state, vuông góc
nhau $\langle 0 | 1 \rangle = 0$. Mọi qubit là combination $\alpha|0\rangle + \beta|1\rangle$.

**Key idea**: Constraint duy nhất trên $(\alpha, \beta)$ là
$|\alpha|^2 + |\beta|^2 = 1$. Không yêu cầu real, không yêu cầu positive
— **chúng là số phức**, miễn modulus bình phương cộng lại bằng 1.

**Vì sao constraint này quan trọng?** Vì $|\alpha|^2, |\beta|^2$ sẽ là
xác suất khi đo. Tổng xác suất = 1 → norm = 1. Đây là cây cầu **physics
↔ math** của toàn bộ quantum mechanics.

---

## 📍 Cell 0 § Measurement

**Ngữ cảnh**: Đây là **postulate**, không phải định lý — không derive
được, mà phải accept.

**Key idea (Born rule)**: Khi đo $|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle$
trong basis $\{|0\rangle, |1\rangle\}$:

- Outcome $|0\rangle$ với xác suất $|\alpha|^2$.
- Outcome $|1\rangle$ với xác suất $|\beta|^2$.
- State **collapse** về outcome — đo lần nữa cũng ra cùng kết quả.

**Câu hỏi tự kiểm tra**: với $|\phi\rangle = \frac{\sqrt{3}}{2}|0\rangle -
\frac{1+i}{2\sqrt{2}}|1\rangle$ (ví dụ thứ 3 trong notebook), check
$|\alpha|^2 + |\beta|^2 = \frac{3}{4} + \frac{1}{4} = 1$ ✓. Xác suất ra
$|0\rangle$ là $3/4$, ra $|1\rangle$ là $1/4$.

**Pitfall**: Dấu $-$ và phase $i$ trước $\beta$ **không ảnh hưởng** xác
suất — chúng biến mất khi lấy $|\beta|^2$. Phase chỉ "phát huy tác dụng"
sau khi áp một gate khác (interference), không lúc đo trực tiếp.

---

## 📍 Cell 0 § Quantum Operations on Qubits (động cơ unitary)

**Ngữ cảnh**: Trước khi liệt kê gate, notebook giải thích **vì sao** gate
phải unitary. Đây là chỗ dễ skip nhưng đáng đọc kỹ.

**Key idea (chain of reasoning)**:

1. Gate $U$ là **linear** → đủ để định nghĩa $U$ trên 2 basis $|0\rangle, |1\rangle$.
   Mọi superposition khác tự suy ra theo linearity.
2. Output $U|\varphi\rangle$ phải vẫn là qubit hợp lệ → norm = 1 →
   $U|0\rangle, U|1\rangle$ phải có norm 1.
3. Hơn nữa $U|0\rangle, U|1\rangle$ phải **vẫn vuông góc** (orthogonal) —
   nếu không thì sẽ có trộn-lẫn xác suất kì lạ.
4. (1) + (2) + (3) ⟹ $U$ là **unitary**: $U^\dagger U = I$.

**Trick**: Cách nhớ — unitary = "rotation/reflection trong không gian
phức". Nó giữ nguyên geometry (length + angle), chỉ xoay/lật.

---

## 📍 Cell 0 § Example 1 — Hadamard Gate $H$

**Ngữ cảnh**: Gate **quan trọng nhất** trong quantum computing. Tạo
superposition đều từ pure state.

**Cần thuộc lòng**:

$$ H|0\rangle = |+\rangle = \tfrac{1}{\sqrt{2}}(|0\rangle+|1\rangle), \quad
   H|1\rangle = |-\rangle = \tfrac{1}{\sqrt{2}}(|0\rangle-|1\rangle) $$

Ma trận:

$$ H = \frac{1}{\sqrt{2}}\begin{pmatrix}1 & 1 \\ 1 & -1\end{pmatrix} $$

**Tính chất ngầm rất hay**: $H = H^\dagger$ và $H^2 = I$ → $H$ là **chính
nghịch đảo của mình**. Áp $H$ hai lần liên tiếp = không làm gì. Đây là
chỗ Example 1 ở Cell 1 lợi dụng — sandwich `H ... H` đảo ngược tác dụng
Hadamard, nhưng giữa hai lớp đó có $T$ chen vào làm "lệch" pha, nên
kết quả không trùng input.

**Pitfall**: Notation $|+\rangle, |-\rangle$ chỉ là **tên**, không có ý nghĩa
"+/−" gì khác. Notebook nhấn mạnh ý này — có thể gọi là $|\varphi\rangle$
cũng được.

---

## 📍 Cell 0 § Example 2 — Quantum NOT Gate $X$

**Ngữ cảnh**: Gate đơn giản nhất, classical-analog.

**Key idea**: $X$ **swap** $|0\rangle \leftrightarrow |1\rangle$. Ma trận là
Pauli-X:

$$ X = \begin{pmatrix}0 & 1 \\ 1 & 0\end{pmatrix} $$

Trên superposition: $X(\alpha|0\rangle + \beta|1\rangle) = \beta|0\rangle +
\alpha|1\rangle$ — chỉ hoán đổi coefficient.

**Câu hỏi tự kiểm tra**: $X$ có self-inverse không? ($X^2 = ?$) Tự nhân
ma trận thử, sẽ ra $I$.

---

## 📍 Cell 0 § Example 3 — Phase Gate $P(\theta)$

**Ngữ cảnh**: Gate "nhân pha" — gate đầu tiên thực sự dùng tính phức.

**Key idea**:

$$ P(\theta)|0\rangle = |0\rangle, \quad P(\theta)|1\rangle = e^{i\theta}|1\rangle $$

$$ P(\theta) = \begin{pmatrix}1 & 0 \\ 0 & e^{i\theta}\end{pmatrix} $$

Chỉ tác động lên thành phần $|1\rangle$, "xoay pha" nó đi $\theta$ radian.
Thành phần $|0\rangle$ không đổi.

**Quan trọng**: Áp $P(\theta)$ rồi đo ngay → **không thay đổi xác suất**
vì $|e^{i\theta}|^2 = 1$. Phase chỉ hiện ra khi gate sau đó (như $H$)
"mix" thành phần $|1\rangle$ với $|0\rangle$ → interference.

**Special cases cần biết**:
- $T = P(\pi/4)$ — gate-T, sẽ dùng ở Cell 1.
- $S = P(\pi/2)$.
- $Z = P(\pi)$ — Pauli-Z, đổi dấu $|1\rangle$.

---

## 📍 Cell 0 § Unitary Matrices (formalism)

**Ngữ cảnh**: Đóng gói các quan sát ở trên thành điều kiện ma trận.

**Key idea**:

- Mọi gate qubit ↔ một ma trận $2\times 2$ phức $U$.
- Cột 1 của $U$ = $U|0\rangle$, cột 2 = $U|1\rangle$.
- Áp gate = nhân ma trận: $\binom{\alpha'}{\beta'} = U \binom{\alpha}{\beta}$.
- Test unitary: $U^\dagger U = I$ với $U^\dagger$ = conjugate-transpose.

**Trick check nhanh unitary**: 2 cột của $U$ phải là 2 vector phức
orthonormal. Tức là (a) mỗi cột có norm 1, (b) inner product của 2 cột
bằng 0. Nhanh hơn nhân ma trận $U^\dagger U$.

**Verify warm-ups** (notebook đề nghị 3 cái — đều nhẹ nhàng):

- $H$ unitary: notebook làm sẵn rồi.
- $T = P(\pi/4) = \text{diag}(1, \tfrac{1+i}{\sqrt{2}})$ unitary?
  - Cột 1: $(1, 0)^T$, norm 1 ✓.
  - Cột 2: $(0, \tfrac{1+i}{\sqrt{2}})^T$, norm = $|\tfrac{1+i}{\sqrt{2}}|
    = \sqrt{2}/\sqrt{2} = 1$ ✓.
  - Inner product = 0 (cột 1 chỉ có entry đầu, cột 2 chỉ có entry sau) ✓.
- $X$ unitary: 2 cột là $(0,1)^T$ và $(1,0)^T$ — basis chuẩn đảo thứ tự,
  hiển nhiên orthonormal.

---

## 📍 Cell 0 § Computing with Single Qubit — Example 1 (derivation)

**Ngữ cảnh**: Notebook làm bằng tay cùng một mạch mà Cell 1 sẽ chạy ngay
sau đó. Mục tiêu là khớp **derivation lý thuyết** với **kết quả mô phỏng**.

**Mạch**: $|0\rangle \xrightarrow{H} \xrightarrow{T} \xrightarrow{H}$ measure.

**Tính bằng tay step-by-step** (theo notebook):

1. $H|0\rangle = \tfrac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$.
2. $T$ áp lên: $\tfrac{1}{\sqrt{2}}(|0\rangle + e^{i\pi/4}|1\rangle) =
   \tfrac{1}{\sqrt{2}}|0\rangle + \tfrac{1+i}{2}|1\rangle$.
   (vì $e^{i\pi/4} = \tfrac{1+i}{\sqrt{2}}$, nhân với $1/\sqrt{2}$ ngoài
   thành $\tfrac{1+i}{2}$).
3. $H$ lại: trộn $|0\rangle, |1\rangle$ ra $|+\rangle, |-\rangle$. Kết quả cuối:

   $$ |\psi\rangle = \tfrac{\sqrt{2} + 1 + i}{2\sqrt{2}}|0\rangle +
                   \tfrac{\sqrt{2} - 1 - i}{2\sqrt{2}}|1\rangle $$

4. Xác suất đo $|0\rangle$ = $\left|\tfrac{\sqrt{2}+1+i}{2\sqrt{2}}\right|^2
   = \tfrac{(\sqrt{2}+1)^2 + 1^2}{8} = \tfrac{4 + 2\sqrt{2}}{8} =
   \tfrac{1}{2} + \tfrac{1}{2\sqrt{2}} \approx 0.8536$.

**Trick** cho bước 4: $|a+bi|^2 = a^2 + b^2$. Tử $\sqrt{2} + 1 + i$ có
real part = $\sqrt{2}+1$, imag part = $1$.

**Pitfall**: Đừng quên bước 2 — gate $T$ chỉ nhân pha **thành phần
$|1\rangle$**, không phải toàn bộ state. Sai sót phổ biến: nhân $e^{i\pi/4}$
vào cả $|0\rangle$.

---

## 📍 Cell 1 — Qiskit simulation

**Ngữ cảnh**: Triển khai mạch trên trong Qiskit, chạy 10,000 shot, in
xác suất. Mục tiêu là **xác minh** derivation tay ở trên khớp với mô
phỏng.

**Đọc code map sang lý thuyết**:

| Qiskit call | Lý thuyết |
|---|---|
| `QuantumCircuit(1)` | tạo 1 qubit, mặc định $|0\rangle$ |
| `qc0.h(0)` | $H$ trên qubit 0 |
| `qc0.p(np.pi/4, 0)` | $P(\pi/4) = T$ |
| `qc0.h(0)` | $H$ lần 2 |
| `measure_all(inplace=False)` | thêm measurement, trả mạch mới |
| `Sampler().run(..., shots=10000)` | chạy 10,000 simulated shots |

**Kết quả mong đợi**: $P(|0\rangle) \approx 0.8536$, $P(|1\rangle) \approx 0.1464$.
Output thực tế trong notebook: `0.8525, 0.1475` — sai số ~0.001, đúng
như kỳ vọng với 10k shot (standard error $\sim \sqrt{p(1-p)/N} \approx 0.0035$).

**Checklist khi đọc code**:
- [ ] Hiểu vì sao `qc0.p(np.pi/4, 0)` là $T$, không phải $S$ hay $Z$.
- [ ] Biết `shots=10000` ảnh hưởng độ chính xác như nào (giảm shot →
      sai số tăng theo $1/\sqrt{N}$).
- [ ] Đọc được circuit diagram in ra (H box → P($\pi/4$) box → H box →
      meter symbol).

**Câu hỏi tự kiểm tra**: Nếu thay $T$ bằng $Z = P(\pi)$ thì xác suất
$|0\rangle$ ra bao nhiêu?

<details>
<summary>Hint</summary>

$HZH = X$ (identity nổi tiếng). Nên `H → Z → H → measure` trên $|0\rangle$
sẽ luôn ra $|1\rangle$ → $P(|0\rangle) = 0$.
</details>

---

## How to actually run this

**Read order**: từ trên xuống, không nhảy cóc. Cell 0 build lý thuyết
theo chuỗi nhân quả; bỏ qua một mục là hổng cả phần sau.

**Time estimate**: 60–90 phút nếu là lần đầu gặp bra-ket. 30 phút nếu
đã quen từ linear algebra phức.

**Hardest part**: 
1. Đoạn **derivation Example 1** ở cuối Cell 0 — đại số phức cồng kềnh.
   Tự làm lại bằng tay từ đầu một lần, đừng chỉ đọc.
2. Hiểu **vì sao phase mỗi pha** chỉ "hiện ra" sau khi qua Hadamard.
   Đây là điểm phân biệt quantum vs classical đầu tiên — nếu chưa
   thấy "wow" thì làm lại Example 1 với $\theta = 0$ vs $\theta = \pi/4$
   vs $\theta = \pi$, so sánh xác suất.

**Commit**: notebook này là reading material, không có exercise nộp →
không cần commit gì sau khi học. Nếu muốn ghi chú gì riêng, làm file
`notes.md` cùng folder.

**Sau khi xong, nên làm gì tiếp**:
- Quay lại video lectures cùng tuần (Single Qubit Quantum Systems) —
  notebook này là tham chiếu, video giải thích thêm intuition.
- Try thay $T$ bằng các gate khác trong Cell 1, xem xác suất đổi ra sao.
- Sang notebook tiếp theo (multi-qubit / tensor product) chỉ khi đã
  thoải mái với mọi anchor trên.
