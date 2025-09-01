# Fundamentos

1. [Processo de compilação](#processo-de-compilação)
2. [Stack, Heap e Ponteiros](#stack-e-heap-e-ponteiros)
3. [Closure](#closure)
4. [Packages](#packages)
5. [Nomes públicos e privados](#nomes-públicos-e-privados)
6. [Funções](#funções)
7. [Variáveis](#variáveis)
8. [Sistema de tipos e Constantes](#sistema-de-tipos-e-constantes)
9. [Arrays](#arrays)
10. [Slices](#slices)
11. [Mapas](#mapas)
12. [Loops](#loops)
13. [Condicionais IFs](#condicionais-ifs)
14. [Switch](#switch)
15. [Defer](#defer)
16. [Concorrência vs Paralelismo](#concorrencia-vs-paralelismo)
17. [Goroutines](#goroutines)


## Processo de compilação

Os computadores precisam de código de máquina, eles não entendem inglês ou mesmo Go. Para isso, precisamos converter nosso código de alto nível (Go) em linguagem de máquina, que na verdade é apenas um conjunto de instruções que algum hardware específico pode entender. No caso, a CPU.

O trabalho do compilador Go é pegar o código Go e produzir código de máquina, um arquivo .exe no Windows ou um executável padrão no Mac/Linux.
<img width="753" height="288" alt="Captura de Tela 2025-07-31 às 12 47 14" src="https://github.com/user-attachments/assets/fa477106-2cb9-4d01-adbf-1e4d5c50c037" />

## Stack, Heap e Ponteiros

- Stack (pilha)

  - Armazena variáveis locais e chamadas de função;
  - Cresce e encolhe automaticamente, aplicacando o conceito de (LIFO: Last Inm First Out).

- HEAP

  - Usado para armazenar objetos ou dados cujo tempo de vida não é determinado de forma clara.

- Ponteiro

  - Um endereço alocado na memória.

Exemplo

```go
package main

import "fmt"

func criaNumero() *int {
    numero := 42
    return &numero
}

func main() {
    valor := criaNumero()
    fmt.Println(*valor)
}
```

🔍 Etapas do que acontece em tempo de execução

1. Função `criaNumero()` é chamada

   - Uma nova área da stack é criada para armazenar as variáveis

2. A variável `numero` é criada com valor 42

   - Inicialmente, ela poderia estar na stack, porque é uma variável local.

3. O `&numero` é retornado

   - É retornando um ponteiro para `numero`, ou seja, a variávl precisa sobreviver mesmo depois que a função `criaNumero()` terminar.

4. Go faz escape analysis

   - O compilador detecta que `numero` precisa continuar existindo após o fim da função. Então ele move a variável do stack para o heap.

5. O ponteiro é retornado para `main()`

   - Esse ponteiro aponta para uma área no heap, onde o valor 42 está armazenado.

## Closure

As funções Go podem ser fechamentos. Um fechamento é um valor de função que faz referência a variáveis de fora de seu corpo. A função pode acessar e atribuir às variáveis referenciadas; nesse sentido, a função está "ligada" às variáveis.

```go

package main

import "fmt"

func closure () func () {
	x := 10
	var funcao = func() {
		fmt.Println(x)
	}

	return  funcao

}

func main () {

	x := 20
	fmt.Println(x)

	imprimirX := closure()

	imprimirX()
}

//output: 20
//output: 10
```

## Packages

- Todos arquivo deve ter declaração de pacote na primeira linha
- Comentários devem ser colocados antes do nome do pacote

```go
package main

import "fmt"

func main() {
  fmt.Println("Olá, mundo!")
}

```

- Pacotes podem ser importados e renomeados;

```go
package main

import (
 meupacote "package-exemplo/json"
 "fmt"
)

 func main (){
 	fmt.Println("Hello world")

 	meupacote.PackageExemplo
 }
```

- Em Go não importamos arquivos separadamente, mas nomeamos o nome do pacote.

## Nomes públicos e privados

A primeira letra do nome determina se é público ou privado. Nomes com a primeira letra maiúscula são públicos, enquanto minúsculas são privados. Exceções incluem o pacote main, usado apenas para executáveis, e pacotes dentro da pasta internal, acessíveis apenas internamente.

```go
// Exemplo de um nome público
var Foo = "Hello World"

// Exemplo de um nome privado
var foo = "Hello World"

```

## Funções

Uma função é uma seção do código que, uma vez definida, pode ser reutilizada. Uma função pode ser simples; retornar múltiplos valores e variádicas e higher order.

- Função Higher Order:

```go
package main

func main () {
	x := somar(2)(1)
	fmt.Println(x)
}

func somar(a int) func(int) int{
	return func(b int) int {
		return a + b
	}
}
```

- Função variádicas

```go
package main

func main () {
  media()
}

numeros := [2]{1,2}

func media (numeros, ...float64) float64 {
total := 0.0
	for _, num := range numeros {
		total := num
	}
	return total/float64(len(numeros)
}

```

## Variáveis

Valores que são armazenados em memória

```go
//  com inferência de tipo
var number int = 10

var number = 10

// inicialização automática
s := 10

// reatribuindo o valor
s = 12
```

## Sistema de tipos e Constantes

Tipos:

```markdown
bool
int int8 int16 int64. -> número inteiro positivos e negativos
uint uint8 uint16 uint32 uint64 uintptr -> inteiro que são apenas positovo
byte
float32 float64
rune -> caracter
complex64 complex128
```

Constantes:
Uma vez criada o valor não é mais alterado

```go
package main

import "fmt"

const serverPort = 3333

func main() {
  fmt.Println(serverPort)
}
```

## Arrays

São uma estrutura de dados que representa um espaço contínuo na memória. Eles armazenam vários elementos do mesmo tipo e têm tamanho constante. Não é permitido alterar o tamanho do Array. Em Go, existem também os Slices, que são Arrays dinâmicos.

```go

package main

import "fmt"

func main () {
	arr := [4]int{1, 2, 3, 4}

	foo(arr)

	fmt.Println(arr)
}

func foo([4]int){
	arr[0] = 123
}

// output 1, 2, 3, 4
```

Arrays passados por ponteiros

```go

package main

import "fmt"

func main () {
	arr := [4]int{1, 2, 3, 4}

	foo(&arr)

	fmt.Println(arr)
}

func foo(slice *[4]int){
	arr[0] = 123
}

// output 123, 2, 3, 4
```

## Slices

Slice são semelhantes a arrays, mas são mais flexíveis

```go

package main

import "fmt"

func main () {
  slice := []int{1, 2, 3, 4}

  fmt.Println(slice)
}
```

Função `append` em `slice` funciona dinamicamente

```go

package main

import "fmt"

var filmesFromDB = []string {
	"Harry Potter e a Pedra Filosofal",
	"Homem Aranha",
	"Titanic",
	"Gladiador",
	"O Sexto Sentido",
	"Se Beber não case",
	"Esqueceram de mim",
	"Sherk",
	"A Branca de Neve e os Sete anoes",
	"Cinderela",
}

func main() {
	resultsFromApi := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

	var filmes []string

	for _, id := range resultsFromApi {
		filme := filmesFromDB[id]

		fmt.Println(len(filmes), cap(filmes))

		filmes = append(filmes, filme)

		fmt.Println(len(filmes), cap(filmes))
	}

	fmt.Println(filmes)
}

// output
0 0
1 1
1 1
2 2
2 2
3 4
3 4
4 4
4 4
5 8
5 8
6 8
6 8
7 8
7 8
8 8
8 8
9 16
panic: runtime error: index out of range [10] with length 10

```

<br>Observação</br>

A função append sempre que precisa realocar o slice ele dobra a capacidade do slice
Todas as vezes que aumenta o tamanho do slice uma locacação de memória é feita. Para evitar este problema é possivel pré alicar em memória

## Mapas

- Mapas são coleções desordenadas de pares chave:valor.
- A declaração é feita com a palavra-chave map[TipoDaChave]TipoDoValor.
- A chave precisa ser de um tipo comparável (como string, int, bool, etc).

```go

package main

import "fmt"

func main() {
	m := make(map[string]string)
	m["Fulano"] = "tal"

	valor := m["tal"]
	fmt.Println(m)

}
```

Acessando valores e verificando existência

```go

package main

import "fmt"

func main() {
	m := make(map[string]string)
	m["Fulano"] = "tal"

	valor, ok := m["Fulano"]
	fmt.Println(m)

}

```

Utilizando `delete`

```go

package main

import "fmt"

func main() {
	m := make(map[string]string)
	m["Pedro"] = "Pessoa"

	valor := m["Pedro"]

	delete(m, ["Pedro"])
	fmt.Println(m)

}

```

Utilizando `clear`

```go
package main

import "fmt"

func main() {
	var f float64
	f := math.NaN()

	f2 := math.NaN()

	m:= map[float64]string{
		f: "Pedro",
		f2: "Pessoa"
	}

	valor, ok := m[f]

	clear(valor)

	fmt.Println(m)
}
```

Interando sobre um mapa

```go
package main

import "fmt"

func main() {
	m:= map[string]string{
		"Pedro": "Pessoa",
		"Joaoqui": "Pedro"
	}

	for k, v := range m {
		fmt.Println(k, v)
	}
}

```

## Loops

Os Loops permitem interar sobre um valor, em Go podemos utilizar a palavra `for`

```go
package main

import "fmt"

func main () {
	i := 1

	for i := 0; i <= 20; i+=2 {
		fmt.Printf("%d ", i)
	}
}

```

```go
package main

import "fmt"

func main () {
  funcsSalario()
}

func funcsSalario () {
	funcionarios := map[string]float64{
		"Jonh": 1233.32,
		"Maria": 23323.21,
		"Matheus": 45455.54,
	}

	funcionarios["Pedro"] = 2323.32

	for name, salario := range funcionarios {
		fmt.Println(name, salario)
	}
}

```

## Condicionais IFs

As condicionais são utilizadas para validar se um valor é true ou false. Em Go as chaves são obrigatórias e que é possível declarar variáveis dentro da condição if.
Além disso em Go é permitido usar o conceito de short statement.

```go
package main

import "fmt"

func main () {
  x =: true

  if x {
    fmt.Println("legal")
  }
  fmt.Println("chato")
}

```

```go
package main

import "fmt"

func main () {
  x =: true

  if x {
    fmt.Println("legal")
  }
  fmt.Println("chato")
}

```

## Switch

Switch Statements em Go são uma forma concisa de substituir vários if-elses. Em Go, apenas o caso selecionado é executado, sem a necessidade de colocar break no final de cada caso.

```go

package main

import "fmt"

func main () {
  t := time.Now()

  	switch {
  	case t.Hour() < 12:
  	fmt.Println("Bom dia")

  	case t.Hour() < 18:
  		fmt.Println("Boa tarde")

  	default:
  		fmt.Println("Boa noite")
  	}
}

```

## Defer

Defer adia a chamada de uma função até que a função principal retorne. Os argumentos são avaliados imediatamente, mas a função é chamada apenas após o retorno da função principal. O Defer segue a ordem Last In First Out. Foi demonstrado como o Defer pode ser útil para liberar recursos, evitando repetições de código. O escopo do Defer está sempre atrelado à função ao redor dele.

```go
package main

import "fmt"

func obterValorAprovado(numero int) int {

	defer fmt.Println("fim")

	if numero > 5000 {
		fmt.Println("Valor alto...")
		return 5000
	}
		fmt.Println("Valor baixo...")
		return numero
}

func main() {
	defer fmt.Println("world")

	fmt.Println("hello")
	fmt.Println(obterValorAprovado(5000))
}

```

## Concorrencia vs Paralelismo

- **Concorrência**: capacidade de lidar com múltiplas tarefas ao mesmo tempo (intercalando execução).
      
- **Paralelismo**: execução real de várias tarefas simultâneas em múltiplos núcleos de CPU.


## Goroutines

- São **funções leves** que rodam de forma concorrente.
- Criadas com a palavra-chave `go`.
- São muito mais leves que threads tradicionais.
- Sempre introduzem **concorrência**; podem trazer **paralelismo** se o 		        hardware/runtime permitir.

```go
package main

import (
	"fmt"
	"time"
)

func diga(msg string) {
	for i := 1; i <= 3; i++ {
		fmt.Println(msg, "→", i)
		time.Sleep(time.Second)
	}
}

func main() {
	go diga("Olá de uma goroutine") // roda concorrente
	diga("Olá da função main")      // roda na main
}

//output

Olá da função main → 1
Olá de uma goroutine → 1
Olá da função main → 2
Olá de uma goroutine → 2


```


