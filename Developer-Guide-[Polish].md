## Spis treści
- [Zasady utrzymania kodu]()
- [Podział zawartości na pakiety]()
   - [Pakiet główny]()
   - [Pakiet core]()
      - [WasmQueryRegisterLibrary]()
   - [Pakiet shortQuery]()
   - [Pakiet timeQuery]()
- [Nazwy zmiennych]()
- [Template]()
- [Wtyczka]()

## Podział zawartości na pakiety
### Pakiet główny
W skład tego pakietu wchodzi tylko plik `main.go` który zawiera funkcję główna. Jest odpowiedzialny za komunikacje z JavaScript'em poprzez channel, wywołanie funkcji inicjalizującej podstawowe wartości dla ustawień, oraz zarejestrowaniu do JavaScript'u globalnej funkcji `registerWasmQuery();`.
### Pakiet core
W skład tego pakietu wchodzą najbardziej podstawowe funkcje związane z [rejestrowaniem](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryRegisterLibrary.go)/[wyrejestrowaniem biblioteki](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryDisableLibrary.go). Poza tym pakiet jest związany z zwalnianiem z pamięci [pakietów](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryDisableLibrary.go)/[funkcji](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryDisableLibrary.go) oraz [zmianą ustawień dla biblioteki](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQuerySettingsSwitcher.go).
## Template dla funkcji w GO
### Template dla funkcji obsługującej pojedynczy element w GO
Nazwa pliku:
```txt
prefix(wasmQuery)+nazwa funkcjonalności.go
```
np.:
```txt
wasmQueryCSS.go
```
Template w GO:
```go
// nazwa pakietu (wszystko małymi literami)
package shortquery

// importy przy czym "syscall/js" piszemy zawsze
import (
	"syscall/js"
        //dodatkowe importy
	"github.com/KrzysztofZawisla/WasmQuery/settings"
)

// WasmQueryNazwaFunkcjonalności is a function from (nazwa modułu) module. This function (opis co robi). (dodatkowe warunki, które trzeba spełnić aby ją wykonać)
func WasmQueryCSS(this js.Value, args []js.Value) interface{} {

}