# REPOSITORIO-UML
Actividad entornos
```mermaid
classDiagram
  classProducto {
    -String nombre
    -double precioBase
    +Producto (String nombre, double precioBase)
    +getPrecioBase() double
}
  class calculadoraIVA {
    -double IVA
    +calcularPrecioFinal(double precio) double
}

  class Main {
    -double (args : String[]) void
}

Main ..> Producto: "instancia"
Main ..>CalculadoraIVA : "usa"
Main ..> Scanner : "usa"
