# Multiple Qubit Quantum Systems — Study Guide

> Self-contained guide cho notebook `MultiQubitQuantumSystems.ipynb`
> (Sriram Sankaranarayanan, CU Boulder). Đọc thẳng từ trên xuống, không
> cần mở notebook. Mọi định nghĩa / ví dụ / code + output đều fold sẵn vào đây.

## Big picture (đọc trước, 2 phút)

Từ 1 qubit lên **nhiều qubit**. Sau khi đọc xong bạn sẽ:
- Viết state nhiều qubit qua **tensor product** $\otimes$, cả dạng ket lẫn dạng vector.
- Phân biệt state **tách được (product)** vs **entangled** (Bell state) — và chứng minh Bell state không tách được.
- Hiểu **partial measurement**: đo 1 qubit làm qubit còn lại collapse thế nào.
- Dựng **multi-qubit gates**: $U\otimes V$, controlled gates (CX, CP, Toffoli/CCX).
- Hiểu **no-cloning theorem**, cách mô phỏng cổng cổ điển (AND/OR/XOR) bằng cổng quantum reversible, và **quantum parallelism** dẫn tới Grover.

Sợi chỉ xuyên suốt: $n$ qubit ⇒ $2^n$ basis states; gate = ma trận unitary $2^n\times 2^n$; entanglement + parallelism là nguồn sức mạnh.

---

## 📍 Cell 0 — Multi-qubit states, tensor product, entanglement

### Nội dung

**1 qubit (ôn lại).** $\ket{\psi}=\alpha\ket{0}+\beta\ket{1}$, $\alpha,\beta\in\mathbb{C}$, $|\alpha|^2+|\beta|^2=1$. Đo → $\ket{0}$ prob $|\alpha|^2$, $\ket{1}$ prob $|\beta|^2$.

**2 qubit.** Basis có **4** pure state: $\ket{00},\ket{01},\ket{10},\ket{11}$. Ký hiệu $\ket{01}$ = qubit-1 ở $\ket{0}$, qubit-2 ở $\ket{1}$. State tổng quát:
$$\ket{\xi}=\alpha_1\ket{00}+\alpha_2\ket{01}+\alpha_3\ket{10}+\alpha_4\ket{11},\quad \sum_i|\alpha_i|^2=1.$$
Đo → ra 1 trong 4 với prob $|\alpha_i|^2$ tương ứng.

**Tensor / direct product** $\otimes$ — cách ghép 2 qubit thành 1 state. Với $\ket{\varphi}=\alpha_1\ket{0}+\beta_1\ket{1}$, $\ket{\psi}=\alpha_2\ket{0}+\beta_2\ket{1}$:
$$\ket{\varphi}\otimes\ket{\psi}=\alpha_1\alpha_2\ket{00}+\alpha_1\beta_2\ket{01}+\beta_1\alpha_2\ket{10}+\beta_1\beta_2\ket{11}.$$
Quy ước: $\ket{00}=\ket{0}\otimes\ket{0}$; viết tắt $\ket{\varphi}\ket{\psi}=\ket{\varphi\psi}=\ket{\varphi}\otimes\ket{\psi}$.

**Dạng vector** — "nhân mỗi thành phần của vector đầu với cả vector sau":
$$\ket{\varphi}\otimes\ket{\psi}=\begin{pmatrix}\alpha_1\\\beta_1\end{pmatrix}\otimes\begin{pmatrix}\alpha_2\\\beta_2\end{pmatrix}=\begin{pmatrix}\alpha_1\alpha_2\\\alpha_1\beta_2\\\beta_1\alpha_2\\\beta_1\beta_2\end{pmatrix}\ \text{trên basis}\ \ket{00},\ket{01},\ket{10},\ket{11}.$$

Tensor **phân phối** trên superposition:
$$\ket{\varphi}\otimes(\alpha\ket{\psi_1}+\beta\ket{\psi_2})=\alpha\,\ket{\varphi}\otimes\ket{\psi_1}+\beta\,\ket{\varphi}\otimes\ket{\psi_2},$$
và đối xứng phía trái.

**Entanglement.** Không phải state 2 qubit nào cũng viết được thành product. Ví dụ kinh điển — **Bell state**:
$$\tfrac{1}{\sqrt2}(\ket{00}+\ket{11}).$$

**Lemma.** Bell state KHÔNG viết được dạng $\ket{\varphi}\otimes\ket{\psi}$.
**Proof (phản chứng).** Giả sử viết được. Khai triển $\ket{\varphi}\otimes\ket{\psi}$ ⇒ so khớp hệ số với Bell:
- hệ số $\ket{01}$: $\alpha_1\beta_2=0$; hệ số $\ket{10}$: $\beta_1\alpha_2=0$.
- hệ số $\ket{00}$: $\alpha_1\alpha_2=\tfrac1{\sqrt2}$; hệ số $\ket{11}$: $\beta_1\beta_2=\tfrac1{\sqrt2}$.

Từ $\alpha_1\alpha_2\ne0$ ⇒ $\alpha_1\ne0$ và $\alpha_2\ne0$. Khi đó $\alpha_1\beta_2=0\Rightarrow\beta_2=0$ và $\beta_1\alpha_2=0\Rightarrow\beta_1=0$. Nhưng vậy $\beta_1\beta_2=0\ne\tfrac1{\sqrt2}$ — **mâu thuẫn**. QED.

> **Định nghĩa:** state $\ket{\xi}$ không viết được thành tensor product của các single-qubit state thì gọi là **entangled**.

**EPR / vì sao entangle quan trọng.** Einstein–Podolsky–Rosen: hai hạt phát ngược chiều; đo vị trí hạt này biết vị trí hạt kia, đo momentum hạt kia biết momentum hạt này — có vẻ "lách" nguyên lý bất định. Giải thích: hai hạt **entangled**, đo cái này làm cái kia bất định. Bell state là entanglement của 2 qubit.

**Partial measurement (Bell).** Đo qubit-1: ra $\ket{0}$ prob $\tfrac12$, $\ket{1}$ prob $\tfrac12$. NHƯNG nếu qubit-1 collapse về $\ket{0}$ thì qubit-2 **buộc** collapse về $\ket{0}$ (và tương tự $\ket{1}$) — dù ta không đo qubit-2.

**Partial measurement → collapse về superposition.** Xét
$$\tfrac12\ket{00}+\tfrac12\ket{01}+\tfrac1{\sqrt2}\ket{11}.$$
Gọi qubit-1 = $b_1$. Prob $b_1=\ket{0}$ = (amp $\ket{00}$)$^2$+(amp $\ket{01}$)$^2=\tfrac14+\tfrac14=\tfrac12$; prob $\ket{1}$ cũng $\tfrac12$.
- $b_1\to\ket{0}$: qubit-2 collapse về $\tfrac1{\sqrt2}(\ket{0}+\ket{1})$ (lấy 2 nhánh $\ket{00},\ket{01}$, chuẩn hoá lại).
- $b_1\to\ket{1}$: chỉ còn nhánh $\ket{11}$ ⇒ qubit-2 = pure $\ket{1}$.

**$n$ qubit.** 3 qubit có $8$ basis ($\ket{000}\dots\ket{111}$). VD GHZ-like: $\tfrac1{\sqrt3}(\ket{000}+\ket{111})$ *(lưu ý: hệ số $1/\sqrt3$ là đúng theo notebook — để chuẩn hoá thật cần $1/\sqrt2$; đây là cách viết của tác giả)*. Tổng quát: $n$ qubit ⇒ $2^n$ basis state = mọi tổ hợp Boolean của $n$ bit.

### Active layer

- **Ngữ cảnh:** đây là nền cho toàn bộ phần còn lại — gate, no-cloning, parallelism đều xây trên không gian $2^n$ chiều này.
- **Key idea:** product state = "hai qubit độc lập, biết riêng từng cái là biết hết". Entangled = "thông tin nằm ở tương quan, không nằm ở từng qubit". Tensor là phép ghép; entangle là phần *không* tới từ phép ghép.
- **Pitfall thứ tự index:** trong $\ket{\varphi}\otimes\ket{\psi}$ thứ tự thành phần vector là $\alpha_1\alpha_2,\alpha_1\beta_2,\beta_1\alpha_2,\beta_1\beta_2$ (qubit đầu chạy "ngoài"). Qiskit lại đánh số qubit **ngược** (qubit 0 = bit phải nhất) — sẽ gặp ở phần code, đừng lẫn.
- **Câu hỏi tự kiểm tra:**
  1. State $\tfrac1{\sqrt2}(\ket{00}+\ket{01})$ có entangled không?
  2. Đo qubit-1 của $\tfrac12\ket{00}+\tfrac12\ket{01}+\tfrac1{\sqrt2}\ket{11}$ ra $\ket{1}$ — qubit-2 thành gì?
  <details><summary>Đáp án</summary>
  1. Không. $=\ket{0}\otimes\tfrac1{\sqrt2}(\ket{0}+\ket{1})$ — tách được ⇒ product.
  2. Pure $\ket{1}$ (chỉ nhánh $\ket{11}$ sống sót).
  </details>

> **Nguyên văn (Cell 0):**
>
> # Multiple Qubit Quantum Systems
>
> Thus far, we have seen how single qubits can exist as superpositions of pure states $\ket{0}$ and $\ket{1}$:
> $$\ket{\psi}=\alpha\ket{0}+\beta\ket{1},$$
> wherein $\alpha,\beta$ are complex numbers so that $|\alpha|^2+|\beta|^2=1$. We also saw that measuring $\ket{\psi}$ causes the super-position to collapse to one of the pure-states: $\ket{0}$ with probability $|\alpha|^2$ and $\ket{1}$ with probability $|\beta|^2$.
>
> We can now extend from single qubit to multiple qubit systems. … In a quantum system, a multiple qubit system is composed of multiple trapped ions or superconducting quantum dots that are placed in close proximity to each other and isolated from the rest of the world while not from each other.
>
> A two qubit quantum system is written in a basis consisting of four pure-states $\ket{00},\ket{01},\ket{10},\ket{11}$. … Therefore a two qubit quantum system can be written as a superposition
> $$\ket{\xi}=\alpha_1\ket{00}+\alpha_2\ket{01}+\alpha_3\ket{10}+\alpha_4\ket{11}$$
> such that $|\alpha_1|^2+|\alpha_2|^2+|\alpha_3|^2+|\alpha_4|^2=1$. Such a state upon measurement yields one of four possibility: $\ket{00}$ w.p. $|\alpha_1|^2$, $\ket{01}$ w.p. $|\alpha_2|^2$, $\ket{10}$ w.p. $|\alpha_3|^2$, $\ket{11}$ w.p. $|\alpha_4|^2$.
>
> ## Direct/Tensor Product
> Given two qubits each in a superposition $\ket{\varphi}$ and $\ket{\psi}$, their direct or tensor product $\ket{\varphi}\otimes\ket{\psi}$ represents a single quantum state made up of these two qubits. Suppose
> $$\ket{\varphi}=\alpha_1\ket{0}+\beta_1\ket{1},\ \ket{\psi}=\alpha_2\ket{0}+\beta_2\ket{1}$$
> then
> $$\ket{\varphi}\otimes\ket{\psi}=\alpha_1\alpha_2\ket{0}\otimes\ket{0}+\beta_1\alpha_2\ket{1}\otimes\ket{0}+\alpha_1\beta_2\ket{0}\otimes\ket{1}+\beta_1\beta_2\ket{1}\otimes\ket{1}.$$
> $\ket{00}$ is therefore equivalent to $\ket{0}\otimes\ket{0}$ … We will often write $\ket{\varphi}\ket{\psi}$ or $\ket{\varphi\psi}$ as equivalent notation.
>
> As vectors $\ket{\varphi}=\binom{\alpha_1}{\beta_1}$, $\ket{\psi}=\binom{\alpha_2}{\beta_2}$:
> $$\ket{\varphi}\otimes\ket{\psi}=\begin{pmatrix}\alpha_1\alpha_2\\\alpha_1\beta_2\\\beta_1\alpha_2\\\beta_1\beta_2\end{pmatrix}\ \text{over basis}\ \ket{00},\ket{01},\ket{10},\ket{11}.$$
> Note the direct product distributes over super-positions:
> $$\ket{\varphi}\otimes(\alpha\ket{\psi_1}+\beta\ket{\psi_2})=\alpha\ket{\varphi}\otimes\ket{\psi_1}+\beta\ket{\varphi}\otimes\ket{\psi_2},$$
> $$(\alpha\ket{\psi_1}+\beta\ket{\psi_2})\otimes\ket{\varphi}=\alpha\ket{\psi_1}\otimes\ket{\varphi}+\beta\ket{\psi_2}\otimes\ket{\varphi}.$$
>
> ## Entangled Qubits
> Not all two qubit states can be written as a direct product … Consider the famous Bell state $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$.
> **Lemma:** The Bell state cannot be written as a tensor product $\ket{\varphi}\otimes\ket{\psi}$.
> **Proof** Assume it can. With $\ket{\varphi}=\alpha_1\ket{0}+\beta_1\ket{1}$, $\ket{\psi}=\alpha_2\ket{0}+\beta_2\ket{1}$, the product is $\alpha_1\alpha_2\ket{00}+\beta_1\alpha_2\ket{10}+\alpha_1\beta_2\ket{01}+\beta_1\beta_2\ket{11}$. Setting equal to the Bell state gives $\beta_1\alpha_2=0$ and $\alpha_1\beta_2=0$. … we also require $\alpha_1\alpha_2=\beta_1\beta_2=\tfrac1{\sqrt2}$. Contradiction since if $\alpha_1\alpha_2\ne0$ then both $\beta_1,\beta_2$ must be zero. **QED**
>
> A multi-qubit state $\ket{\xi}$ that cannot be written as a tensor product $\ket{\varphi_1}\otimes\cdots\otimes\ket{\varphi_n}$ of single qubit states is said to be **entangled**.
>
> The possibility of entanglements … was first proposed by Einstein, Podolsky and Rosen … they imagine two particles emitted simultaneously in opposite directions … By measuring position of one and momentum of the other, we can seemingly "cheat" the uncertainty principle … To get around this, it was suggested that the two particles are entangled.
>
> Likewise, the Bell state represents an entanglement: measuring just the first qubit collapses it to $\ket{0}$ or $\ket{1}$ each w.p. $\tfrac12$; if it collapses to $\ket{0}$, the second must collapse to $\ket{0}$ (similarly $\ket{1}$), even though we did not measure it.
>
> Consider the super-position $\tfrac12\ket{00}+\tfrac12\ket{01}+\tfrac1{\sqrt2}\ket{11}$. Measuring $b_1$ yields $\ket{0}$ w.p. $\tfrac14+\tfrac14=\tfrac12$, same for $\ket{1}$. If $b_1$ yields $\ket{0}$, the second qubit collapses to $\tfrac1{\sqrt2}(\ket{0}+\ket{1})$; if $b_1$ yields $\ket{1}$, the second collapses to pure $\ket{1}$.
>
> ### Multi-Qubit Quantum Systems
> Beyond two qubits … 3 qubit state $\ket{G}=\tfrac1{\sqrt3}(\ket{000}+\ket{111})$. In general 3 qubit states use the 8 basis states $\ket{000}\ldots\ket{111}$. A $n$ qubit quantum system has $2^n$ basis states given by all possible Boolean combinations of $n$ bits.

---

## 📍 Cell 0 (tt.) — Multi-qubit gates & tensor product of operators

### Nội dung

**Gate nhiều qubit = ma trận unitary.** Trên 2 qubit, gate $W$ là ma trận $4\times4$ biến vector hệ số $(\alpha_1,\alpha_2,\alpha_3,\alpha_4)^T$ thành $(\alpha'_1,\dots)^T$ qua $\alpha'=W\alpha$. Tổng quát $k$ qubit ⇒ $2^k\times2^k$.

> **Lưu ý vật lý (warning trong notebook):** không thể thao tác quá nhiều qubit cùng lúc, nên ta xây gate lớn từ gate đơn giản trên 1–3 qubit.

**Tensor product của operator.** Áp $U_1$ lên qubit-1, $U_2$ lên qubit-2:
$$(U_1\otimes U_2)(\ket{\varphi_1}\otimes\ket{\varphi_2})=(U_1\ket{\varphi_1})\otimes(U_2\ket{\varphi_2}).$$

VD: state $\ket{00}$, áp Hadamard lên **qubit-2** (qubit-1 giữ nguyên = $I\otimes H$). Nhớ $H\ket0=\tfrac1{\sqrt2}(\ket0+\ket1)$:
$$\ket0\otimes(H\ket0)=\ket0\otimes\tfrac1{\sqrt2}(\ket0+\ket1)=\tfrac1{\sqrt2}(\ket{00}+\ket{01}).$$

**Ma trận $W=U\otimes V$** (block form): mỗi entry $U_{ij}$ nhân nguyên block $V$ ($2\times2$):
$$W=\begin{bmatrix}U_{11}V & U_{12}V\\ U_{21}V & U_{22}V\end{bmatrix}\ (4\times4).$$

**Uniform superposition.** Mục tiêu $\ket{u}=\tfrac12(\ket{00}+\ket{01}+\ket{10}+\ket{11})$ — 4 state đều prob $\tfrac14$. Khởi tạo $\ket{00}$ rồi áp $H$ lên **mỗi** qubit, tức $U=H\otimes H$:
$$(H\ket0)\otimes(H\ket0)=\tfrac1{\sqrt2}(\ket0+\ket1)\otimes\tfrac1{\sqrt2}(\ket0+\ket1)=\tfrac12(\ket{00}+\ket{01}+\ket{10}+\ket{11}).$$
Tổng quát $k$ qubit: $H^{\otimes k}$ lên $\ket{0\cdots0}$ ⇒ uniform của $2^k$ state. **Trick dùng rất nhiều về sau.**

### Active layer

- **Key idea:** $U\otimes V$ là "làm hai việc độc lập song song trên hai qubit". Block-matrix chỉ là cách viết ra điều đó.
- **Pitfall:** $H^{\otimes k}\ket{0\cdots0}$ cho uniform vì *mọi* hệ số bằng $+\tfrac1{\sqrt{2^k}}$. Áp $H$ lên state *khác* $\ket0$ thì sẽ có dấu trừ — không còn uniform.
- **Câu hỏi tự kiểm tra:** $I\otimes H$ áp lên $\ket{10}$ cho gì?
  <details><summary>Đáp án</summary>$\ket1\otimes H\ket0=\tfrac1{\sqrt2}(\ket{10}+\ket{11})$.</details>

> **Nguyên văn (Cell 0, phần gates):**
>
> ## Multi-Qubit Gates
> A multi-qubit quantum gate is described by a unitary operator $W$ … Fixing the basis $\ket{00},\ket{01},\ket{10},\ket{11}$ we represent $W$ as a $4\times4$ matrix so that $(\alpha'_1,\alpha'_2,\alpha'_3,\alpha'_4)^T=W\,(\alpha_1,\alpha_2,\alpha_3,\alpha_4)^T$. … $k$ qubit systems by $2^k\times2^k$ operators.
>
> *(warning)* We imagine these operators mapped onto physical actions such as subjecting trapped ions to laser pulses … physically it is not possible to operate on too many qubits at the same time. Therefore we study operators built up from simpler operations involving one, two or (at most) three qubits at a time.
>
> ### Direct (Tensor) Products of Single Qubit Operations
> For example, consider $\ket{00}$. Apply a Hadamard on the second qubit. Recall $\ket0\xrightarrow{H}\tfrac1{\sqrt2}(\ket0+\ket1)$. Then $\ket0\otimes(H\ket0)=\tfrac1{\sqrt2}(\ket{00}+\ket{01})$. We write this as $I\otimes H$.
> In general $(U_1\otimes U_2)(\ket{\varphi_1}\otimes\ket{\varphi_2})=(U_1\ket{\varphi_1})\otimes(U_2\ket{\varphi_2})$.
> $$W=U\otimes V=\begin{bmatrix}U_{11}V&U_{12}V\\U_{21}V&U_{22}V\end{bmatrix}.$$
>
> ## Creating the Uniform superposition
> $\ket{u}=\tfrac12(\ket{00}+\ket{01}+\ket{10}+\ket{11})$ … Apply a Hadamard to each qubit, i.e. $U=H\otimes H$:
> $$(H\ket0)\otimes(H\ket0)=\tfrac12(\ket{00}+\ket{01}+\ket{10}+\ket{11}).$$
> More generally $U=H^{\otimes k}$ on $\ket{0\cdots0}$ yields a uniform super-position of $2^k$ states. We will use this trick quite often.

---

## 📍 Cell 1 — Code: uniform superposition trên 2 qubit (Qiskit)

### Nội dung

Dựng circuit 2 qubit, áp $H$ lên cả hai (`qc1.h(0)`, `qc1.h(1)`), đo 10 000 lần bằng `Sampler`. Kỳ vọng: 4 state đều ~$\tfrac14=0.25$.

Output thực tế (xấp xỉ thống kê, không chính xác $0.25$):
```
Probability of |00> : 0.2529   Probability of |01> : 0.2529
Probability of |10> : 0.245    Probability of |11> : 0.253
```
Circuit vẽ ra: 2 wire $q_0,q_1$, mỗi wire 1 ô `H`, sau đó measure.

> **Bug nhỏ trong print:** dòng in dùng `quasi_dists[0][1]` cho **cả** $\ket{00}$ lẫn $\ket{01}$ (đáng lẽ $\ket{00}$ phải là index `[0]`). Nên con số $\ket{00}$ in ra thực chất là của $\ket{01}$. Không ảnh hưởng ý: cả 4 đều ~0.25.

### Active layer

- **Pitfall Qiskit indexing:** key `i` trong `quasi_dists` là số nguyên đọc bitstring với **qubit 0 = bit thấp nhất**. Vì uniform nên không thấy khác biệt ở đây, nhưng sẽ quan trọng ở cell sau.
- **Key idea:** đây chính là $H\otimes H$ ở Cell 0, kiểm chứng bằng mô phỏng.

> **Nguyên văn (Cell 1 — code + output):**
> ```python
> import numpy as np
> from qiskit import QuantumCircuit
> from qiskit.primitives.sampler import Sampler
> qc1 = QuantumCircuit(2)
> qc1.h(0); qc1.h(1)
> qc_measured = qc1.measure_all(inplace=False)
> sampler = Sampler()
> job = sampler.run(qc_measured, shots=10000)
> result = job.result()
> print(f" \t Probability of |00> : {result.quasi_dists[0][1]} Probability of |01> : {result.quasi_dists[0][1]} \n \t Probability of |10> : {result.quasi_dists[0][2]} Probability of |11> : {result.quasi_dists[0][3]} ")
> qc_measured.draw('mpl')
> ```
> Output:
> ```
>  	 Probability of |00> : 0.2529 Probability of |01> : 0.2529
>  	 Probability of |10> : 0.245 Probability of |11> : 0.253
> ```
> (Figure: hai wire $q_0,q_1$, mỗi wire một cổng H, rồi measure_all.)

---

## 📍 Cell 2 — Code: uniform superposition trên 4 qubit

### Nội dung

Cùng ý, 4 qubit, $H$ lên cả 4 ⇒ $H^{\otimes4}$. Có $2^4=16$ state, mỗi cái prob ~$\tfrac1{16}=0.0625$. In prob cho $i=0\ldots15$.

Output (mỗi state ~0.06, dao động thống kê):
```
|0>:0.06  |1>:0.0619 |2>:0.0632 |3>:0.0646 |4>:0.0643 |5>:0.0657
|6>:0.0601 |7>:0.0604 |8>:0.0644 |9>:0.0613 |10>:0.0633 |11>:0.0648
|12>:0.0611 |13>:0.0594 |14>:0.0642 |15>:0.0613
```
Circuit: 4 wire, mỗi wire 1 ô `H`, rồi measure.

### Active layer

- **Key idea:** scale của $H^{\otimes k}$ — $k$ cổng $H$ tạo uniform trên $2^k$ state. Đây là bước "khởi tạo" của hầu hết thuật toán quantum.

> **Nguyên văn (Cell 2 — code + output):**
> ```python
> qc1 = QuantumCircuit(4)
> qc1.h(0); qc1.h(1); qc1.h(2); qc1.h(3)
> qc_measured = qc1.measure_all(inplace=False)
> sampler = Sampler()
> job = sampler.run(qc_measured, shots=10000)
> result = job.result()
> for i in range(16):
>     print(f'Probability of |{i}>: {result.quasi_dists[0][i]}')
> qc_measured.draw('mpl')
> ```
> Output: 16 dòng prob, từ `|0>: 0.06` … `|15>: 0.0613`, tất cả ≈ 0.0625.
> (Figure: bốn wire, mỗi wire một H, rồi measure.)

---

## 📍 Cell 3 — Controlled gates & Bell state

### Nội dung

Single-qubit gate **không tạo được entanglement**: từ $\ket{00}$ không bao giờ ra Bell state chỉ bằng gate đơn. Cần gate **entangling**.

**Controlled-$U$ (CU).** Áp $U$ lên qubit-2 *chỉ khi* qubit-1 (control) là $\ket1$:
$$CU\ket{b_1b_2}=\begin{cases}\ket{b_1}\,\ket{b_2} & b_1=0\\ \ket{b_1}\,(U\ket{b_2}) & b_1=1\end{cases}$$
Control qubit luôn giữ nguyên.

**CX (controlled-NOT).** $U=X$ (NOT). Control $\ket0$ → giữ nguyên; control $\ket1$ → lật qubit-2:
$$\ket{00}\to\ket{00},\ \ket{01}\to\ket{01},\ \ket{10}\to\ket{11},\ \ket{11}\to\ket{10}.$$

Ma trận CU trên basis $\ket{00},\ket{01},\ket{10},\ket{11}$ (block):
$$CU=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&U_{11}&U_{12}\\0&0&U_{21}&U_{22}\end{pmatrix}=\begin{pmatrix}I_{2\times2}&0\\0&U\end{pmatrix}.$$

**Tạo Bell state** (3 bước):
1. Khởi tạo $\ket{00}$.
2. $H$ lên qubit-1: $\tfrac1{\sqrt2}(\ket{00}+\ket{10})$.
3. CX (control = qubit-1, target = qubit-2): nhánh $\ket{10}\to\ket{11}$ ⇒ $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$. ✓ Bell.

### Active layer

- **Key idea:** entangle = $H$ tạo superposition trên control + CX "buộc" target theo control. Đó là công thức chuẩn tạo Bell.
- **Pitfall:** block-matrix CU đặt $U$ ở góc dưới-phải vì chỉ tác động khi control=1 (hai dòng/cột $\ket{10},\ket{11}$).
- **Câu hỏi tự kiểm tra:** Áp CX lên $\tfrac1{\sqrt2}(\ket{00}+\ket{01})$ (tức $H$ lên qubit-2 trước)?
  <details><summary>Đáp án</summary>Control = qubit-1 = $\ket0$ ở cả hai nhánh ⇒ CX không làm gì ⇒ vẫn $\tfrac1{\sqrt2}(\ket{00}+\ket{01})$, **không** entangle. Phải $H$ lên *control* mới entangle.</details>

> **Nguyên văn (Cell 3):**
>
> ## Controlled Gates
> We can never create a Bell state $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$ from $\ket{00}$ just by single qubit operations. … apply $U$ to the second qubit only if the first qubit is $\ket1$:
> $$CU\ket{b_1b_2}=\begin{cases}\ket{b_2}&b_1=0\\U\ket{b_2}&b_1=1\end{cases}$$
> The first qubit remains unchanged (control qubit).
> Pauli-X: $\ket0\xrightarrow{X}\ket1$, $\ket1\xrightarrow{X}\ket0$. Controlled version: $\ket{00}\xrightarrow{CX}\ket{00}$, $\ket{01}\to\ket{01}$, $\ket{10}\to\ket{11}$, $\ket{11}\to\ket{10}$.
> $$CU=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&U_{11}&U_{12}\\0&0&U_{21}&U_{22}\end{pmatrix}=\begin{pmatrix}I_{2\times2}&0_{2\times2}\\0_{2\times2}&U\end{pmatrix}.$$
> ### Creating the Bell-State
> - Initialize $\ket{00}$.
> - Hadamard on first qubit: $\tfrac1{\sqrt2}(\ket{00}+\ket{10})$.
> - CX with first qubit as control: $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$.

---

## 📍 Cell 4 — Code: tạo Bell state

### Nội dung

`qc1.h(0)` rồi `qc1.cx(0,1)` (control 0, target 1), đo 10 000 lần. Kỳ vọng: chỉ $\ket{00}$ và $\ket{11}$, mỗi cái ~0.5; $\ket{01},\ket{10}$ = 0.

Output:
```
Probability of |0>: 0.5039
Probability of |1>: 0
Probability of |2>: 0
Probability of |3>: 0.4961
```
$\ket0=\ket{00}$, $\ket3=\ket{11}$ — đúng Bell. Circuit: $q_0$ có `H` rồi nối control "•" xuống `⊕` trên $q_1$.

### Active layer

- **Key idea:** tương quan hoàn hảo — không bao giờ đo ra $\ket{01}$ hay $\ket{10}$. Đó là chữ ký của entanglement.

> **Nguyên văn (Cell 4 — code + output):**
> ```python
> qc1 = QuantumCircuit(2)
> qc1.h(0)
> qc1.cx(0, 1)
> qc_measured = qc1.measure_all(inplace=False)
> sampler = Sampler()
> job = sampler.run(qc_measured, shots=10000)
> result = job.result()
> distrib = result.quasi_dists[0]
> for i in range(4):
>     if i in distrib:
>         print(f'Probability of |{i}>: {distrib[i]}')
>     else:
>         print(f'Probability of |{i}>: 0')
> qc_measured.draw('mpl')
> ```
> Output:
> ```
> Probability of |0>: 0.5039
> Probability of |1>: 0
> Probability of |2>: 0
> Probability of |3>: 0.4961
> ```
> (Figure: $q_0$ → H → control dot; $q_1$ → ⊕ target.)

---

## 📍 Cell 5 — Controlled phase gate

### Nội dung

**Phase gate** $P_\phi$: $\ket0\to\ket0$, $\ket1\to e^{i\phi}\ket1$ (chỉ dán phase lên $\ket1$).

**Controlled phase** $CP_\phi$: dán phase tuỳ control. Lấy Bell $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$, áp $CP_{\pi/2}$ (qubit-2 control, qubit-1 target). Chỉ nhánh cả-hai-bằng-1 ($\ket{11}$) bị nhân $e^{i\pi/2}=i$:
$$\tfrac1{\sqrt2}(\ket{00}+\ket{11})\xrightarrow{CP_{\pi/2}}\tfrac1{\sqrt2}(\ket{00}+i\ket{11}).$$
CP đối xứng control↔target (chỉ phụ thuộc cả hai = 1), nên ai control cũng ra như nhau. Dùng nhiều trong **Quantum Fourier Transform** (module sau).

### Active layer

- **Key idea:** phase gate đổi *pha* chứ không đổi *prob đo* — $|i|^2=1$. Hiệu ứng chỉ hiện ra qua interference ở các bước sau.

> **Nguyên văn (Cell 5):**
> Phase gate: $\ket0\xrightarrow{P_\phi}\ket0$, $\ket1\xrightarrow{P_\phi}e^{i\phi}\ket1$. The control phase gate applies a phase based on the control qubit. Applying $CP_{\pi/2}$ to the Bell state (first qubit target, second control): $\tfrac1{\sqrt2}(\ket{00}+\ket{11})\xrightarrow{CP_{\pi/2}}\tfrac1{\sqrt2}(\ket{00}+i\ket{11})$. Controlled phase gates are very useful for the quantum Fourier transform (next module).

---

## 📍 Cell 6 — Code: Bell + controlled phase (statevector)

### Nội dung

Dựng Bell rồi `qc1.cp(np.pi/2, 1, 0)` (control 1, target 0). Dùng `statevector_simulator` (Aer) để lấy **amplitude phức** thay vì chỉ prob.

Output:
```
(0.71+0.00j) |00> + (0.00+0.00j) |01> + (0.00+0.00j) |10> + (0.00+0.71j) |11>
Note: python uses j = sqrt(-1)
```
$0.71\approx\tfrac1{\sqrt2}$; nhánh $\ket{11}$ thành $0.71i$ — đúng $\tfrac1{\sqrt2}(\ket{00}+i\ket{11})$. Circuit: $q_0$→H→•, $q_1$→⊕, rồi cổng `P(π/2)` nối hai wire.

### Active layer

- **Pitfall:** `Aer`/`execute` là API Qiskit cũ; bản mới đổi sang `AerSimulator` + `run`. Nếu chạy lại có thể cần chỉnh import. Nội dung lý thuyết không đổi.

> **Nguyên văn (Cell 6 — code + output):**
> ```python
> from qiskit import QuantumCircuit, Aer, execute
> qc1 = QuantumCircuit(2)
> qc1.h(0)
> qc1.cx(0, 1)
> qc1.cp(np.pi/2, 1, 0)
> backend = Aer.get_backend('statevector_simulator')
> job = execute(qc1, backend)
> statevector = job.result().get_statevector()
> print(f'({statevector[0]:.2f}) |00> + ({statevector[1]:.2f}) |01> + ({statevector[2]:.2f}) |10> + ({statevector[3]:.2f}) |11> ')
> ```
> Output:
> ```
> (0.71+0.00j) |00> + (0.00+0.00j) |01> + (0.00+0.00j) |10> + (0.00+0.71j) |11>
> Note: python uses j = sqrt(-1)
> ```
> (Figure: $q_0$ H, control dot to $q_1$ ⊕, then a P(π/2) controlled-phase box between the two wires.)

---

## 📍 Cell 7 — Toffoli (CCX) gate

### Nội dung

**Toffoli = controlled-controlled-NOT (CCX).** Lật $b_3$ *chỉ khi cả* $b_1$ và $b_2$ đều $\ket1$; nếu một trong hai = 0 thì giữ nguyên $b_3$. Hai control, một target. Đây là gate 3-qubit chủ lực để mô phỏng logic cổ điển (Cell 9+).

> **Nguyên văn (Cell 7):**
> We can have gates controlled by multiple control qubits. The most famous is the Tofolli gate, a controlled-not with two control qubits. A Tofolli gate on $b_3$ with controls $b_1,b_2$ negates $b_3$ if $b_1,b_2$ are both $\ket1$. If either is zero, it leaves $b_3$ unchanged.

---

## 📍 Cell 8 — Code: Toffoli mở rộng Bell → GHZ

### Nội dung

`h(0)` → `cx(0,1)` (Bell trên qubit 0,1) → `ccx(0,1,2)` (Toffoli, target qubit 2). Khi qubit 0,1 cùng $\ket1$ (nhánh $\ket{11}$) thì lật qubit 2 → $\ket{111}$. Kết quả **GHZ state** $\tfrac1{\sqrt2}(\ket{000}+\ket{111})$.

Output:
```
0.71+0.00j|000>+0.00j|001>+...+0.71+0.00j|111>
```
Chỉ $\ket{000}$ và $\ket{111}$ có amplitude $0.71$. Circuit: $q_0$ H, CX xuống $q_1$, rồi CCX (•,•,⊕) lên $q_2$.

### Active layer

- **Key idea:** entanglement nối chuỗi — Bell (2 qubit) + Toffoli kéo qubit thứ 3 vào tương quan ⇒ GHZ 3-qubit.

> **Nguyên văn (Cell 8 — code + output):**
> ```python
> qc1 = QuantumCircuit(3)
> qc1.h(0)
> qc1.cx(0, 1)
> qc1.ccx(0, 1, 2)
> backend = Aer.get_backend('statevector_simulator')
> statevector = execute(qc1, backend).result().get_statevector()
> # three_qubit_state_vector_to_str(...) prints all 8 basis amplitudes
> ```
> Output:
> ```
> 0.71+0.00j|000>+0.00+0.00j|001>+0.00+0.00j|010>+0.00+0.00j|011>+0.00+0.00j|100>+0.00+0.00j|101>+0.00+0.00j|110>+0.71+0.00j|111>
> Note: python uses j = sqrt(-1)
> ```
> (Figure: $q_0$ H → CX to $q_1$ → CCX to $q_2$.)

---

## 📍 Cell 9 — No-Cloning theorem & cổng cổ điển dạng quantum

### Nội dung

**No-cloning.** Không có unitary $U$ nào sao chép được mọi state: không tồn tại $U$ sao cho $U(\ket\psi\otimes\ket0)=\ket\psi\otimes\ket\psi$ cho **mọi** $\ket\psi$.

**Proof.** Giả sử có, với $\ket\varphi=\alpha\ket0+\beta\ket1$:
$$U(\ket\varphi\ket0)=U(\alpha\ket{00}+\beta\ket{10})=\alpha\,U\ket{00}+\beta\,U\ket{10}=\alpha\ket{00}+\beta\ket{11},$$
(dùng tính tuyến tính + giả thiết $U\ket{00}=\ket{00}$, $U\ket{10}=\ket{11}$ từ định nghĩa clone trên pure state). Nhưng clone đúng phải cho
$$\ket\varphi\otimes\ket\varphi=\alpha^2\ket{00}+\alpha\beta\ket{01}+\beta\alpha\ket{10}+\beta^2\ket{11}.$$
Hai biểu thức khác nhau (có số hạng $\ket{01},\ket{10}$ chéo, và $\alpha^2$ vs $\alpha$). ⇒ toán tử clone không tuyến tính ⇒ không unitary. QED.

> Có thể clone **phá huỷ** (destructive) = quantum teleportation, học sau.

**Cổng cổ điển → quantum (reversible).** Quantum NOT = Pauli $X$ rồi. Nhưng AND có 2 input–1 output ⇒ **không khả nghịch** ⇒ không làm trực tiếp được. Cách sửa: thêm **result qubit**.

**QAND (dùng Toffoli/CCX).** 3 qubit $b_1,b_2,b_3$ ($b_1,b_2$ input, $b_3$ result):
$$\ket{v_1v_2v_3}\xrightarrow{QAND}\ket{v_1\,v_2\,(v_3\oplus(v_1\land v_2))}.$$
Input giữ nguyên; result bit XOR với $(v_1\land v_2)$. Bảng:

| Input | Output | Input | Output |
|---|---|---|---|
| $\ket{000}$ | $\ket{000}$ | $\ket{001}$ | $\ket{001}$ |
| $\ket{010}$ | $\ket{010}$ | $\ket{011}$ | $\ket{011}$ |
| $\ket{100}$ | $\ket{100}$ | $\ket{101}$ | $\ket{101}$ |
| $\ket{110}$ | $\ket{111}$ | $\ket{111}$ | $\ket{110}$ |

Đúng là Toffoli: chỉ khi $v_1=v_2=1$ thì lật $v_3$.

### Active layer

- **Key idea no-cloning:** clone đòi hỏi output **bậc 2** theo $(\alpha,\beta)$; unitary thì **tuyến tính**. Bậc-2 ≠ tuyến tính ⇒ bất khả. Đây là rào cản gốc khiến quantum khác classical.
- **Pitfall:** "result qubit" khởi tạo $\ket0$ — vì $v_3\oplus(v_1\land v_2)$ với $v_3=0$ cho đúng $v_1\land v_2$. Nếu $v_3\ne0$ thì ra XOR, không phải AND thuần.
- **Câu hỏi tự kiểm tra:** vì sao AND cổ điển không khả nghịch?
  <details><summary>Đáp án</summary>Output $0$ ứng với 3 input khác nhau ($00,01,10$) — không thể truy ngược input từ output ⇒ không 1-1 ⇒ không unitary.</details>

> **Nguyên văn (Cell 9):**
>
> ## No Cloning Theorem
> The "no cloning" theorem states we cannot create a clone/copy of a quantum state … cannot make $\ket\varphi=\ket\psi$ without modifying/destroying the original.
> **Theorem** There is no unitary $U$ such that for all $\ket\psi$, $U(\ket\psi\otimes\ket0)=\ket\psi\otimes\ket\psi$.
> **Proof** Let $\ket\varphi=\alpha\ket0+\beta\ket1$. Assume $U(\ket\varphi\ket0)=\ket\varphi\otimes\ket\varphi$. Expanding: $U(\alpha\ket{00}+\beta\ket{10})=\alpha\ket{00}+\beta\ket{11}$ (since $U\ket{00}=\ket{00}$, $U\ket{10}=\ket{11}$). But $\ket\varphi\otimes\ket\varphi=\alpha^2\ket{00}+\alpha\beta\ket{01}+\beta\alpha\ket{10}+\beta^2\ket{11}\ne\alpha\ket{00}+\beta\ket{11}$. The cloning operator fails to be linear, thus unitary. **QED**
> *(warning)* It is possible to destructively clone a state — quantum teleportation, explored later.
>
> ## Classical Gates as Quantum Operations
> … unitary operators being invertible must preserve number of outputs = inputs. The quantum AND gate is defined over three qubits: $\ket{v_1v_2v_3}\xrightarrow{QAND}\ket{v_1v_2(v_3\oplus(v_1\land v_2))}$.
> *(action table as above)* We implement QAND using a CCX (Tofolli) gate.

---

## 📍 Cell 10 — Code: QAND trên uniform input

### Nội dung

`h(0)`, `h(1)` (uniform trên 2 input), rồi `ccx(0,1,2)` (QAND, result = qubit 2). Kết quả: với mỗi tổ hợp $(b_1,b_2)$, qubit 2 = $b_1\land b_2$. Chỉ khi $b_1=b_2=1$ thì result = 1.

Output (amp $0.50=\tfrac12$ cho 4 nhánh, thứ tự bit hiển thị $b_3b_2b_1$):
```
0.50|000> + 0.50|100> + 0.50|010> + 0.00|110> + 0.00|001> + 0.00|101> + 0.00|011> + 0.50|111>
```
Đọc: $\ket{b_3b_2b_1}$. Bốn nhánh sống: $000,100,010$ (result $b_3=0$) và $111$ ($b_1=b_2=1\Rightarrow b_3=1$). Nhánh $110$ (tức $b_1=b_2=1$ nhưng $b_3=0$) = 0 vì đã bị lật sang $111$.

### Active layer

- **Pitfall thứ tự bit:** hàm in ở cell này dùng `f'|{b3}{b2}{b1}>'` (Qiskit little-endian) — khác cell 8 (`{b1}{b2}{b3}`). Đọc nhãn cẩn thận kẻo tưởng sai kết quả.
- **Key idea:** một cổng QAND chạy **song song** trên cả 4 input nhờ uniform superposition — teaser cho quantum parallelism (Cell 15).

> **Nguyên văn (Cell 10 — code + output):**
> ```python
> qc1 = QuantumCircuit(3)
> qc1.h(0); qc1.h(1)
> qc1.ccx(0, 1, 2)
> # statevector printed with labels |b3 b2 b1>
> ```
> Output:
> ```
> 0.50+0.00j|000> + 0.50+0.00j|100> + 0.50+0.00j|010> + 0.00+0.00j|110> + 0.00+0.00j|001> + 0.00+0.00j|101> + 0.00+0.00j|011> + 0.50+0.00j|111>
> ```
> (Figure: $q_0$ H, $q_1$ H, then CCX(•,•,⊕) onto $q_2$.)

---

## 📍 Cell 11–12 — Quantum OR (De Morgan) + code

### Nội dung

Không có cổng OR riêng — dùng **De Morgan**: $b_1\lor b_2\equiv\neg(\neg b_1\land\neg b_2)$. Recipe QOR (result qubit):
1. NOT cả hai input ($X$ trên $b_1,b_2$).
2. QAND (CCX) vào result.
3. NOT lại hai input để **khôi phục** chúng.
4. NOT result.

Code (Cell 12): `h(0),h(1)` (uniform) → `x(0),x(1)` → `ccx(0,1,2)` → `x(0),x(1)` (restore) → `x(2)` (negate result).

Output (label $b_3b_2b_1$):
```
0.50|000> + 0.50|101> + 0.50|011> + 0.50|111>   (4 nhánh khác bằng 0)
```
Đọc: result $b_3=1$ cho mọi input trừ $00$. Cụ thể input $(b_1,b_2)$: $00\to$result 0 (nhánh $\ket{000}$); $01,10,11\to$result 1 (các nhánh $011,101,111$). Đúng OR.

### Active layer

- **Key idea:** mọi mạch Boolean dựng được từ NOT + CCX. Bước "restore input" (NOT lại) là then chốt — giữ input nguyên vẹn để dùng tiếp / đảm bảo reversible.
- **Pitfall:** nếu quên restore, input bị lật và các cổng sau tính sai.

> **Nguyên văn (Cell 11–12):**
> A quantum OR can be implemented using AND and NOT since $b_1\lor b_2\equiv\neg(\neg b_1\land\neg b_2)$.
> ```python
> qc1 = QuantumCircuit(3)
> qc1.h(0); qc1.h(1)
> qc1.x(0); qc1.x(1)      # negate inputs
> qc1.ccx(0, 1, 2)
> qc1.x(0); qc1.x(1)      # restore inputs
> qc1.x(2)                # negate result
> ```
> Output:
> ```
> 0.50+0.00j|000> + 0.00j|100> + 0.00j|010> + 0.00j|110> + 0.00j|001> + 0.50+0.00j|101> + 0.50+0.00j|011> + 0.50+0.00j|111>
> ```
> (Figure: $q_0,q_1$ each H then X; CCX onto $q_2$; X back on $q_0,q_1$; X on $q_2$.)

---

## 📍 Cell 13 — XOR, mạch tổng quát & ancilla

### Nội dung

**Quantum XOR.** $\ket{v_1v_2}\to\ket{v_1\,(v_1\oplus v_2)}$ — chính là **CX** (control $v_1$, target $v_2$): control=1 lật target = XOR. XOR **không cần result qubit** vì đã unitary (2 in, 2 out, 1-1).

**Mạch Boolean tổng quát.** Mạch cổ điển $k$ cổng tính $f(b_1,\dots,b_m)$ ⇒ mạch quantum tương đương với: input qubit $b_1\dots b_m$, result qubit $r$, và **ancilla** $q_1\dots q_k$ (mỗi cổng logic 1 ancilla):
$$\ket{b_1\cdots b_m}\otimes\ket r\otimes\underbrace{\ket{0\cdots0}}_{\text{ancilla}}\to\ket{b_1\cdots b_m}\otimes\ket{r\oplus f(\vec b)}\otimes\ket{\cdots}.$$
Ancilla khởi tạo $\ket0$, sau đó **bỏ qua** — KHÔNG đo, không tái dùng.

> **Warning:** ancilla/result bit vẫn **entangled** với input. Nếu lỡ đo result = $\ket1$ thì input collapse theo (vd $\ket{b_1b_2}\to\ket{11}$). Sách thường không nhấn mạnh điều này.

### Active layer

- **Key idea:** "compute into a result via XOR" ($r\oplus f$) là pattern chuẩn của oracle — Grover/Deutsch đều xài. XOR cho phép cộng dồn kết quả mà vẫn reversible.
- **Pitfall:** ancilla không phải "rác vô hại" — nó entangled, đo nó làm hỏng state. Để nguyên.

> **Nguyên văn (Cell 13):**
> **Question:** Can we implement a quantum XOR gate mapping $\ket{v_1v_2}\to\ket{v_1(v_1\oplus v_2)}$? Yes — the controlled-X gate. XOR does not need a result qubit since it is unitary.
> A classical circuit of $k$ gates computing $f(b_1,\dots,b_m)$ → quantum circuit with input qubits, a result qubit $r$, and ancillary qubits $q_1,\dots,q_k$: $\ket{b_1\cdots b_m}\ket r\ket{0\cdots0}\to\ket{b_1\cdots b_m}\ket{r\oplus f(\vec b)}\ket{\cdots}$. Ancillary bits initialized to $\ket0$ and ignored thereafter; cannot be measured or reused.
> *(warning)* … the result bit continues to be entangled with $b_1,b_2$; measuring it to $\ket1$ collapses $\ket{b_1b_2}$ to $\ket{11}$.
>
> ## Example
> $$f(b_1,b_2,b_3)=(b_1\lor\neg b_2)\land(b_1\lor b_2\lor\neg b_3).$$

---

## 📍 Cell 14 — Code: dựng mạch cho $f(b_1,b_2,b_3)$

### Nội dung

Mục tiêu: $f=(b_1\lor\neg b_2)\land(b_1\lor b_2\lor\neg b_3)$.

Hai helper:
- `apply_qor2(qc, bit1, neg1, bit2, neg2, ancilla)` — QOR có cờ phủ định mỗi input. Logic: nếu input **không** được "âm hoá sẵn" thì NOT nó (`if not neg: x`), CCX vào ancilla, NOT lại, rồi NOT ancilla. (Đây là OR = ¬(¬a∧¬b), cờ `neg` điều khiển có lật hay không.)
- `apply_qand2(qc, bit1, bit2, ancilla)` — chỉ `ccx`.

Register: `inputs b[3]`, `ancilla q[3]`, `res r[1]` (tổng 7 qubit). Lắp ráp:
```
apply_qor2(b0, False, b1, True,  q0)  # b1 ∨ ¬b2  → q0
apply_qor2(b0, False, b1, False, q1)  # b1 ∨ b2   → q1
apply_qor2(q1, False, b2, True,  q2)  # (b1∨b2) ∨ ¬b3 → q2
apply_qand2(q0, q2, r0)               # q0 ∧ q2 = f → r
```
Output cell này chỉ là **hình mạch** (`qc.draw`), không in số. Hình: 7 wire với chuỗi X/CCX/X tương ứng từng clause.

### Active layer

- **Ngữ cảnh:** đây là "biên dịch" công thức Boolean thành mạch reversible — clause OR đầu tiên dùng ancilla riêng, rồi AND các clause lại vào result.
- **Pitfall:** chú ý $q1$ (kết quả $b_1\lor b_2$) được tái dùng làm **input** cho QOR thứ ba — ancilla của clause trước trở thành input clause sau. Mạch ghép tầng.

> **Nguyên văn (Cell 14 — code):**
> ```python
> def apply_qor2(q_circuit, bit1_idx, negate_bit1, bit2_idx, negate_bit2, ancilla_idx):
>     if not negate_bit1: q_circuit.x(bit1_idx)
>     if not negate_bit2: q_circuit.x(bit2_idx)
>     q_circuit.ccx(bit1_idx, bit2_idx, ancilla_idx)
>     if not negate_bit1: q_circuit.x(bit1_idx)
>     if not negate_bit2: q_circuit.x(bit2_idx)
>     q_circuit.x(ancilla_idx)
> def apply_qand2(q_circuit, bit1_idx, bit2_idx, ancilla_idx):
>     q_circuit.ccx(bit1_idx, bit2_idx, ancilla_idx)
>
> inputs = QuantumRegister(3,'b'); ancilla = QuantumRegister(3,'q'); res = QuantumRegister(1,'r')
> qc = QuantumCircuit(inputs, ancilla, res)
> apply_qor2(qc, inputs[0], False, inputs[1], True,  ancilla[0])  # b1 ∨ ¬b2
> apply_qor2(qc, inputs[0], False, inputs[1], False, ancilla[1])  # b1 ∨ b2
> apply_qor2(qc, ancilla[1], False, inputs[2], True, ancilla[2])  # prev ∨ ¬b3
> apply_qand2(qc, ancilla[0], ancilla[2], res[0])
> qc.draw('mpl', style="iqp")
> ```
> Output: chỉ là hình mạch 7-qubit (không có text/số).

---

## 📍 Cell 15 — Quantum parallelism

### Nội dung

Cho uniform 3-qubit $\ket\psi=\tfrac1{\sqrt8}(\ket{000}+\cdots+\ket{111})$ và mạch tính $f$ ở trên. Input $\ket\psi\otimes\ket{000}_{\text{anc}}\otimes\ket0_r$, output:
$$\tfrac1{\sqrt8}\big(\ket{000}\ket{f(0,0,0)}+\ket{001}\ket{f(0,0,1)}+\cdots+\ket{111}\ket{f(1,1,1)}\big).$$
Tức là mạch tính $f$ **song song trên cả 8 input cùng lúc** — đó là quantum parallelism.

> **Warning — giới hạn:** ta KHÔNG truy cập trực tiếp từng thành phần. Đo ⇒ chỉ ra **một** $(b_1b_2b_3, f)$ ngẫu nhiên đều. Đo riêng result qubit ⇒ ra $\ket0$ hoặc $\ket1$, kèm các $\ket{b_1b_2b_3}$ collapse về những input cho ra output đó.

### Active layer

- **Key idea:** parallelism "miễn phí" nhưng **đọc** mới khó. Sức mạnh quantum = dùng interference để **khuếch đại** đáp án mong muốn trước khi đo (Cell 18).
- **Câu hỏi tự kiểm tra:** sau khi tính $f$ song song, đo result ra $\ket0$ — state còn lại là gì?
  <details><summary>Đáp án</summary>Superposition đều của tất cả $\ket{b_1b_2b_3}$ với $f(\vec b)=0$.</details>

> **Nguyên văn (Cell 15):**
> ## Quantum Parallelism
> Consider a uniform superposition $\ket\psi:\tfrac1{\sqrt8}(\ket{000}+\cdots+\ket{111})$ … inputting $\ket\psi\otimes\ket{000}\otimes\ket0$, the output is $\tfrac1{\sqrt8}(\ket{000}\ket{f(0,0,0)}+\cdots+\ket{111}\ket{f(1,1,1)})$ — the circuit computes $f$ in parallel over all pure states. This is the essence of quantum parallelism.
> *(warning)* … our inability to directly access the components. Measuring yields one component uniformly at random along with its computed value. A partial measurement of the result qubit yields $\ket0$ or $\ket1$ along with the states $\ket{b_1b_2b_3}$ that collapse to inputs leading to that output.

---

## 📍 Cell 16–17 — Code: mạch + đo result qubit (histogram)

### Nội dung

Cell 16: cùng mạch $f$ nhưng thêm `create_uniform` ($H$ lên 3 input) + `ClassicalRegister z[1]` và `qc.measure(res, res_measured)` — đo result qubit vào bit cổ điển. Output cell 16 chỉ là **hình mạch**.

Cell 17: transpile cho `aer_simulator`, chạy, `plot_histogram(counts)`. Output là **biểu đồ cột** số lần result = `0` vs `1` (tiêu đề "result counts (1000 simulations)"). Histogram cho thấy tỉ lệ số input thoả $f=1$ vs $f=0$ (8 input, đếm xem bao nhiêu cho mỗi giá trị) — phản ánh prob đo result.

> Transcript không mang được ảnh histogram; bạn chỉ cần hiểu: hai cột (0 và 1), chiều cao ∝ số input cho ra giá trị đó.

### Active layer

- **Pitfall code:** cell 17 `simulator.run(qc)` chạy `qc` gốc nhưng `get_counts(circ)` lấy theo bản đã transpile `circ` — ở mức kết quả không đổi (cùng mạch), chỉ là điểm cần để ý nếu chạy lại.

> **Nguyên văn (Cell 16–17 — code):**
> ```python
> def create_uniform(q_circuit, bits):
>     for i in bits: q_circuit.h(i)
> # ... same apply_qor2 / apply_qand2 ...
> res_measured = ClassicalRegister(1, 'z')
> qc = QuantumCircuit(inputs, ancilla, res, res_measured)
> create_uniform(qc, [inputs[0], inputs[1], inputs[2]])
> # ... build f ...
> qc.measure(res, res_measured)
> # Cell 17:
> simulator = Aer.get_backend('aer_simulator')
> circ = transpile(qc, simulator)
> counts = simulator.run(qc).result().get_counts(circ)
> plot_histogram(counts, title='result counts (1000 simulations)')
> ```
> Output: Cell 16 = hình mạch; Cell 17 = histogram 2 cột (result 0 / 1). Không có text số trong transcript.

---

## 📍 Cell 18 — Từ parallelism tới Grover

### Nội dung

Làm sao thuật toán *khai thác* parallelism? Tính $f$ bằng mạch quantum, rồi dùng unitary để **khuếch đại biên độ** của các pure state ta cần và **dập** phần không cần.

VD kiểm tra SAT (công thức $\varphi$ thoả được không):
1. Encode $\varphi$ thành oracle: $\ket{b_1,\dots,b_n}\ket0\xrightarrow{U}\ket{b_1,\dots,b_n}\ket{\varphi(\vec b)}$.
2. Khuếch đại amplitude các state có $\varphi=\text{true}$, dập các state $\varphi=\text{false}$.
3. Đo ⇒ ra $\vec b$ với $f(\vec b)=1$ **xác suất rất cao**.

Thuật toán làm đúng vậy = **Grover search** — học tiếp theo.

### Active layer

- **Ngữ cảnh:** đây là cầu nối kết thúc lab → module Grover. Toàn bộ machinery (uniform, oracle qua XOR, ancilla, parallelism) hội tụ về amplitude amplification.

> **Nguyên văn (Cell 18):**
> How do quantum algorithms exploit this parallelism? The key is to compute classical functions using quantum circuits but then … create unitary operations that boost up the amplitude/probability of the patterns we are searching for while damping down the rest.
> Example — checking if Boolean formula $\varphi$ is satisfiable: encode $\varphi$ as $\ket{b_1,\dots,b_n}\ket0\xrightarrow U\ket{b_1,\dots,b_n}\ket{\varphi(\vec b)}$; boost amplitude where $\varphi=true$, damp where false; measure to obtain $\vec b$ with $f(\vec b)=1$ with high probability. An algorithm that does precisely this is the Grover search algorithm. We are going to study it next!!

---

## How to actually study this

**Read order:** thẳng từ trên xuống — mỗi mục xây trên mục trước.

**Time:** ~45–60 phút đọc kỹ + tự làm self-check.

**Phần khó nhất:**
- Chứng minh Bell không tách được & no-cloning (cả hai cùng kiểu: tuyến tính vs phi-tuyến). Đọc chậm phần khai triển hệ số.
- Thứ tự bit của Qiskit (little-endian, qubit 0 = phải nhất) — đảo giữa các cell. Luôn nhìn nhãn `|...>` trong code in ra.

**Làm gì tiếp:**
1. Tự viết lại 3 bước tạo Bell và kiểm bằng tay rằng CX biến $\ket{10}\to\ket{11}$.
2. Tự dựng QXOR/QOR trên giấy cho 1 input cụ thể.
3. Sẵn sàng cho **Grover** — nhớ pattern oracle $\ket{\vec b}\ket0\to\ket{\vec b}\ket{f(\vec b)}$ và ý "amplify rồi đo".

**Lưu ý môi trường code:** notebook dùng API Qiskit cũ (`Aer`, `execute`, `qiskit.tools.visualization`). Bản Qiskit mới đổi tên (`AerSimulator`, `.run`) — nếu chạy lại có thể phải sửa import. Lý thuyết không đổi.
