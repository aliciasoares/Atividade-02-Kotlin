# Lista de Exercícios -Atividade 2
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
```kotlin
import kotlin.math.sqrt
import kotlin.math.pow

fun main() {

    print("Insira dois valores para o ponto P1 ")
    var x1 = readln().toDouble()
    var y1 = readln().toDouble()
    print("Insira dois valores para o ponto P2 ")
    var x2 = readln().toInt()
    var y2 = readln().toInt()
    
    val distancia = sqrt((x2 - x1).pow(2) + (y2 - y1).pow(2))

    
    println("A distância entre os dois pontos é de $distancia")
    
    
}
```

## 11
```kotlin
import kotlin.math.sqrt
import kotlin.math.pow

fun main() {

    print("Insira um valor para A ")
    var A = readln().toFloat()
    print("Insira um valor para B ")
    var B = readln().toFloat()
    print("Insira um valor para C ")
    var C = readln().toFloat()
    
    val R = (A + B).pow(2)
    val S = (B + C).pow(2)
    
    val D = (R + S) / 2
    
    println("O resultado da expressão é $D")
       
}
```
## 12
```kotlin
import kotlin.math.sqrt
import kotlin.math.pow

fun main() {

    print("Insira o custo de fábrica do seu carro ")
    val custo_fabrica = readln().toFloat()
    val perc_distribuidor = 0.28f
    val perc_impostos = 0.45f 
   
    val valor_distribuidor = custo_fabrica * perc_distribuidor
    
    val valor_impostos = custo_fabrica * perc_impostos
    
    val custo_carro = custo_fabrica + valor_impostos + valor_distribuidor
    
    println("O custo do carro será de R$ $custo_carro ")
    
    
}
```
## 13
```kotlin
fun main() {

    print("Insira valores para os coeficientes a, b, c, d, e, e f ")
    val a = readln().toFloat()
    val b = readln().toFloat()
    val c = readln().toFloat()
    val d = readln().toFloat()
    val e = readln().toFloat()
    val f = readln().toFloat()
    
    val x = ((c * e) - (b * f)) / ((a * e) - (b * d))
    val y = ((a * f) - (c * d)) / ((a * e) - (b * d))
    println("Os valores de x e y são, respectivamente: $x, e $y")
    
    
}
```
## 14

```kotlin
fun main() {

    print("Insira o valor atual do seu salário: ")
    val salario = readln().toFloat()

    val salario_final = salario * 1.25f

    println("O novo salário dos funcionários a partir do mês que vem será de R$ $salario_final")
}
```
## 15 
```kotlin
fun main() {

    print("Insira o valor atual do salário do funcionário: ")
    val salario = readln().toFloat()

    print("Insira o percentual de aumento desejado (apenas o número) ")
    val percentual = readln().toFloat()

    val salario_final = salario * (1 + percentual / 100)

    println("O novo salário do funcionário será de R$ $salario_final")
}
```

## 16 
```kotlin
fun main() {

    print("Insira o ano de nascimento: ")
    val ano_nascimento = readln().toInt()

    print("Insira o ano atual: ")
    val ano_atual = readln().toInt()

    val idade_anos = ano_atual - ano_nascimento

    val idade_meses = idade_anos * 12
    val idade_dias = idade_anos * 365
    val idade_semanas = idade_dias / 7

    println("Você tem: $idade_anos anos")
    println("$idade_meses meses")
    println("$idade_dias dias")
    println(" e $idade_semanas semanas")
}
```
## 17
```kotlin
fun main() {

    print("Qual o peso do saco de ração? (em kg) ")
    val peso_saco_kg = readln().toDouble()

    print("Quantas gramas são fornecidas para cada gato por dia? ")
    val racao_por_gato_g = readln().toDouble()

    val consumo_diario_g = racao_por_gato_g * 2  
    val consumo_total_5_dias_g = consumo_diario_g * 5

    val restante_g = (peso_saco_kg * 1000) - consumo_total_5_dias_g
    val restante_kg = restante_g / 1000  

    println("Após 5 dias, restarão %.2f kg de ração no saco".format(restante_kg))
}
```
## 18
```kotlin
fun main() {
    print("insira o valor para a variável A ")
    var A= readln().toDouble() 
    print("insira o valor para a variável B ")
    var B= readln().toDouble()
    print(" ")
    var temp= A 
    A = B
    B = temp
    println("Antes da troca: A= $temp; B= $A.")
    println("Após a troca: A= $A; B= $B") 
}

```
## 19
```kotlin
fun main() {

    print("Insira a altura da caixa(Em cm) ")
    var altura = readln().toFloat()
    
    print("Insira a largura da caixa(Em cm) ")
    var largura = readln().toFloat()
    
    print("Insira o comprimento da caixa(Em cm) ")
    var comprimento = readln().toFloat()
    var volume = altura * largura * comprimento
    
    print("O volume da caixa é de $volume  cm")
}
```
## 20
```kotlin 
fun main() {
    fun main() {

    print("Insira um valor inteiro (1 de 2): ")
    val a = readln().toInt()

    print("Insira um valor inteiro (2 de 2): ")
    val b = readln().toInt()

    val diferenca = a - b
    val quadrado_diferenca = diferenca * diferenca

    println("O resultado é $quadrado_diferenca")
}
```
## 21

```kotlin
fun main() {
    print("Insira um valor em dólar (US$): ")
    val valor_em_dolar = readln().toDouble()

    print("Insira o valor da cotação do dólar: ")
    val cotacao = readln().toDouble()
    val valor_em_real = valor_em_dolar * cotacao

    println("O valor convertido é de R$ %.2f".format(valor_em_real))
}
```

## 22

```kotlin
fun main() {
    print("Insira um valor numerico (1/3)" )
    var a = readln().toInt()
    print("Insira um valor numerico (2/3)" )
    var b = readln().toInt()
    print("Insira um valor numerico (3/3)" )
    var c = readln().toInt()
    var quadrado = (a*a) + (b*b) + (c*c)
    print("O resultado é $quadrado")
 
}
    
```
## 23

```kotlin
fun main() {
    print("Insira um valor (1 de 2): ")
    val a = readln().toDouble()

    print("Insira um valor (2 de 2): ")
    val b = readln().toDouble()

    println("Adição: $a + $b = ${a + b}")
    println("Subtração: $a - $b = ${a - b}")
    println("Multiplicação: $a * $b = ${a * b}")
    println("Divisão: $a / $b = ${a / b}")
}


```
## 24

```kotlin
import kotlin.math.pow

fun main() {
    print("Insira o valor do raio da esfera (em cm): ")
    val raio = readln().toDouble()
    val volume = (4.0 / 3) * 3.14159 * raio.pow(3)

    println("O volume da esfera é de $volume cm cúbicos")
}
 

```
## 25

```kotlin
import kotlin.math.pow

fun main() {
    print("Insira um valor numérico (inteiro) ")
    var numero = readln().toDouble()
   
    val sucessor = numero + 1
    val antecessor = numero - 1
    println("O sucessor do número é: $sucessor. " + " E seu antecessor é: $antecessor")
    
}

```
