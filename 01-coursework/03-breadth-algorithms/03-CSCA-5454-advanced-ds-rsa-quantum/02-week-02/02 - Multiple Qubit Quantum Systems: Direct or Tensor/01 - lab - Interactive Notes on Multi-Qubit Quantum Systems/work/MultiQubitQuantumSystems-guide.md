# Multiple Qubit Quantum Systems — Study Guide

> Self-contained guide cho `MultiQubitQuantumSystems.ipynb` (Sriram
> Sankaranarayanan, CU Boulder). Đọc thẳng từ trên xuống, không cần mở
> notebook. Nguyên văn từng cell nằm trong block `<details>` (bấm để mở).

## Big picture (2 phút)

Từ 1 qubit → **nhiều qubit**. Xong guide bạn sẽ:
- Viết state nhiều qubit qua **tensor product** $\otimes$ (ket + vector).
- Phân biệt **product** vs **entangled** (Bell), chứng minh Bell không tách được.
- Hiểu **partial measurement**: đo 1 qubit làm qubit kia collapse.
- Dựng gate nhiều qubit: $U\otimes V$, controlled (CX, CP, Toffoli/CCX).
- Hiểu **no-cloning**, mô phỏng AND/OR/XOR reversible, **quantum parallelism** → Grover.

Sợi chỉ: $n$ qubit ⇒ $2^n$ basis; gate = unitary $2^n\times2^n$; entanglement + parallelism = nguồn sức mạnh.

---

## 📍 Cell 0 — States, tensor product, entanglement

**1 qubit:** $\ket\psi=\alpha\ket0+\beta\ket1$, $|\alpha|^2+|\beta|^2=1$.

**2 qubit:** 4 basis $\ket{00},\ket{01},\ket{10},\ket{11}$; $\ket\xi=\sum_i\alpha_i\ket{\cdot}$, $\sum|\alpha_i|^2=1$, đo ra $\ket{\cdot}$ prob $|\alpha_i|^2$.

**Tensor product.** $\ket\varphi=\alpha_1\ket0+\beta_1\ket1$, $\ket\psi=\alpha_2\ket0+\beta_2\ket1$:
$$\ket\varphi\otimes\ket\psi=\alpha_1\alpha_2\ket{00}+\alpha_1\beta_2\ket{01}+\beta_1\alpha_2\ket{10}+\beta_1\beta_2\ket{11}=\begin{pmatrix}\alpha_1\alpha_2\\\alpha_1\beta_2\\\beta_1\alpha_2\\\beta_1\beta_2\end{pmatrix}.$$
Quy ước $\ket{00}=\ket0\otimes\ket0$; viết tắt $\ket{\varphi\psi}$. Phân phối được trên superposition.

**Entanglement — Bell state** $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$ KHÔNG tách được.
*Proof:* khớp hệ số ⇒ $\alpha_1\beta_2=0$, $\beta_1\alpha_2=0$ nhưng $\alpha_1\alpha_2=\beta_1\beta_2=\tfrac1{\sqrt2}$. $\alpha_1\alpha_2\ne0$ ⇒ $\alpha_1,\alpha_2\ne0$ ⇒ $\beta_1=\beta_2=0$ ⇒ $\beta_1\beta_2=0\ne\tfrac1{\sqrt2}$. Mâu thuẫn. ∎

> **Định nghĩa:** state không viết được thành tensor product các single-qubit = **entangled**.

**Partial measurement (Bell):** đo qubit-1 ra $\ket0$ prob $\tfrac12$; nếu $\ket0$ thì qubit-2 **buộc** = $\ket0$ (dù không đo). EPR: hai hạt entangled, đo cái này làm cái kia bất định.

**Collapse → superposition.** $\tfrac12\ket{00}+\tfrac12\ket{01}+\tfrac1{\sqrt2}\ket{11}$: đo $b_1$ ra $\ket0$ prob $\tfrac14+\tfrac14=\tfrac12$. $b_1\to\ket0$ ⇒ qubit-2 = $\tfrac1{\sqrt2}(\ket0+\ket1)$; $b_1\to\ket1$ ⇒ qubit-2 = $\ket1$.

**$n$ qubit:** $2^n$ basis. VD $\tfrac1{\sqrt3}(\ket{000}+\ket{111})$ *(notebook viết $1/\sqrt3$; chuẩn hoá thật cần $1/\sqrt2$)*.

- **Key idea:** product = "biết riêng từng qubit là biết hết"; entangled = thông tin nằm ở tương quan.
- **Pitfall:** Qiskit đánh số qubit **ngược** (qubit 0 = bit phải nhất) — gặp ở code.
- **Tự kiểm:** $\tfrac1{\sqrt2}(\ket{00}+\ket{01})$ entangled? <details><summary>đáp án</summary>Không: $=\ket0\otimes\tfrac1{\sqrt2}(\ket0+\ket1)$.</details>

<details><summary>Nguyên văn — Cell 0 (states & entanglement)</summary>

> A two qubit quantum system: basis $\ket{00},\ket{01},\ket{10},\ket{11}$; $\ket\xi=\alpha_1\ket{00}+\alpha_2\ket{01}+\alpha_3\ket{10}+\alpha_4\ket{11}$, $\sum|\alpha_i|^2=1$, measurement yields each w.p. $|\alpha_i|^2$.
>
> **Direct/Tensor Product:** with $\ket\varphi=\alpha_1\ket0+\beta_1\ket1$, $\ket\psi=\alpha_2\ket0+\beta_2\ket1$,
> $$\ket\varphi\otimes\ket\psi=\alpha_1\alpha_2\ket{00}+\beta_1\alpha_2\ket{10}+\alpha_1\beta_2\ket{01}+\beta_1\beta_2\ket{11}=(\alpha_1\alpha_2,\alpha_1\beta_2,\beta_1\alpha_2,\beta_1\beta_2)^T.$$
> $\ket{00}\equiv\ket0\otimes\ket0$; write $\ket{\varphi}\ket{\psi}$ or $\ket{\varphi\psi}$. Distributes over super-positions.
>
> **Entangled Qubits.** Bell state $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$. **Lemma:** cannot be written as $\ket\varphi\otimes\ket\psi$. **Proof:** product gives $\beta_1\alpha_2=0$, $\alpha_1\beta_2=0$, but require $\alpha_1\alpha_2=\beta_1\beta_2=\tfrac1{\sqrt2}$ — contradiction. **QED** A state not expressible as a tensor product of single qubits is **entangled**.
>
> EPR: two particles emitted in opposite directions; measuring position of one and momentum of the other seems to cheat uncertainty → they are entangled. Bell state: measuring first qubit collapses second to match, even unmeasured.
>
> $\tfrac12\ket{00}+\tfrac12\ket{01}+\tfrac1{\sqrt2}\ket{11}$: measuring $b_1$ yields $\ket0$ w.p. $\tfrac14+\tfrac14=\tfrac12$; if $\ket0$, second collapses to $\tfrac1{\sqrt2}(\ket0+\ket1)$; if $\ket1$, second → pure $\ket1$.
>
> 3-qubit: $\ket G=\tfrac1{\sqrt3}(\ket{000}+\ket{111})$; 8 basis states. $n$ qubit ⇒ $2^n$ basis states.
</details>

---

## 📍 Cell 0 (tt.) — Gates & tensor product of operators

**Gate = unitary.** 2 qubit ⇒ $4\times4$ matrix $W$, $\alpha'=W\alpha$. $k$ qubit ⇒ $2^k\times2^k$. (Vật lý: xây gate lớn từ gate 1–3 qubit.)

**$U_1\otimes U_2$** áp $U_1$ lên qubit-1, $U_2$ lên qubit-2: $(U_1\otimes U_2)(\ket{\varphi_1}\otimes\ket{\varphi_2})=(U_1\ket{\varphi_1})\otimes(U_2\ket{\varphi_2})$.
VD $I\otimes H$ lên $\ket{00}$: $\ket0\otimes H\ket0=\tfrac1{\sqrt2}(\ket{00}+\ket{01})$.
Ma trận: $W=U\otimes V=\begin{bmatrix}U_{11}V&U_{12}V\\U_{21}V&U_{22}V\end{bmatrix}$ (mỗi $U_{ij}$ nhân block $V$).

**Uniform superposition.** $\ket u=\tfrac12(\ket{00}+\ket{01}+\ket{10}+\ket{11})$ tạo bằng $H\otimes H$ lên $\ket{00}$. Tổng quát $H^{\otimes k}\ket{0\cdots0}$ = uniform $2^k$ state. **Dùng rất nhiều.**

- **Pitfall:** $H^{\otimes k}$ chỉ cho uniform khi áp lên $\ket{0\cdots0}$ (mọi hệ số $+$). Áp lên state khác sẽ có dấu trừ.

<details><summary>Nguyên văn — Cell 0 (gates)</summary>

> Multi-qubit gate = unitary $W$, $4\times4$ over $\ket{00},\ket{01},\ket{10},\ket{11}$; $k$ qubit ⇒ $2^k\times2^k$. *(warning: cannot operate on too many qubits at once; build from 1–3 qubit ops.)*
>
> $I\otimes H$ on $\ket{00}$: $\ket0\otimes H\ket0=\tfrac1{\sqrt2}(\ket{00}+\ket{01})$. General $(U_1\otimes U_2)(\ket{\varphi_1}\otimes\ket{\varphi_2})=(U_1\ket{\varphi_1})\otimes(U_2\ket{\varphi_2})$. $W=U\otimes V=\begin{bmatrix}U_{11}V&U_{12}V\\U_{21}V&U_{22}V\end{bmatrix}$.
>
> **Uniform superposition** $\ket u=\tfrac12(\ket{00}+\ket{01}+\ket{10}+\ket{11})$ via $H\otimes H$ on $\ket{00}$. General $H^{\otimes k}$ on $\ket{0\cdots0}$ yields uniform of $2^k$ states.
</details>

---

## 📍 Cell 1 — Code: uniform 2 qubit

`h(0); h(1)` rồi đo 10 000 lần ($H\otimes H$). Kỳ vọng 4 state ~$0.25$.
```
|00>:0.2529  |01>:0.2529  |10>:0.245  |11>:0.253
```
*Bug nhỏ:* dòng print dùng `[1]` cho cả $\ket{00}$ lẫn $\ket{01}$ (đáng lẽ $\ket{00}=$ `[0]`). Không đổi ý: đều ~0.25.

<details><summary>Nguyên văn — Cell 1 (code + output)</summary>

> ```python
> qc1 = QuantumCircuit(2); qc1.h(0); qc1.h(1)
> qc_measured = qc1.measure_all(inplace=False)
> job = Sampler().run(qc_measured, shots=10000)
> print(f"|00>:{result.quasi_dists[0][1]} |01>:{result.quasi_dists[0][1]} |10>:{result.quasi_dists[0][2]} |11>:{result.quasi_dists[0][3]}")
> qc_measured.draw('mpl')
> ```
> Output: `|00>:0.2529 |01>:0.2529 |10>:0.245 |11>:0.253`. (Figure: 2 wire, mỗi wire 1 H, rồi measure.)
</details>

---

## 📍 Cell 2 — Code: uniform 4 qubit

$H^{\otimes4}$ ⇒ $16$ state, mỗi cái ~$\tfrac1{16}=0.0625$. In prob $i=0\ldots15$, tất cả ≈0.06.

<details><summary>Nguyên văn — Cell 2 (code + output)</summary>

> ```python
> qc1 = QuantumCircuit(4); qc1.h(0); qc1.h(1); qc1.h(2); qc1.h(3)
> qc_measured = qc1.measure_all(inplace=False)
> job = Sampler().run(qc_measured, shots=10000)
> for i in range(16): print(f'|{i}>: {result.quasi_dists[0][i]}')
> ```
> Output: 16 dòng từ `|0>:0.06` … `|15>:0.0613`, tất cả ≈0.0625. (Figure: 4 wire, mỗi wire 1 H.)
</details>

---

## 📍 Cell 3 — Controlled gates & Bell

Single-qubit gate không tạo entanglement. **Controlled-$U$:** áp $U$ lên qubit-2 chỉ khi control = $\ket1$, control giữ nguyên.
**CX (CNOT):** $\ket{00}\to\ket{00}$, $\ket{01}\to\ket{01}$, $\ket{10}\to\ket{11}$, $\ket{11}\to\ket{10}$.
$$CU=\begin{pmatrix}I_{2\times2}&0\\0&U\end{pmatrix}\ (4\times4).$$
**Tạo Bell:** $\ket{00}\xrightarrow{H\,\text{on}\,q_1}\tfrac1{\sqrt2}(\ket{00}+\ket{10})\xrightarrow{CX}\tfrac1{\sqrt2}(\ket{00}+\ket{11})$.

- **Pitfall:** phải $H$ lên **control**, không phải target, mới entangle.

<details><summary>Nguyên văn — Cell 3</summary>

> Cannot make Bell from $\ket{00}$ by single-qubit ops. $CU\ket{b_1b_2}=\ket{b_2}$ if $b_1=0$, $U\ket{b_2}$ if $b_1=1$. CX: $\ket{10}\to\ket{11}$, $\ket{11}\to\ket{10}$. $CU=\begin{pmatrix}I&0\\0&U\end{pmatrix}$. Bell: init $\ket{00}$ → H on first → $\tfrac1{\sqrt2}(\ket{00}+\ket{10})$ → CX → $\tfrac1{\sqrt2}(\ket{00}+\ket{11})$.
</details>

---

## 📍 Cell 4 — Code: Bell state

`h(0); cx(0,1)`, đo. Chỉ $\ket{00}$ và $\ket{11}$, mỗi cái ~0.5:
```
|0>:0.5039  |1>:0  |2>:0  |3>:0.4961
```
Tương quan hoàn hảo — không bao giờ ra $\ket{01}/\ket{10}$ (chữ ký entanglement).

<details><summary>Nguyên văn — Cell 4 (code + output)</summary>

> ```python
> qc1 = QuantumCircuit(2); qc1.h(0); qc1.cx(0, 1)
> # measure_all, Sampler shots=10000, print distrib[i] for i in range(4)
> ```
> Output: `|0>:0.5039 |1>:0 |2>:0 |3>:0.4961`. (Figure: $q_0$ H → control •; $q_1$ ⊕.)
</details>

---

## 📍 Cell 5 — Controlled phase gate

**Phase gate** $P_\phi$: $\ket0\to\ket0$, $\ket1\to e^{i\phi}\ket1$.
**$CP_\phi$** dán phase khi cả hai = 1: $\tfrac1{\sqrt2}(\ket{00}+\ket{11})\xrightarrow{CP_{\pi/2}}\tfrac1{\sqrt2}(\ket{00}+i\ket{11})$ ($e^{i\pi/2}=i$). Đối xứng control↔target. Dùng cho **QFT**.

- **Key idea:** đổi pha, không đổi prob đo ($|i|^2=1$); hiệu ứng hiện qua interference sau.

<details><summary>Nguyên văn — Cell 5</summary>

> $\ket0\xrightarrow{P_\phi}\ket0$, $\ket1\xrightarrow{P_\phi}e^{i\phi}\ket1$. $\tfrac1{\sqrt2}(\ket{00}+\ket{11})\xrightarrow{CP_{\pi/2}}\tfrac1{\sqrt2}(\ket{00}+i\ket{11})$. Useful for quantum Fourier transform (next module).
</details>

---

## 📍 Cell 6 — Code: Bell + CP (statevector)

Bell rồi `cp(π/2, 1, 0)`, dùng `statevector_simulator` (amplitude phức):
```
(0.71+0j)|00> + (0+0.71j)|11>     (|01>,|10> = 0)
```
$0.71\approx\tfrac1{\sqrt2}$; nhánh $\ket{11}$ thành $0.71i$. Đúng $\tfrac1{\sqrt2}(\ket{00}+i\ket{11})$.

- **Pitfall:** `Aer`/`execute` là API cũ; Qiskit mới đổi `AerSimulator`+`.run`.

<details><summary>Nguyên văn — Cell 6 (code + output)</summary>

> ```python
> qc1 = QuantumCircuit(2); qc1.h(0); qc1.cx(0,1); qc1.cp(np.pi/2, 1, 0)
> backend = Aer.get_backend('statevector_simulator')
> statevector = execute(qc1, backend).result().get_statevector()
> ```
> Output: `(0.71+0.00j)|00> + (0.00+0.00j)|01> + (0.00+0.00j)|10> + (0.00+0.71j)|11>`. (Figure: $q_0$ H, CX to $q_1$, P(π/2) between wires.)
</details>

---

## 📍 Cell 7 — Toffoli (CCX)

**CCX = controlled-controlled-NOT:** lật $b_3$ chỉ khi cả $b_1,b_2=\ket1$. Hai control, một target. Gate chủ lực mô phỏng logic cổ điển.

<details><summary>Nguyên văn — Cell 7</summary>

> Tofolli gate: controlled-not with two controls; negates $b_3$ if $b_1,b_2$ both $\ket1$, else leaves unchanged.
</details>

---

## 📍 Cell 8 — Code: Toffoli → GHZ

`h(0); cx(0,1); ccx(0,1,2)`: nhánh $\ket{11}$ kích Toffoli lật qubit-2 → GHZ $\tfrac1{\sqrt2}(\ket{000}+\ket{111})$.
```
0.71|000> + 0.71|111>     (còn lại 0)
```

- **Key idea:** Bell (2 qubit) + Toffoli kéo qubit-3 vào tương quan ⇒ GHZ.

<details><summary>Nguyên văn — Cell 8 (code + output)</summary>

> ```python
> qc1 = QuantumCircuit(3); qc1.h(0); qc1.cx(0,1); qc1.ccx(0,1,2)
> # statevector printed for all 8 basis
> ```
> Output: `0.71|000> + ... + 0.71|111>` (chỉ $\ket{000},\ket{111}$). (Figure: $q_0$ H → CX $q_1$ → CCX $q_2$.)
</details>

---

## 📍 Cell 9 — No-cloning & cổng cổ điển

**No-cloning:** không có unitary $U$ sao cho $U(\ket\psi\otimes\ket0)=\ket\psi\otimes\ket\psi$ cho mọi $\ket\psi$.
*Proof:* $U(\ket\varphi\ket0)=\alpha U\ket{00}+\beta U\ket{10}=\alpha\ket{00}+\beta\ket{11}$ (tuyến tính). Nhưng clone đúng = $\ket\varphi\otimes\ket\varphi=\alpha^2\ket{00}+\alpha\beta\ket{01}+\beta\alpha\ket{10}+\beta^2\ket{11}$. Khác nhau ⇒ clone không tuyến tính ⇒ không unitary. ∎ (Destructive clone = teleportation, học sau.)

**Cổng cổ điển → quantum.** AND (2 in–1 out) không khả nghịch ⇒ thêm result qubit.
**QAND (= CCX):** $\ket{v_1v_2v_3}\to\ket{v_1\,v_2\,(v_3\oplus(v_1\land v_2))}$. Chỉ $v_1=v_2=1$ thì lật $v_3$ (vd $\ket{110}\to\ket{111}$, $\ket{111}\to\ket{110}$, còn lại giữ nguyên).

- **Key idea:** clone đòi output bậc-2 theo $(\alpha,\beta)$; unitary thì tuyến tính ⇒ bất khả.
- **Pitfall:** result qubit phải khởi tạo $\ket0$ ($v_3\oplus(v_1\land v_2)$ với $v_3=0$ = AND thuần).

<details><summary>Nguyên văn — Cell 9</summary>

> **No Cloning:** no unitary $U$ with $U(\ket\psi\otimes\ket0)=\ket\psi\otimes\ket\psi$ for all $\ket\psi$. **Proof:** $U(\alpha\ket{00}+\beta\ket{10})=\alpha\ket{00}+\beta\ket{11}$, but $\ket\varphi\otimes\ket\varphi=\alpha^2\ket{00}+\alpha\beta\ket{01}+\beta\alpha\ket{10}+\beta^2\ket{11}$ — not linear, thus not unitary. **QED** Destructive clone = teleportation.
>
> **Classical gates:** unitary preserves #outputs=#inputs. QAND over 3 qubits: $\ket{v_1v_2v_3}\to\ket{v_1v_2(v_3\oplus(v_1\land v_2))}$. Table: only $\ket{110}\leftrightarrow\ket{111}$ flip; rest identity. Implement via CCX (Tofolli).
</details>

---

## 📍 Cell 10 — Code: QAND trên uniform

`h(0); h(1); ccx(0,1,2)`: qubit-2 = $b_1\land b_2$ cho mỗi tổ hợp. Output (label $b_3b_2b_1$, amp 0.5):
```
0.50|000> + 0.50|100> + 0.50|010> + 0.50|111>     (110 → 0, đã lật sang 111)
```

- **Pitfall:** cell này in label `{b3}{b2}{b1}` (little-endian), khác cell 8 (`{b1}{b2}{b3}`). Đọc nhãn kỹ.

<details><summary>Nguyên văn — Cell 10 (code + output)</summary>

> ```python
> qc1 = QuantumCircuit(3); qc1.h(0); qc1.h(1); qc1.ccx(0,1,2)
> # statevector labels |b3 b2 b1>
> ```
> Output: `0.50|000> + 0.50|100> + 0.50|010> + 0.00|110> + 0.00|001> + 0.00|101> + 0.00|011> + 0.50|111>`. (Figure: $q_0$ H, $q_1$ H, CCX onto $q_2$.)
</details>

---

## 📍 Cell 11–12 — QOR (De Morgan) + code

$b_1\lor b_2\equiv\neg(\neg b_1\land\neg b_2)$. Recipe: NOT cả hai input → CCX → NOT lại input (**restore**) → NOT result.
Code: `h(0);h(1); x(0);x(1); ccx(0,1,2); x(0);x(1); x(2)`. Output (label $b_3b_2b_1$): result=1 mọi input trừ $00$:
```
0.50|000> + 0.50|101> + 0.50|011> + 0.50|111>
```

- **Pitfall:** quên restore input ⇒ các cổng sau tính sai.

<details><summary>Nguyên văn — Cell 11–12 (code + output)</summary>

> $b_1\lor b_2\equiv\neg(\neg b_1\land\neg b_2)$.
> ```python
> qc1.h(0); qc1.h(1); qc1.x(0); qc1.x(1); qc1.ccx(0,1,2); qc1.x(0); qc1.x(1); qc1.x(2)
> ```
> Output: `0.50|000> + 0.50|101> + 0.50|011> + 0.50|111>` (result=1 trừ input 00). (Figure: H,X per input; CCX; X back; X result.)
</details>

---

## 📍 Cell 13 — XOR, mạch tổng quát, ancilla

**QXOR = CX:** $\ket{v_1v_2}\to\ket{v_1\,(v_1\oplus v_2)}$. Không cần result qubit (đã unitary).
**Mạch Boolean tổng quát:** $k$ cổng ⇒ input qubit + result $r$ + $k$ **ancilla** ($\ket0$):
$$\ket{\vec b}\ket r\ket{0\cdots0}\to\ket{\vec b}\ket{r\oplus f(\vec b)}\ket{\cdots}.$$
Ancilla **bỏ qua**, KHÔNG đo (vẫn entangled — đo nó làm input collapse).

Ví dụ tiếp theo: $f(b_1,b_2,b_3)=(b_1\lor\neg b_2)\land(b_1\lor b_2\lor\neg b_3)$.

- **Key idea:** pattern oracle $r\oplus f$ = nền của Grover/Deutsch.

<details><summary>Nguyên văn — Cell 13</summary>

> QXOR $\ket{v_1v_2}\to\ket{v_1(v_1\oplus v_2)}$ = CX, no result qubit needed. Classical circuit of $k$ gates → input qubits + result $r$ + ancilla $q_1\ldots q_k$: $\ket{\vec b}\ket r\ket{0\cdots0}\to\ket{\vec b}\ket{r\oplus f(\vec b)}\ket{\cdots}$. Ancilla init $\ket0$, ignored, never measured (stays entangled). $f=(b_1\lor\neg b_2)\land(b_1\lor b_2\lor\neg b_3)$.
</details>

---

## 📍 Cell 14 — Code: mạch cho $f$

Helper `apply_qor2(qc, b1, neg1, b2, neg2, anc)` (OR có cờ phủ định) + `apply_qand2` (= ccx). Register: `b[3]`, `q[3]` ancilla, `r[1]` = 7 qubit. Lắp:
```
qor2(b0,F, b1,T, q0)   # b1 ∨ ¬b2
qor2(b0,F, b1,F, q1)   # b1 ∨ b2
qor2(q1,F, b2,T, q2)   # (b1∨b2) ∨ ¬b3
qand2(q0, q2, r)       # = f
```
Output = **hình mạch** (không có số).

- **Pitfall:** $q1$ (kết quả clause 2) tái dùng làm input clause 3 — ancilla ghép tầng.

<details><summary>Nguyên văn — Cell 14 (code)</summary>

> ```python
> def apply_qor2(qc, b1, neg1, b2, neg2, anc):
>     if not neg1: qc.x(b1)
>     if not neg2: qc.x(b2)
>     qc.ccx(b1, b2, anc)
>     if not neg1: qc.x(b1)
>     if not neg2: qc.x(b2)
>     qc.x(anc)
> def apply_qand2(qc, b1, b2, anc): qc.ccx(b1, b2, anc)
> inputs=QuantumRegister(3,'b'); ancilla=QuantumRegister(3,'q'); res=QuantumRegister(1,'r')
> apply_qor2(qc, inputs[0],False, inputs[1],True,  ancilla[0])
> apply_qor2(qc, inputs[0],False, inputs[1],False, ancilla[1])
> apply_qor2(qc, ancilla[1],False, inputs[2],True, ancilla[2])
> apply_qand2(qc, ancilla[0], ancilla[2], res[0])
> ```
> Output: hình mạch 7-qubit (không text/số).
</details>

---

## 📍 Cell 15 — Quantum parallelism

Uniform 3-qubit $\tfrac1{\sqrt8}\sum\ket{\cdot}$ qua mạch $f$:
$$\tfrac1{\sqrt8}\big(\ket{000}\ket{f(0,0,0)}+\cdots+\ket{111}\ket{f(1,1,1)}\big).$$
Tính $f$ **song song trên cả 8 input**. Giới hạn: đo chỉ ra **một** $(\vec b, f)$ ngẫu nhiên; không truy cập trực tiếp từng thành phần.

- **Key idea:** parallelism "miễn phí" nhưng **đọc** mới khó ⇒ phải khuếch đại biên độ trước khi đo (Cell 18).

<details><summary>Nguyên văn — Cell 15</summary>

> Uniform $\tfrac1{\sqrt8}(\ket{000}+\cdots+\ket{111})$ → output $\tfrac1{\sqrt8}(\ket{000}\ket{f(0,0,0)}+\cdots+\ket{111}\ket{f(1,1,1)})$ — computes $f$ in parallel. *(warning)* cannot access components directly; measuring yields one at random; partial measure of result yields $\ket0/\ket1$ + states collapsing to inputs giving that output.
</details>

---

## 📍 Cell 16–17 — Code: đo result + histogram

Cell 16: thêm `create_uniform` ($H$ lên 3 input) + đo result vào `ClassicalRegister z`. Output = hình mạch.
Cell 17: transpile `aer_simulator`, `plot_histogram` — **2 cột** (result 0 / 1), chiều cao ∝ số input cho mỗi giá trị. *(transcript không mang ảnh histogram.)*

<details><summary>Nguyên văn — Cell 16–17 (code)</summary>

> ```python
> def create_uniform(qc, bits):
>     for i in bits: qc.h(i)
> res_measured = ClassicalRegister(1, 'z')
> create_uniform(qc, [inputs[0],inputs[1],inputs[2]]); # build f; qc.measure(res, res_measured)
> circ = transpile(qc, Aer.get_backend('aer_simulator'))
> counts = simulator.run(qc).result().get_counts(circ)
> plot_histogram(counts, title='result counts (1000 simulations)')
> ```
> Output: Cell 16 = hình mạch; Cell 17 = histogram 2 cột (0/1). Không có text số.
</details>

---

## 📍 Cell 18 — Tới Grover

Khai thác parallelism: tính $f$ rồi dùng unitary **khuếch đại biên độ** state cần, **dập** state không cần, rồi đo ⇒ ra $\vec b$ với $f=1$ xác suất cao. Thuật toán đó = **Grover** (học tiếp).

<details><summary>Nguyên văn — Cell 18</summary>

> Encode $\varphi$ as $\ket{\vec b}\ket0\xrightarrow U\ket{\vec b}\ket{\varphi(\vec b)}$; boost amplitude where $\varphi=true$, damp false; measure to get $\vec b$ with $f(\vec b)=1$ w.h.p. This is the Grover search algorithm — studied next.
</details>

---

## How to actually study this

- **Read order:** thẳng từ trên xuống, mỗi mục xây trên mục trước. ~40 phút + self-check.
- **Khó nhất:** chứng minh Bell-không-tách & no-cloning (cùng kiểu tuyến tính-vs-phi-tuyến); thứ tự bit Qiskit (little-endian) — luôn nhìn nhãn `|...>` trong code.
- **Tiếp theo:** tự kiểm CX biến $\ket{10}\to\ket{11}$; nhớ pattern oracle $\ket{\vec b}\ket0\to\ket{\vec b}\ket{f(\vec b)}$ + "amplify rồi đo" cho **Grover**.
- **Code env:** notebook dùng API Qiskit cũ (`Aer`, `execute`); bản mới đổi `AerSimulator`/`.run`. Lý thuyết không đổi.
