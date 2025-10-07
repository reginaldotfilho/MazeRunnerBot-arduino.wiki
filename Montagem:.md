# Chassis Robótica 2WD

## Montagem:

## 1°passo:

![1 - (1)](https://github.com/user-attachments/assets/6a812952-0680-4389-b54d-5d43359ebdb6)

## 2°passo:

![1 -](https://github.com/user-attachments/assets/fa66095a-3dd1-447c-9880-598622134635)

## 3°passo:

![1 - (1)](https://github.com/user-attachments/assets/319413b5-be42-4464-ad70-a26e5ed1fe38)

## 4°passo:

![1](https://github.com/user-attachments/assets/d9fca822-73ef-45bc-8b29-f941d4358031)

## 5°passo:
![2](https://github.com/user-attachments/assets/c61595fb-cc78-45dc-8450-7f15eed1a5c5)

## 6°passo:
![3](https://github.com/user-attachments/assets/bd887ef1-835b-43f1-9f60-98ec499ccb75)

## 7°passo:
![4](https://github.com/user-attachments/assets/c18f701a-e9d3-4bf4-a697-ea019c45aecb)

## 8°passo:
![1 - (2)](https://github.com/user-attachments/assets/60475c1d-67b2-481c-bb54-dc524262d2cb)

## 9°passo:
![6](https://github.com/user-attachments/assets/f3a86d68-f508-4405-98e8-69dc0a544067)

## 10°passo:

![1 - (1)](https://github.com/user-attachments/assets/b0791033-9a38-4ae9-b446-ac17a2d3fb42)

## Chassis Completo:

<img width="2560" height="1440" alt="1 -" src="https://github.com/user-attachments/assets/b1b8a5cb-39e6-4d02-ae2c-a0bbd16a432b" />


# Ligação dos fios:

## 1°passo: 
Pegar o fio de alimentação das pilhas FIO VERMELHO (bateria) e ligar no no pino do interruptor no pino do meio COMUM do interruptor

## 2°passo:
Puxar um Jumper do interruptor do terminal, para o CI l293D ponte H (PINO 8 = VS) FIO VERMELHO

## 3°passo:
ligar o GND da bateria na Ponte H (pino 4 CI L293D )e  puxar um jumper para GND do arduino, fio Preto

## 4°passo: 
Ligar o pino arduino VIN (fio Vermelho) na ponte H (pino 8 VS, do CI l293D)

## 5°passo:

Fazer os jumpers do GND dos pinos (4,5 e 13, 12 do CI l293D) pq temos que ligar a trilha de cima da proabord(Jumpers Azuis para o GND)

## 6°passo:

fazer os Jumpers da porta 5V do arduino para o CI L293D na (Pino 1, Enable), para ligar a trilha de cima da proabord(JUMPER Branco para o 5V)

## 7°passo:

ligar o primeiro motor nos pino 3 e 6(OUTPUT) do CI l293D, fios verde

## 8°passo:
ligar os fios laranjas nas portas digitais do arduino PWM 5 e 6  e mandar para o CI L293D nos pino  2 e 7 (input)fio laranja

## 9°passo:
ligar  o motor 2 nos pino 11 e 14 (OUTPUT) do CI L293D, FIOS AZUIS

## 10°passo:
ligar os fios Roxos nas portas digitais do arduino PWM 9 e 10 e puxar para o CI L293D nos pino 10 e 15 (input) FIO ROXO

## 11°passo:
Ligar o sensor Sonar HC-SR04 ultrassônico,

# Software:

### IDE Arduino
Link: https://www.arduino.cc/en/software

### Passo a passo para baixar e instalar:
1. Acesse o link acima.
2. Clique na versão correspondente ao seu sistema operacional (Windows, Mac ou Linux).
3. Baixe o instalador.
4. Execute o instalador e siga as instruções para completar a instalação.
5. Abra a IDE e verifique se funciona corretamente.


### Tinkercad
Link: https://www.tinkercad.com/

### Passo a passo para acessar:
1. Acesse o link acima.
2. Clique em "Join Now" ou "Sign In".
3. Crie uma conta gratuita ou entre com sua conta existente.
4. No painel, escolha "Circuits" para criar e simular o esquema elétrico do robô.


























