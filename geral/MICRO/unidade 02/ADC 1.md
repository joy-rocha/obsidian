
---

Essa fórmula é usada para fazer o **escalonamento (ou conversão de escala)** da leitura digital do **ADC** para o **valor real de uma grandeza física** (como temperatura em °C, pressão em bar, distância em cm, etc.) medida por um sensor.

$$ F = \frac{C}{2^N - 1} \times (F_2 - F_1)$$

- **\(F\)**: É o **valor real da grandeza física** que você quer descobrir.
- **\(C\)**: É o **código digital retornado pelo ADC** (o valor lido no registrador `DR`, que varia de \(0\) até \(2^N - 1\)).
- **\(2^N - 1\)**: É o **código máximo do ADC** para uma resolução de \(N\) bits (por exemplo, **\(4095\)** em 12 bits).
- **\(F_1\) e \(F_2\)**: São os **limites mínimo e máximo da grandeza física** que o sensor consegue medir (quando a tensão varia de (0V) a (V_ref).

---
