## Spis treści
- [Zasady utrzymania kodu]()
- [Podział zawartości na pakiety](https://github.com/KrzysztofZawisla/WasmQuery/wiki/Developer-Guide-%5BPolish%5D#podzia%C5%82-zawarto%C5%9Bci-na-pakiety)
   - [Pakiet główny](https://github.com/KrzysztofZawisla/WasmQuery/wiki/Developer-Guide-%5BPolish%5D#pakiet-g%C5%82%C3%B3wny)
   - [Pakiet core](https://github.com/KrzysztofZawisla/WasmQuery/wiki/Developer-Guide-%5BPolish%5D#pakiet-core)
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
