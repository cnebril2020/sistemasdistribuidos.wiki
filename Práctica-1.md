# Práctica 1 - Carlos Nebril

## Códigos

### 1. Área

En este caso se nos presenta un código el cuál consiste en calcular el área de un rectángulo sabiendo su longitud y anchura. El código es el siguiente:

```go
package main
import "fmt"
func main() {
   const LENGTH int = 10
   const WIDTH int = 5
   var area int
   area = LENGTH * WIDTH
   fmt.Printf(”Valor del área: %d", area)
}
```



