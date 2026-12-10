# Battery-Monitoring-System-V1

Projeto de Monitoramento de Parâmetros Elétricos e Térmicos de Duas Células de Bateria de 4 V

## Descrição

O projeto realiza a medição da tensão e da corrente utilizando o sensor INA219 com o protocolo I²C, além de monitorar a temperatura através de um termistor NTC222 conectado a um conversor ADC. 

Quando a temperatura de uma das duas células ultrapassa um determinado limiar (threshold), um buzzer é acionado como mecanismo de alerta.

A montagem do circuito em protoboard foi necessária para validar o circuito (teste em bancada), antes da produção da placa de circuito impresso do mesmo.

<img width="864" height="644" alt="image2" src="https://github.com/user-attachments/assets/20fb2ef1-821b-48f1-864e-41f16faad96a" />

## Lista de Materiais

- Duas células de bateria de 4 V
- Dois sensores de corrente e tensão INA219
- Dois termistores NTC 222
- Dois resistores de 10 kΩ
- Dois resistores de 1 kΩ
- Buzzer
- Arduino Uno R3
- Protoboard

## Coneções

<img width="933" height="610" alt="image8" src="https://github.com/user-attachments/assets/47d35b67-6dc3-4879-a6f1-4c66449a1143" />

Projeto realizado para disciplica de Laboratório de Sistemas Embarcados
Feito por: Igor Dela Costa de Oliveira e Thomas Johann Hillermann Gomes


