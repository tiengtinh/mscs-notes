# Study Guide — Basics of Quantum Computing

Self-contained: đọc từ trên xuống là **xong nội dung**, không cần mở
notebook. Mỗi block có 3 lớp: **giải thích** (giọng mình) → **active**
(intuition/pitfall/tự kiểm tra) → **Nguyên văn** (đúng chữ source, để mở
notebook sau không bị bất ngờ). Source: `BasicsOfQuantumComputing.ipynb`
(Cell 0 lý thuyết, Cell 1 code Qiskit).

---

## Big picture (đọc trước, 2 phút)

Đây là **first principles** của quantum computing — không phải "qubit hoạt
động thế nào về vật lý", mà là **ngôn ngữ toán** để mô tả qubit: một
**unit vector phức 2 chiều**.

Đọc xong làm được:

1. Viết qubit dạng $\alpha|0\rangle + \beta|1\rangle$, check chuẩn hoá
   $|\alpha|^2 + |\beta|^2 = 1$.
2. Tính xác suất measurement collapse ($=|\alpha|^2, |\beta|^2$ — Born rule).
3. Áp 3 gate: **Hadamard $H$**, **NOT $X$**, **Phase $P(\theta)$** — cả ket
   lẫn ma trận $2\times2$.
4. Verify ma trận unitary bằng $U^\dagger U = I$.
5. Tự tay derive mạch `H → T → H → measure` và khớp mô phỏng Qiskit
   ($P(|0\rangle)\approx 0.8536$).

Bài **notes-style, không có bài chấm điểm** — vài chỗ "verify that…" chỉ là
warm-up.

---

## 📍 Cell 0 § Classical vs Quantum Computer

**Nội dung.** Máy cổ điển map bit vào trạng thái vật lý: điện áp
$V \ge 2.5\text{V}$ = `1`, $V < 2.3\text{V}$ = `0`; gate (AND/OR/NOT/NAND/NOR)
dựng từ transistor, memory từ flip-flop. Máy quantum cũng map `0/1` vào
trạng thái vật lý (vd. ion Ytterbium bị bẫy trong trường điện từ dao động,
làm lạnh về ground state = $0$; điều khiển bằng xung laser), nhưng vận hành
ở điều kiện áp dụng cơ học lượng tử, nên có 2 tính chất máy cổ điển không có:

- **Superposition**: 1 qubit "đồng thời" 0 và 1; $n$ qubit đồng thời ở $2^n$
  trạng thái → thao tác song song trên cả $2^n$ → song song mũ.
- **Measurement collapse**: khi *đọc* state, superposition **sụp** về 1
  trạng thái → chỉ đọc được 1 trong $2^n$ outcome mỗi lần.

**Key idea.** Cặp "song song mũ nhưng đọc ra chỉ 1" là **constraint trung
tâm** — thuật toán quantum phải khéo dồn xác suất vào đáp án đúng *trước
khi* đo.

**Pitfall.** Đừng hiểu "qubit thật sự là cả 0 và 1" ngây thơ. Đúng hơn:
state là vector phức 2 chiều; "đồng thời 0 và 1" chỉ là cách diễn nôm.

> **Nguyên văn:**
>
> **Classical Digital Computer**
>
> In a modern computer, we have microprocessors that are capable of carrying
> out assembly language instructions. Inside the microprocessor, we have many
> digital logic circuits that manipulate information in the form of 1s and 0s
> to carry out the instructions. However, these 1s and 0s are themselves
> interpreted as physical states. For digital logic, high voltage in a wire
> $V \geq 2.5 \text{volts}$ is considered a $1$ and low voltage
> $V < 2.3 \text{volts}$ is mapped to a $0$. Then computations are carried
> out by logical gates such as AND, OR, NOT, NAND, NOR that are constructed
> using transistors. Memory is implemented using special circuits called
> `Flip-Flops`.
>
> **Quantum Computer**
>
> Quantum computers also map information in the form of $0$s and $1$s to
> states of a system. However, these systems tend to be operated at
> conditions where the laws of quantum mechanics apply.
>
> *Note: Strictly speaking quantum mechanical principles apply for all
> systems. However, for systems with large numbers of particles at room
> temperature, the behavior of individual particles aggregate into a
> system-wide behavior that is modeled by the equations of classical physics
> such as Newton's laws or Maxwell's equations.*
>
> For example, a trapped ion quantum computer (Cf. https://ionq.com/technology)
> is built by trapping ions of an element such as Ytterbium (Yb) in a rapidly
> oscillating electromagnetic field that keeps the ions stationary in space.
> The ions are also "cooled" so that they are in a known ground state. This is
> interpreted as a $0$. The trapped ion can be in a different state that is
> interpreted as a $1$. States of the ion can be manipulated using Laser
> pulses of precise frequency and durations. However, such a computer
> exhibits quantum phenomena that classical computers do not. Roughly, the
> most attractive features of quantum computing systems are as follows:
>
> - The system can be placed in a _super-position_ of states. I.e, it can be
>   in one of many states at the same time. For example, an individual bit can
>   at the same time be both a $0$ and a $1$! A system with $n$ quantum bits
>   can simultaneously be in one of $2^n$ states, corresponding to all
>   possible values that the $n$ bits can take.
>     - When a system is in a super-position of states, we can perform certain
>       operations on all the states in the super-position in parallel. This
>       kind of parallelism can perform exponentially many computations in one
>       step.
> - However, if we attempted to read (measure) the state of the system, the
>   super-position collapses and the system is now in just a single state.
>     - This places a limitation on how we can exploit quantum parallelism
>       since even though a superposition can be in $2^n$ states at the same
>       time, we can only read off one of them at any one time.
> - Quantum algorithms are designed to cleverly exploit the properties of
>   quantum systems to achieve speedups over what is possible using classical
>   computers.

---

## 📍 Cell 0 § Recall: Complex Numbers

*Trước khi mô tả qubit bằng toán, cần 2 mảnh nền: số phức (mục này) và
vector phức (mục sau). Quen rồi thì lướt nhanh.*

**Nội dung.** Số phức $z = a + ib$ với $i = \sqrt{-1}$:

- Modulus: $|z| = \sqrt{a^2 + b^2}$. Argument (phase): $\arg(z) = \tan^{-1}(b/a)$.
- Conjugate: $\bar z = a - ib$. Quan trọng: $|z|^2 = z\bar z = a^2 + b^2$.
- Nhân: $z_1 z_2 = (a_1a_2 - b_1b_2) + i(a_1b_2 + a_2b_1)$.
- Nghịch đảo: $\tfrac1{z_1} = \tfrac{a_1 - ib_1}{a_1^2 + b_1^2}$ (nếu mẫu $\ne 0$).
- Polar: $z = r\cos\varphi + i\,r\sin\varphi = r e^{i\varphi}$ với $r = |z|$,
  $\varphi = \arg(z)$.

**Trick (dùng cực nhiều).** Tính xác suất luôn cần $|z|^2$, **không** cần
khai triển $z$. Vd. $\beta = \frac{1+i}{2\sqrt2}$:
$$|\beta|^2 = \frac{|1+i|^2}{(2\sqrt2)^2} = \frac{1^2+1^2}{8} = \frac14.$$

> **Nguyên văn:**
>
> It is useful to quickly recall properties of complex numbers. Please refer
> to these notes: https://web.stanford.edu/~boyd/ee102/complex-primer.pdf
>
> - The number $i = \sqrt{-1}$ is an imaginary square root of $-1$.
> - A complex number can be written as $a + ib$ where $a, b$ are the real and
>   imaginary parts, respectively.
> - The modulus of a complex number $z = a + ib$ is given by
>   $|z| = \sqrt{a^2 + b^2}$ and the argument (phase) is given by
>   $\mathsf{arg}(z) = \tan^{-1}(\frac{b}{a})$.
> - The conjugate of complex number $z = a + ib$ is given by
>   $\overline{z} = a - ib$.
> - For two complex numbers $z_1 = a_1 + i b_1$ and $z_2 = a_2 + i b_2$, we
>   have $z_1 + z_2 = (a_1 + a_2) + i (b_1 + b_2)$ and
>   $z_1 z_2 = (a_1 a_2 - b_1 b_2) + i (a_2 b_1 + a_1 b_2)$. Finally, we can
>   reciprocate a complex number as
>   $\frac{1}{z_1} = \frac{(a_1 - i b_1)}{a_1^2 + b_1^2}$, provided
>   $a_1^2 + b_1^2 \not= 0$.
> - A complex number $z$ with modulus $r$ and argument $\varphi$ can be
>   written equivalently as: $z = r \cos(\varphi) + i r \sin(\varphi) = r e^{i \varphi}$.

---

## 📍 Cell 0 § Recall: Vectors & Dot Products

**Nội dung.** Với 2 vector phức $\vec a, \vec b \in \mathbb{C}^n$, inner
product có **conjugate ở bên trái**:
$$\vec a \cdot \vec b = \sum_{i=1}^n \overline{a_i}\, b_i.$$

- Norm: $\|\vec a\| = \sqrt{\vec a \cdot \vec a} = \sqrt{\sum_i |a_i|^2}$
  (luôn thực, không âm — đó là *lý do* phải conjugate).
- **Unit vector**: $\|\vec a\| = 1$.
- Góc: $\cos\theta = \frac{\vec a\cdot\vec b}{\|\vec a\|\,\|\vec b\|}$.
- **Orthogonal**: $\vec a \cdot \vec b = 0$.

**Pitfall.** Inner product phức **không đối xứng**:
$\vec a\cdot\vec b = \overline{\vec b\cdot\vec a}$. Đảo thứ tự thì conjugate
kết quả.

> **Nguyên văn:**
>
> Suppose we have two vectors of complex numbers $\vec{a} = (a_1, a_2, \ldots, a_n)^T$
> and $\vec{b} = (b_1, b_2, \ldots, b_n)^T$ then we define their _dot product_
> or _inner product_ as $\vec{a} \cdot \vec{b} = \sum_{i=1}^n \overline{a_i} b_i$
> wherein $\overline{a_i}$ denotes the complex conjugate of $a_i$. Recall the
> following fact about vectors:
>
> - The norm of the vector $\vec{a}$ (which is simply a measure of its
>   "length") is the square root of its dot product with itself
>   $||\vec{a}|| = \sqrt{\vec{a} \cdot \vec{a}} = \sqrt{\sum_{i=1}^n |a_i|^2}$.
> - A vector is called a _unit vector_ if it has norm $1$: $||\vec{a}|| = 1$.
> - The angle $\theta$ between two vectors $\vec{a}, \vec{b}$ satisfies
>   $\cos(\theta) = \frac{\vec{a} \cdot \vec{b}}{||\vec{a}|| ||\vec{b}||}$.
> - In particular, two vectors are orthogonal if $\vec{a} \cdot \vec{b} = 0$.
>   I.e, the angle between them is $90^{\circ}$.

---

## 📍 Cell 0 § Qubit (ket notation)

*Có nền số phức + vector phức rồi → giờ đặt tên qubit theo ngôn ngữ vector.*

**Nội dung.** Ký hiệu $|\varphi\rangle$ ("ket phi") = trạng thái $\varphi$,
về mặt toán là **column vector phức** (chính xác là phần tử không gian
Hilbert, nhưng coi như column vector là đủ). Inner product 2 state viết là
$\langle\varphi|\psi\rangle$ ("quantum bracket"). Norm $= \sqrt{\langle\varphi|\varphi\rangle}$.

- **Mọi qubit là unit vector**: $\sqrt{\langle\varphi|\varphi\rangle} = 1$.

**Trick.** $\langle\varphi|$ (bra) = conjugate-transpose của $|\varphi\rangle$:
$\langle\varphi| = |\varphi\rangle^\dagger$. Nên $\langle\varphi|\psi\rangle$
= nhân row-vector (đã conjugate) với column-vector, đúng kiểu ma trận.

> **Nguyên văn:**
>
> A _qubit_ is a quantum bit. In quantum computing, we will use the notation
> $|\varphi\rangle$ (pronounced _ket_ phi) to describe a system that is in
> some state $\varphi$.
>
> $|\varphi\rangle$ is a (possibly infinite dimensional) vector whose entries
> describe the aspects of the state $\varphi$ that we may care about. We will
> not worry about what these aspects are. Technically, $|\varphi\rangle$
> belongs to a separable Hilbert space. But for our purposes, we could think
> of it as a column vector with complex number entries.
>
> Given two quantum states $|\varphi\rangle$ and $|\psi\rangle$, their inner
> product is written as $\langle\varphi|\psi\rangle$. In quantum physics, this
> is called the "quantum bracket". The norm is given by
> $\sqrt{\langle\varphi|\varphi\rangle}$.
>
> - All qubits are unit vectors in the Hilbert space:
>   $\sqrt{\langle\varphi|\varphi\rangle} = 1$.

---

## 📍 Cell 0 § Pure States + Superposition

**Nội dung.** Hai **pure state** $|0\rangle, |1\rangle$ (ứng với bit 0, 1) là
**orthogonal**: $\langle 0|1\rangle = \langle 1|0\rangle = 0$. Chúng là
basis. Qubit tổng quát là superposition:
$$|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle, \qquad |\alpha|^2 + |\beta|^2 = 1.$$
Ràng buộc đó đúng là điều kiện norm:
$\langle\varphi|\varphi\rangle = |\alpha|^2 + |\beta|^2 = 1$.

**Key idea.** $\alpha,\beta$ là **số phức bất kỳ**, không cần thực/dương —
chỉ cần tổng modulus-bình-phương = 1. Lý do: $|\alpha|^2, |\beta|^2$ sắp tới
là **xác suất**, tổng phải = 1. Đây là cầu nối **physics ↔ math** của QM.

> **Nguyên văn:**
>
> **Pure States.** We will assume that there are two orthogonal states
> $|0\rangle$ that is the state corresponding to the bit $0$ and $|1\rangle$
> which is the state corresponding to the bit $1$. We call $|0\rangle,
> |1\rangle$ as the pure states of a single qubit.
>
> - $|0\rangle$ and $|1\rangle$ are orthogonal:
>   $\langle 0|1\rangle = \langle 1|0\rangle = 0$.
>
> We will call $|0\rangle, |1\rangle$ the basis vectors.
>
> **Superposition/Mixed States.** In general, a single qubit quantum system
> can be written as the super position of two pure (basis) states:
> $$|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle$$
> wherein we require $|\alpha|^2 + |\beta|^2 = 1$. This ensures that the norm
> $\langle\varphi|\varphi\rangle = |\alpha|^2 + |\beta|^2 = 1$.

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
   $|\alpha|^2 = \tfrac34$, $|\beta|^2 = \tfrac{|1+i|^2}{8} = \tfrac14$, tổng
   $=1$ ✓. Ra $|0\rangle$ xs $3/4$, $|1\rangle$ xs $1/4$.

**Pitfall.** Dấu $-$ và phase $i$ trước $\beta$ **không** ảnh hưởng xác suất
(biến mất khi lấy $|\beta|^2$). Phase chỉ "phát huy" sau khi áp gate khác
(interference), không khi đo trực tiếp.

> **Nguyên văn:**
>
> At the heart of quantum computing, we will apply operations on qubits to
> transform them from one superposition into another. There are two types of
> operations in quantum computing: (a) measurements; and (b) quantum
> operations. Measurements are somehow considered _destructive_ in that they
> will cause the superposition to collapse to one of its component pure
> states. Quantum operations on the other hand preserve superpositions in a
> manner of speaking, as we will see below.
>
> **Measurement.** When a quantum state $|\varphi\rangle = \alpha|0\rangle +
> \beta|1\rangle$ is measured (for this module, we will always make
> measurements along the basis $|0\rangle, |1\rangle$), it collapses to one of
> the pure (basis) states yielding
> $$|0\rangle\ \text{with probability}\ |\alpha|^2,\ |1\rangle\ \text{with probability}\ |\beta|^2.$$
>
> **Examples.**
>
> - The pure state $|0\rangle$ when measured collapses to the pure state
>   $|0\rangle$ with probability $1$ and the state $|1\rangle$ with
>   probability $0$.
> - Consider the super position $|+\rangle = \frac{1}{\sqrt{2}}|0\rangle +
>   \frac{1}{\sqrt{2}}|1\rangle$. Note here that "+" is the name given to the
>   state: we may as well call it $|\varphi\rangle$ or $|\xi\rangle$ if you
>   prefer your kets to be named with Greek letters.
>     - When measured $|+\rangle$ collapses into $|0\rangle$ with probability
>       $\frac{1}{2}$ or $|1\rangle$ with probability $\frac{1}{2}$.
> - Consider the super position $|\phi\rangle = \frac{\sqrt{3}}{2}|0\rangle -
>   \frac{1+i}{2\sqrt{2}}|1\rangle$. Here $\alpha = \frac{\sqrt{3}}{2}$ and
>   $\beta = \frac{(1+i)}{2\sqrt{2}}$.
>     - When measured it collapses to state $|0\rangle$ with probability
>       $\frac{3}{4} = |\alpha|^2$ and $|1\rangle$ with probability
>       $\frac{1}{4} = |\beta|^2$.

---

## 📍 Cell 0 § Vì sao gate phải Unitary

**Nội dung (chuỗi suy luận).** Gate $U$ biến qubit → qubit. Vì $U$
**linear**, chỉ cần định nghĩa trên basis: $|0'\rangle = U|0\rangle$,
$|1'\rangle = U|1\rangle$; mọi superposition tự suy ra:
$$U(\alpha|0\rangle + \beta|1\rangle) = \alpha|0'\rangle + \beta|1'\rangle.$$
Để output luôn là qubit hợp lệ, cần:
1. $\langle 0'|0'\rangle = 1$ và $\langle 1'|1'\rangle = 1$ (giữ norm), và
2. $\langle 0'|1'\rangle = 0$ (giữ vuông góc).

Hai điều này gộp lại ⟺ $U$ **unitary**: $U^\dagger U = I$.

**Trick nhớ.** Unitary = "xoay/lật trong không gian phức" — giữ nguyên độ
dài và góc, chỉ đổi hướng.

> **Nguyên văn:**
>
> Given a qubit $|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle$, we can
> perform a quantum operation $U$ that transforms it into another qubit
> $|\psi\rangle$. All quantum operators are linear. Therefore, we can define
> any such operation $U$ by first defining it on the bases:
>
> - $|0'\rangle = U|0\rangle$ and $|1'\rangle = U|1\rangle$. If we think of $U$
>   as a "change of basis" operator, it transforms the pure (basis) state
>   $|0\rangle$ into state $|0'\rangle$ and likewise $|1\rangle$ into
>   $|1'\rangle$.
> - Therefore, $U|\varphi\rangle = U(\alpha|0\rangle + \beta|1\rangle) =
>   \alpha U|0\rangle + \beta U|1\rangle = \alpha|0'\rangle + \beta|1'\rangle$.
> - $|0'\rangle$ and $|1'\rangle$ must have norm $1$: $\langle 0'|0'\rangle = 1$
>   and $\langle 1'|1'\rangle = 1$.
> - Finally, $U$ must keep the $90^\circ$ angle between $|0'\rangle$ and
>   $|1'\rangle$: $\langle 0'|1'\rangle = 0$.
>
> All of the conditions above together imply that any quantum operator must be
> _unitary_. We will define this concept more formally in a second. But first
> let's give examples.

---

## 📍 Cell 0 § Example 1 — Hadamard Gate $H$

*Biết gate phải unitary rồi → xem 3 gate cụ thể ($H, X, P$). $H$ trước.*

**Nội dung.** Gate **quan trọng nhất** — tạo superposition đều từ pure state:
$$H|0\rangle = |+\rangle = \tfrac1{\sqrt2}(|0\rangle + |1\rangle), \qquad
  H|1\rangle = |-\rangle = \tfrac1{\sqrt2}(|0\rangle - |1\rangle).$$
Ma trận:
$$H = \frac1{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}.$$

*Check unitary qua bra-ket:* $\langle +|+\rangle = \tfrac12(1+0+0+1) = 1$;
$\langle -|-\rangle = \tfrac12(1+1) = 1$; $\langle +|-\rangle = \tfrac12 - \tfrac12 = 0$ ✓.

*Áp lên state cụ thể* $|\varphi\rangle = \tfrac{\sqrt3}{2}|0\rangle + \tfrac12|1\rangle$:
$$H|\varphi\rangle = \tfrac{\sqrt3}{2}|+\rangle + \tfrac12|-\rangle
= \frac{\sqrt3+1}{2\sqrt2}|0\rangle + \frac{\sqrt3-1}{2\sqrt2}|1\rangle,$$
đo ra $|0\rangle$ xs $\tfrac12 + \tfrac{\sqrt3}{4}$, $|1\rangle$ xs $\tfrac12 - \tfrac{\sqrt3}{4}$.

**Tính chất rất hay.** $H = H^\dagger$ và $H^2 = I$ → $H$ là **nghịch đảo
của chính nó**. Áp $H$ hai lần = không làm gì. Mạch ở Cell 1 lợi dụng: sandwich
`H … H`, chèn $T$ vào giữa làm lệch pha nên kết quả khác input.

**Pitfall.** $|+\rangle, |-\rangle$ chỉ là **tên**, không mang nghĩa "+/−".

> **Nguyên văn:**
>
> The Hadamard gate is a unitary operator $H$ that has the following
> properties:
>
> - $H|0\rangle = |+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$
> - $H|1\rangle = |-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$
>
> Verify that
> $$\langle +|+\rangle = \tfrac12\langle 0|0\rangle + \tfrac12\langle 1|0\rangle + \tfrac12\langle 0|1\rangle + \tfrac12\langle 1|1\rangle = 1,$$
> $$\langle -|-\rangle = \tfrac12\langle 0|0\rangle + \tfrac12\langle 1|1\rangle = 1,$$
> $$\langle +|-\rangle = \tfrac12\langle 0|0\rangle - \tfrac12\langle 1|1\rangle = \tfrac12 - \tfrac12 = 0.$$
> The operator is therefore unitary.
>
> Suppose we had a qubit $|\varphi\rangle = \frac{\sqrt{3}}{2}|0\rangle +
> \frac{1}{2}|1\rangle$ then
> $$\begin{array}{rl}
> H|\varphi\rangle & = \frac{\sqrt{3}}{2} H|0\rangle + \frac{1}{2} H|1\rangle \\
> & = \frac{\sqrt{3}}{2}|+\rangle + \frac{1}{2}|-\rangle \\
> & = \frac{\sqrt{3} + 1}{2\sqrt{2}}|0\rangle + \frac{\sqrt{3} - 1}{2\sqrt{2}}|1\rangle \\
> \end{array}$$
>
> Suppose $|\psi\rangle = H|\varphi\rangle$ then note that measuring
> $|\psi\rangle$ will cause a collapse on to $|0\rangle$ with probability
> $\frac{1}{2} + \frac{\sqrt{3}}{4}$ and $|1\rangle$ with probability
> $\frac{1}{2} - \frac{\sqrt{3}}{4}$.
>
> Note that the Hadamard gate can be written as a matrix
> $$H = \begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} \end{pmatrix}$$
> Such that for any state $|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle$,
> applying the Hadamard gate yields $|\psi\rangle = \alpha'|0\rangle +
> \beta'|1\rangle$ wherein
> $$\begin{pmatrix} \alpha' \\ \beta' \end{pmatrix} = H \times \begin{pmatrix} \alpha \\ \beta \end{pmatrix}.$$

---

## 📍 Cell 0 § Example 2 — Quantum NOT Gate $X$

**Nội dung.** Gate đơn giản nhất, analog của NOT cổ điển — **swap**
$|0\rangle \leftrightarrow |1\rangle$:
$$X|0\rangle = |1\rangle, \quad X|1\rangle = |0\rangle, \qquad
  X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}\ (\text{Pauli-}X).$$
Trên superposition: $X(\alpha|0\rangle + \beta|1\rangle) = \beta|0\rangle + \alpha|1\rangle$.

**Câu hỏi tự kiểm tra.** $X^2 = ?$
<details><summary>Đáp</summary>
$X^2 = I$ — swap hai lần về chỗ cũ → $X$ self-inverse.
</details>

> **Nguyên văn:**
>
> The quantum not-gate is an important gate represented by the unitary
> operator $X$:
>
> - $X|0\rangle = |1\rangle$
> - $X|1\rangle = |0\rangle$
>
> Therefore, $X(\alpha|0\rangle + \beta|1\rangle) = \alpha X|0\rangle +
> \beta X|1\rangle = \alpha|1\rangle + \beta|0\rangle$. The operator is
> represented by the matrix
> $$X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.$$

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

> **Nguyên văn:**
>
> The quantum phase gate applies a "phase" $\theta$ and is defined by the
> unitary operator $P(\theta)$:
>
> - $P(\theta)|0\rangle = |0\rangle$
> - $P(\theta)|1\rangle = e^{i\theta}|1\rangle$.
>
> The operator is represented by the matrix:
> $$P(\theta) = \begin{pmatrix} 1 & 0 \\ 0 & e^{i\theta} \end{pmatrix}.$$

---

## 📍 Cell 0 § Unitary Matrices (formalism)

*Nãy giờ viết gate bằng ket. Giờ đóng gói thành ma trận — dạng code (Qiskit)
thật sự dùng, và cho cách test unitary máy móc.*

**Nội dung.** Mọi gate ↔ ma trận $2\times2$ phức
$U = \begin{pmatrix} U_{11} & U_{12} \\ U_{21} & U_{22} \end{pmatrix}$.

- Cột 1 $= U|0\rangle$, cột 2 $= U|1\rangle$.
- Áp gate = nhân ma trận: $\binom{\alpha'}{\beta'} = U\binom{\alpha}{\beta}$.
- Adjoint $U^\dagger$ = transpose **rồi** conjugate từng entry.
- **Test unitary**: $U^\dagger U = U U^\dagger = I$.

*Worked: $H$ unitary.* $H^\dagger = H$, và
$$H H^\dagger = \frac12\begin{pmatrix} 1\cdot1 + 1\cdot1 & 1\cdot1 - 1\cdot1 \\ 1\cdot1 - 1\cdot1 & 1\cdot1 + 1\cdot1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I\ ✓.$$

**Trick check nhanh** (khỏi nhân ma trận): 2 cột của $U$ phải **orthonormal**
— (a) mỗi cột norm 1, (b) inner product 2 cột $= 0$.

*Worked: 3 warm-up.*
- $T = \text{diag}(1, \tfrac{1+i}{\sqrt2})$: cột 1 $=(1,0)$ norm 1; cột 2
  $=(0,\tfrac{1+i}{\sqrt2})$ norm $= |\tfrac{1+i}{\sqrt2}| = \tfrac{\sqrt2}{\sqrt2} = 1$;
  inner product $= 0$ → unitary ✓.
- $X$: 2 cột $(0,1), (1,0)$ — basis chuẩn đảo chỗ, hiển nhiên orthonormal ✓.

> **Nguyên văn:**
>
> Similarly, for any unitary operator $U$, we can define a unitary matrix with
> complex number entries:
> $$U = \begin{pmatrix} U_{11} & U_{12} \\ U_{21} & U_{22} \end{pmatrix}$$
> such that for any state $|\varphi\rangle = \alpha|0\rangle + \beta|1\rangle$,
> applying the operator $U$ yields $|\psi\rangle = \alpha'|0\rangle +
> \beta'|1\rangle$ wherein
> $$\begin{pmatrix} \alpha' \\ \beta' \end{pmatrix} = U \times \begin{pmatrix} \alpha \\ \beta \end{pmatrix}.$$
>
> The columns of $U$ specify $U|0\rangle$ and $U|1\rangle$:
>
> - $U \times \begin{pmatrix} 1 \\ 0 \end{pmatrix} = \begin{pmatrix} U_{11} \\ U_{21} \end{pmatrix}$.
>   In terms of kets: $U|0\rangle = U_{11}|0\rangle + U_{21}|1\rangle$.
> - $U \times \begin{pmatrix} 0 \\ 1 \end{pmatrix} = \begin{pmatrix} U_{12} \\ U_{22} \end{pmatrix}$.
>   In terms of kets: $U|1\rangle = U_{12}|0\rangle + U_{22}|1\rangle$.
>
> The unitary matrix has the property that $U^\dagger U = U U^\dagger = I$
> wherein $U^{\dagger}$ is called the adjoint matrix of $U$ given by
> transposing $U$ and taking the complex conjugate of all the entries:
> $$U^{\dagger} = \begin{pmatrix} \overline{U}_{11} & \overline{U}_{21} \\ \overline{U}_{12} & \overline{U}_{22} \end{pmatrix}$$
> and $I$ is the identity matrix
> $I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$.
>
> __Verify__ that $H$ is a unitary operator by checking that its matrix is
> unitary. $H^{\dagger} = H$, and
> $$H \times H^{\dagger} = \begin{pmatrix} \tfrac12 + \tfrac12 & \tfrac12 - \tfrac12 \\ \tfrac12 - \tfrac12 & \tfrac12 + \tfrac12 \end{pmatrix} = I.$$
>
> __Verify__ that the operator $T$ with the matrix
> $T = \begin{pmatrix} 1 & 0 \\ 0 & \frac{1}{\sqrt{2}}(1+i) \end{pmatrix}$
> is unitary. Notice that $T = P(\frac{\pi}{4})$, the phase gate with
> $\theta = 45^{\circ}$.
>
> __Verify__ that the $X$ (quantum-not) gate with the matrix
> $X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ is unitary.

---

## 📍 Cell 0 § Computing with a Single Qubit — Derivation

*Giờ ráp mọi thứ lại: state + measurement + 3 gate → tính tay 1 mạch hoàn
chỉnh. Cell 1 sẽ chạy đúng mạch này để đối chiếu.*

**Nội dung.** Mạch: bắt đầu $|0\rangle$, áp $H$, rồi $T = P(\pi/4)$, rồi $H$,
rồi đo. Tức $|\psi\rangle = H\,T\,H\,|0\rangle$. Derive từng bước:

$$\begin{aligned}
H|0\rangle &= \tfrac1{\sqrt2}(|0\rangle + |1\rangle) \\
T(\cdot) &= \tfrac1{\sqrt2}\big(|0\rangle + e^{i\pi/4}|1\rangle\big)
          = \tfrac1{\sqrt2}|0\rangle + \tfrac{1+i}{2}|1\rangle
          &&\big(e^{i\pi/4} = \tfrac{1+i}{\sqrt2}\big) \\
H(\cdot) &= \tfrac1{\sqrt2}\cdot\tfrac1{\sqrt2}(|0\rangle + |1\rangle)
          + \tfrac{1+i}{2}\cdot\tfrac1{\sqrt2}(|0\rangle - |1\rangle) \\
&= \frac{\sqrt2 + 1 + i}{2\sqrt2}\,|0\rangle + \frac{\sqrt2 - 1 - i}{2\sqrt2}\,|1\rangle.
\end{aligned}$$

Xác suất đo $|0\rangle$ (dùng $|a+bi|^2 = a^2+b^2$, tử $= (\sqrt2+1) + i$):
$$P(|0\rangle) = \left|\frac{\sqrt2+1+i}{2\sqrt2}\right|^2
= \frac{(\sqrt2+1)^2 + 1^2}{8} = \frac{4 + 2\sqrt2}{8}
= \frac12 + \frac1{2\sqrt2} \approx 0.8536,$$
và $P(|1\rangle) \approx 0.1464$.

**Pitfall.** Bước $T$ chỉ nhân $e^{i\pi/4}$ vào **thành phần $|1\rangle$**,
không phải cả state. Lỗi phổ biến: nhân vào cả $|0\rangle$.

> **Nguyên văn:**
>
> We can now talk about single qubit quantum circuits. They are rather
> simple: we start with a single qubit that is initialized to $|0\rangle$ (or
> typically some known basis state) and apply a series of gates followed by a
> final measurement. The measurement's outcome will be probabilistic yielding
> $|0\rangle, |1\rangle$ with probabilities that depend on the superposition
> that the circuit creates after applying all the quantum operations. Once the
> qubit is measured, it collapses into a $|0\rangle$ or $|1\rangle$ state.
>
> We will demonstrate some examples using IBM QISKIT quantum circuit building
> toolbox and simulator.
>
> **Example 1.** We build a single qubit circuit. The qubit is assumed to be
> in state $|0\rangle$ at the start.
>   1. Apply the Hadamard gate to the qubit
>   2. Apply the $T = P(\frac{\pi}{4})$ gate
>   3. Apply a Hadamard gate to the result.
>   4. Perform a measurement.
>
> The circuit therefore represents a measurement of the qubit
> $$\begin{array}{rl}
> |\psi\rangle & = H \times T \times H \times |0\rangle \\
> & = H \times T \times \left(\frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)\right) \\
> & = H \times \left(\frac{1}{\sqrt{2}}(|0\rangle + e^{i\frac{\pi}{4}}|1\rangle)\right) \\
> & = H \times \left(\frac{1}{\sqrt{2}}|0\rangle + \frac{1+i}{2}|1\rangle\right) \\
> & = \frac{1}{\sqrt{2}}\left(\frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)\right) + \frac{1+i}{2}\frac{1}{\sqrt{2}}(|0\rangle - |1\rangle) \\
> & = \frac{\sqrt{2} + 1 + i}{2\sqrt{2}}|0\rangle + \frac{\sqrt{2} - 1 - i}{2\sqrt{2}}|1\rangle \\
> \end{array}$$
> Measuring $|\psi\rangle$ will give us $|0\rangle$ with probability
> $\frac{1}{8}(4 + 2\sqrt{2}) = \frac{1}{2} + \frac{1}{2\sqrt{2}} \approx 0.8535$
> and $|1\rangle$ with probability $\approx 0.1464$.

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

> **Nguyên văn (code cell):**
>
> ```python
> # modified from IBM Qiskit tutorial: https://github.com/Qiskit/qiskit
> import numpy as np
> from qiskit import QuantumCircuit
> from qiskit.primitives.sampler import Sampler
>
> # create a single qubit circuit
> # - Qubit is initially |0>
> # Apply a Hadamard gate,
> # Followed by the T gate
> # and then a measurement
>
> qc0 = QuantumCircuit(1)# A quantum circuit with a single qubit. Qubits are indexed starting from 0
> qc0.h(0)          # apply hadamard on qubit # 0
> qc0.p(np.pi/4,0)  # a T gate is a phase gate with phase pi/4: apply it to qubit 0
> qc0.h(0)# apply a hadamard to qubit 0
> # 2. Measure all the qubits in this case the single qubit
> qc_measured = qc0.measure_all(inplace=False)
>
> # 3. Execute the circuit using sampler.
> sampler = Sampler()
> job = sampler.run(qc_measured, shots=10000)# simulate the measurement circuit 10,000 times
> result = job.result() # get the result from the simulations
> print(f" > Probability distribution: Probability of |0> : {result.quasi_dists[0][0]} Probability of |1> : {result.quasi_dists[0][1]} ")
> qc_measured.draw('mpl')
> ```
>
> Output:
> ```
>  > Probability distribution: Probability of |0> : 0.8525 Probability of |1> : 0.1475
> ```
> (Kèm hình circuit diagram: H → P(π/4) → H → measure.)

---

## How to actually study this

**Read order**: trên xuống, không nhảy cóc — lý thuyết build theo chuỗi
nhân quả. Mỗi block: đọc **Nội dung** + **active** để hiểu, rồi liếc
**Nguyên văn** để thấy đúng chữ source (hoặc bỏ qua nếu đã chắc).

**Time**: 60–90 phút nếu lần đầu gặp bra-ket; 30 phút nếu đã quen linear
algebra phức.

**Hardest part:**
1. **Derivation $HTH|0\rangle$** — đại số phức cồng kềnh. Tự làm lại tay 1 lần.
2. **Vì sao phase chỉ "hiện ra" sau Hadamard** — điểm phân biệt quantum vs
   classical đầu tiên. Chưa thấy "wow" thì derive lại với $\theta = 0$ vs
   $\pi/4$ vs $\pi$, so xác suất.

**Sau khi xong:**
- Xem video lectures cùng tuần (Single Qubit Quantum Systems) để thêm intuition.
- Thử thay $T$ bằng gate khác trong code, xem xác suất đổi.
- Chỉ sang notebook multi-qubit / tensor product khi đã thoải mái mọi anchor.

*(Reading material, không có bài nộp → không cần commit gì sau khi học.)*
