## Spis funkcji
- [Rejestracja biblioteki](https://github.com/KrzysztofZawisla/WasmQuery/wiki/API-%5BPolish%5D#funkcja-do-rejestracji-biblioteki)
- [shortQuery](https://github.com/KrzysztofZawisla/WasmQuery/wiki/API-%5BPolish%5D#modu%C5%82-shorquery)
  - [Ogólna składnia](https://github.com/KrzysztofZawisla/WasmQuery/wiki/API-%5BPolish%5D#og%C3%B3lna-sk%C5%82adnia)

### Funkcja do rejestracji biblioteki
Aby zaimplementować rozwiązania z biblioteki musisz ją najpierw zarejestrować. Bez tego nie będziesz miał dostępu do funkcji w niej zawartych. Jest to forma inicjalizacji biblioteki.

Sygnatura funkcji:
```ts
registerWasmQuery(selectors?: string | string[]): string | string[];
```
Przykład wykorzystania:
```js
registerWasmQuery(); // rejestruje bibliotekę pod znakiem $
registerWasmQuery("wasmQuery"); // rejestruje bibliotekę pod podaną przez użytkownika nazwę
registerWasmQuery(["$", "wasmQuery", "test"]); // rejestruje bibliotekę pod wiele nazw naraz
```
[Odpowiednik w GO](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryRegisterLibrary.go) jest dostępny w pakiecie `core` i pliku `wasmQueryRegisterLibrary.go` pod funkcją o nazwie `WasmQueryRegisterLibrary`

***

## Moduł shorQuery
### Ogólna składnia
```js
$("selector").funkcja();
```
Kilka przykładowych wywołań funkcji na zbiorze DOM elementów:
```js
$(".test").css("color", "red");
$("#test").attr("src", "https://www.youtube.com/watch?v=dQw4w9WgXcQ");
$("input").val("taco, burrito, etc.");
$("a").href("https://www.youtube.com/watch?v=PGNiXGX2nLU");
```
Jeśli chcemy wywołać tylko na jednym DOM elemencie daną funkcję możemy podać indeks tablicy np.:
```js
$(".test")[0].css("color", "fuchsia");
$("#test")[1].toggleClass("alert");
$("input")[2].css("border-radius", "15px");
$("h2")[3].hide();
```