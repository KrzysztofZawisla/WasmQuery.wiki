## Spis treści
- [Zasady utrzymania kodu]()
- [Podział zawartości na pakiety]()
   - [Pakiet core]()
   - [Pakiet shortQuery]()
   - [Pakiet timeQuery]()
- [Nazwy zmiennych]()
- [Template]()
- [Wtyczka]()

## Podział zawartości na pakiety
### Pakiet core
W skład tego pakietu wchodzą najbardziej podstawowe funkcje związane z [rejestrowaniem](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryRegisterLibrary.go)/[wyrejestrowaniem biblioteki](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryDisableLibrary.go). Poza tym pakiet jest związany z zwalnianiem z pamięci [pakietów](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryDisableLibrary.go)/[funkcji](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQueryDisableLibrary.go) oraz [zmianą ustawień dla biblioteki](https://github.com/KrzysztofZawisla/WasmQuery/blob/master/src/go-src/core/wasmQuerySettingsSwitcher.go).
