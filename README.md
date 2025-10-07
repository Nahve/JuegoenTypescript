# 🎯 Juego "Adivina el Número" — TypeScript Edition

Este proyecto es una recreación en **TypeScript** del clásico juego **“Adivina el número”**, inspirado en el tutorial de **MDN Web Docs**.

El objetivo es simple: el juego elige un número aleatorio entre **1 y 100**, y el jugador dispone de **10 intentos** para adivinarlo.

Durante la partida:

* Se indica si el número ingresado es **correcto**, **mayor** o **menor** al número secreto.
* Se muestra un **historial de intentos** para seguir el progreso.

Cuando el jugador acierta o se queda sin intentos, la partida termina y se habilita un botón para **reiniciar el juego**.

---

## 🕹️ Cómo jugar

1. El juego genera automáticamente un número aleatorio entre **1 y 100**.
2. El jugador ingresa su número y presiona **“Enviar respuesta”**.
3. El sistema responde si el número es demasiado **alto**, **bajo** o **acertado**.
4. Cada intento se agrega al historial visible en pantalla.
5. El juego finaliza cuando el jugador adivina el número o alcanza los **10 intentos**.
6. Al terminar, se puede comenzar una **nueva partida** con un solo clic.

---

## 📁 Estructura del proyecto

* **index.html** → Contiene la estructura principal del sitio web.
* **src/main.ts** → Lógica del juego escrita en TypeScript.
* **dist/main.js** → Código JavaScript compilado para el navegador.
* **tsconfig.json** → Configuración del compilador TypeScript.

---

## ⚙️ De JavaScript a TypeScript

Esta versión toma como base el proyecto original en **JavaScript**, pero se reescribió en **TypeScript** para aprovechar sus ventajas:

### 🔸 Tipado estático

Cada variable y función define explícitamente su tipo, lo que ayuda a prevenir errores comunes.

```ts
let randomNumber: number = Math.floor(Math.random() * 100) + 1;

function checkGuess(): void {
  // Lógica del juego
}
```

### 🔸 Ventajas adicionales

* Detección temprana de errores durante el desarrollo.
* Mejor autocompletado y documentación en editores como VS Code.
* Código más mantenible y fácil de escalar.

---

## 🚀 Objetivo del proyecto

Este ejercicio busca demostrar cómo **migrar un proyecto sencillo en JavaScript a TypeScript**, aplicando buenas prácticas de tipado y organización de código.

---

