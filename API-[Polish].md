## Spis funkcji
- [Rejestracja biblioteki](https://github.com/KrzysztofZawisla/WasmQuery/wiki/API-%5BPolish%5D#funkcja-do-rejestracji-biblioteki)

### Funkcja do rejestracji biblioteki
Sygnatura funkcji
```ts
registerWasmQuery(selectors?: string | string[]): null;
```
Przykład wykorzystania
```js
registerWasmQuery(); // rejestruje bibliotekę pod znakiem $
registerWasmQuery("wasmQuery"); // rejestruje bibliotekę pod podaną przez użytkownika nazwę
registerWasmQuery(["$", "wasmQuery", "test"]); // rejestruje bibliotekę pod wiele nazw naraz
```