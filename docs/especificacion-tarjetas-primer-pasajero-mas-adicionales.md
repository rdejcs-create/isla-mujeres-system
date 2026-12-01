> Estado: borrador v1
> Convención: P1 = primer pasajero; PA = pasajero adicional.

# Convenciones y especificación: Tarjetas Holbox Express y Grand Costa Maya Express

## 1. Convención de idioma

- **Código en inglés:** identificadores, nombres de campos, enums, funciones, endpoints.
- **Comentarios en español:** especialmente el *porqué* del negocio (reglas, políticas, promociones).
- **Textos de UI en español:** lo que ve el usuario final.
- **Nombres comerciales se mantienen tal cual:** "Holbox Express", "Grand Costa Maya Express".

> Regla: no mezclar idiomas dentro de un mismo identificador. Si hay duda, el identificador va en inglés.

---

## 2. Contexto

La plataforma ya tiene 3 tarjetas de producto con su propia mecánica de cotización.
Se agregan 2 tarjetas nuevas con una mecánica distinta:

- **Holbox Express**
- **Grand Costa Maya Express**

Ambas comparten mecánica: **primer pasajero + pasajeros adicionales**.
Se diferencian por **nombre e imagen** y tienen **P1 y PA independientes**.

Son tarifas **promocionales**; se anticipa una futura migración al formato tipo
"Isla Mujeres Express" (segmentación por tramos/capacidad), por lo que el modelo
se diseña para soportar tramos desde el inicio (hoy con un solo tramo plano).

---

## 3. Reglas de negocio

1. `total = P1 + (N - 1) × PA` para N entre 1 y 16.
2. `N = 1` => solo se cobra P1.
3. `N` debe ser **entero ≥ 1**. Se rechazan 0, negativos y decimales.
4. **Límite inclusivo:** `N = 16` se cotiza automático; `N > 16` requiere **cotización especial**.
5. **Ida/vuelta:** se **duplica** el total (P1 y PA).
6. **Redondeo:** a 2 decimales (provisional, centralizado para poder cambiarlo).
7. **Impuestos:** **no** forman parte de la cotización; se aplican después con el mismo mecanismo que las otras tarjetas.
8. **P1 y PA son independientes por tarjeta**, aunque sus valores coincidan.

---

## 4. Modelo de datos

```ts
type Mechanics = "first_passenger_plus_additional";

interface RateTier {
  from: int;    // primer pasajero del tramo (hoy: 2)
  to: int;      // último pasajero del tramo (hoy: 16)
  price: decimal; // PA del tramo
}

interface Rate {
  firstPassenger: decimal; // P1
  tiers: RateTier[];       // hoy un solo tramo => PA plano
  currency: string;        // ISO 4217
}

interface Card {
  id: string;
  name: string;                 // "Holbox Express" | "Grand Costa Maya Express"
  image: string;                // asset con nombre generado (mismo mecanismo que las otras)
  mechanics: Mechanics;         // campo explícito: el motor elige fórmula por dato
  rate: Rate;
  promotionValidity?: { from: date; to: date };
  active: boolean;
  maxPassengersAuto: 16;
}