# OASIs report: maxTile, round 5

- Date: 2026-11-18 16:26
- Model: `nvidia/nemotron-3-ultra-550b-a55b:free`
- Precondition: `java.util.Arrays.stream(board).allMatch(v -> v == 0 || (v >= 2 && (v & (v - 1)) == 0))`

## Program

```java
public class Subject {

    /**
     * Returns the highest tile of a 2048 board given as a flat array.
     * Empty cells are 0, so an empty board returns 0.
     */
    public static int maxTile(int[] board) {
        int max = 0;
        for (int v : board) {
            if (v > max) {
                max = v;
            }
        }
        return max;
    }
}
```

## Assertion

```java
java.util.Arrays.stream(board).allMatch(v -> v <= result) && (result == 0 || java.util.Arrays.stream(board).anyMatch(v -> v == result))
```

## Result

**False-positive search:** no counterexample found.

**False-negative search:** no counterexample found.

**Verdict:** no evidence that the assertion is too strong or too weak.

Next step (developer): edit the assertion in `cases/max_tile/case.json` and run the tool again for a new round, or stop here and keep this assertion.

**Qué significa la postcondición:** Ninguna ficha es mayor que el resultado y el resultado es una de las fichas (o 0 si no hay fichas): es la definición de máximo.

**Decisión:** No se encontró evidencia de que sea demasiado fuerte ni demasiado débil, así que la elegimos como postcondición final y no la cambiamos.
