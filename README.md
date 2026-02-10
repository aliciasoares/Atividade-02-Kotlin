# Atividade-02-Kotlin
# Lista de Exercícios
## 1

```kotlin
fun main() {
  print("insira um número (1/2)")
  val num1 = readln().toDouble()
   print("insira um número (2/2)")
  val num2 = readln().toDouble()
  val diferenca = num1 - num2
  
  println("O resultado da diferença é $diferenca")
  
  
}
```
## 2 

```kotlin
fun main() {
  print("Insira seu nome ")
  val nome = readln().toString()
   print("Insira seu sobrenome ")
  val sobrenome = readln().toString()
  val nome_completo = nome + sobrenome
  
  println("O seu nome completo é $nome_completo")
  
}

```

## 3 

```kotlin
fun main() {

    print("Insira um valor (1 de 2): ")
    val num1 = readln().toFloat()

    print("Insira um valor (2 de 2): ")
    val num2 = readln().toFloat()

 
    
    var adicao = num1 + num2 
    var subtracao = num1 - num2 
    var multiplicacao = num1 * num2
    var divisao = num1 / num2
    
    println("Resultados:")
    println("adição: $adicao")
    println("subtração: $subtracao")
    println("multiplicação: $multiplicacao")
    println("divisão: $divisao")

}

```
## 4
```kotlin
import kotlin.math.pow
fun main() {

    print("Insira o valor do lado do quadrado ")
    val lado = readln().toDouble()
    var area_quadrado = lado.pow(2.0)
    
    print("A área do quadrado é $area_quadrado.")

}
```
## 5 
```kotlin
import kotlin.math.pow
fun main() {

    print("Insira o valor da base do triângulo ")
    val base = readln().toFloat()
    print("Insira o valor da altura do triângulo ")
    var altura = readln().toFloat()
    var area_triangulo = (base * altura) /2
    print("A área do triângulo é $area_triangulo.")

}
```
## 6 
```kotlin
fun main() {
    print("Insira seu peso. (Ex: 40) ")
    val peso = readln().toFloat()
    print("Insira sua altura. (Ex: 1.60) ")
    val altura = readln().toFloat()
    val imc = peso / (altura * altura)
    
    println("Seu IMC é $imc")
 } 
```
## 7
```kotlin
fun main() {
    print("Insira sua idade em dias(Ex: 7305: ")
    val idade_dias = readln().toInt()

    val anos = idade_dias / 365
    var resto = idade_dias % 365

    val meses = resto / 30
    val dias = resto % 30

    println("\nResultado:")
    println("anos: $anos")
    println("meses: $meses")
    println("dias: $dias")
}
```
## 8
```kotlin
fun main() {
    print("Insira a primeira nota do aluno: ")
    val nota1 = readln().toDouble() 
    print("Insira a segunda nota: ")
    val nota2 = readln().toDouble() 
    print("Digite a terceira nota: ")
    val nota3 = readln().toDouble() 
    val mediaFinal = (nota1 + nota2 + nota3) / 3
    
    println("\nA média final do aluno é: %.2f".format(mediaFinal))
}

```

## 9 
```kotlin
fun main() {
    print("Insira o tempo de duração do evento da fábrica (em segundos): ")
    
    val tempo_total = readln().toInt() 
    val horas = tempo_total / 3600
    val resto_horas = tempo_total % 3600
    val minutos = resto_horas / 60
    val segundos = resto_horas % 60

    println("\O evento durou:")
    println("horas: $horas")
    println("minutos: $minutos")
    println("segundos: $segundos")
}
```
## 10

