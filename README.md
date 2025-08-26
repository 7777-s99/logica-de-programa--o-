# logica de programação 
curso de logica de progamação
passo a passo 
primeiro abrir seu linux, escolher seu projeto e abrir o NANO
fazer corretamente os comandos do seu projeto
testar ele e logo depois salvar
minha calculadora criada por mim
#!/bin/bash

echo "==== CALCULADORA SIMPLES ===="
echo "Escolha uma operação:"
echo "1 - Adição"
echo "2 - Subtração"
echo "3 - Multiplicação"
echo "4 - Divisão"
read -p "Opção: " opcao

read -p "Digite o primeiro número: " num1
read -p "Digite o segundo número: " num2

case $opcao in
  1)
    resultado=$((num1 + num2))
    echo "Resultado: $resultado"
    ;;
  2)
    resultado=$((num1 - num2))
    echo "Resultado: $resultado"
    ;;
  3)
    resultado=$((num1 * num2))
    echo "Resultado: $resultado"
    ;;
  4)
    if [ "$num2" -ne 0 ]; then
      resultado=$(echo "scale=2; $num1 / $num2" | bc)
      echo "Resultado: $resultado"
    else
      echo "Erro: divisão por zero!"
    fi
    ;;
  *)
    echo "Opção inválida!"
    ;;
esac
#!/bin/bash

echo "==== CALCULADORA SIMPLES ===="
echo "Escolha uma operação:"
echo "1 - Adição"
echo "2 - Subtração"
echo "3 - Multiplicação"
echo "4 - Divisão"
read -p "Opção: " opcao

read -p "Digite o primeiro número: " num1
read -p "Digite o segundo número: " num2

case $opcao in
  1)
    resultado=$((num1 + num2))
    echo "Resultado: $resultado"
    ;;
  2)
    resultado=$((num1 - num2))
    echo "Resultado: $resultado"
    ;;
  3)
    resultado=$((num1 * num2))
    echo "Resultado: $resultado"
    ;;
  4)
    if [ "$num2" -ne 0 ]; then
      resultado=$(echo "scale=2; $num1 / $num2" | bc)
      echo "Resultado: $resultado"
    else
      echo "Erro: divisão por zero!"
    fi
    ;;
  *)
    echo "Opção inválida!"
    ;;
esac

