# Chassis Robótica 2WD

## Montagem:

### 1°passo:

soldar os fios nos motores

### 2°passo:

colocar os motores na caixa de redução

### 3°passo:

testar as rodas e suporte de pilhas (ligando os fios dos motores diretamente nos fios do suporte de pilha)

### 4°passo:
![1](https://github.com/user-attachments/assets/d9fca822-73ef-45bc-8b29-f941d4358031)

### 5°passo:
![2](https://github.com/user-attachments/assets/c61595fb-cc78-45dc-8450-7f15eed1a5c5)

### 6°passo:

Plugar cada econders (2 unidades) na caixinha dos 2 motores (lado de dentro)

### 7°passo:

Plugar cada roda (2 unidades) na caixinha dos motores (lado de fora)

### 8°passo:

Passar os fios dos motores para o lado de cima da base

### 9°passo:
![4](https://github.com/user-attachments/assets/c18f701a-e9d3-4bf4-a697-ea019c45aecb)

### 10°passo:
![3](https://github.com/user-attachments/assets/bd887ef1-835b-43f1-9f60-98ec499ccb75)

### 11°passo:
![5](https://github.com/user-attachments/assets/277f3a04-c5df-4e4a-9b2f-876a29742313)

### 12°passo:
![6](https://github.com/user-attachments/assets/f3a86d68-f508-4405-98e8-69dc0a544067)

# Ligação dos fios:

### 1°passo: 
Pegar o fio de alimentação das pilhas FIO VERMELHO (bateria) e ligar no no pino do interruptor no pino do meio COMUM do interruptor

### 2°passo:
Puxar um rabicho do interruptor do terminal, para o CI l293D ponte H (pino 8 Vs) FIO VERMELHO

### 3°passo:
ligar o GND da bateria na Ponte H (pino 4 CI L293D )e  no GND arduino, fio Preto

### 4°passo: 
Ligar o pino arduino VIN (fio Vermelho) na ponte H (pino 8 VS, do CI l293D)

### 5°passo:

Fazer os rabixos do GND dos pinos (4,5 e 13, 12 do CI l293D) pq temos que ligar a trilha de cima da proabord(rabixo Azuis para  gnd)

### 6°passo:

fazer os rabixos da porta 5V do arduino para o CI L293D na Pino 1, para ligar a trilha de cima da proabord(rabixo Branco para o 5V)

### 7°passo:

ligar o motor 1 nos pino 3 e 6(OUTPUT) do CI l293D, fios verde

### 8°passo:
ligar os fios laranjas nas portas digitais do arduino PWM 5 e 6  e mandar para o CI L293D nos pino  2 e 7 (input)fio laranja

### 9°passo:
ligar  o motor 2 nos pino 11 e 14 (OUTPUT) do CI L293D, FIOS AZUIS

### 10°passo:
ligar os fios ROxos nas portas digitais do arduino PWM 9 e 10 e puxar para o CI L293D nos pino 10 e 15 (input) FIO ROXO

##fazer o teste de Robô: 

### Código Teste:
###Enunciado:
Fazer ele ir para frente,
Pare,
Dar Ré,
Pare,
180° Graus para direita,
180° Graus para Esquerda.

###Software usado: IDE ARDUINO

### Código:










.....

# Ligar o sonar: 

### 1°passo:


























