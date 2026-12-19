# NOBI

**Monitoramento do veículo em tempo real, no celular.**

O NOBI lê os dados do carro pela porta OBD-II com um ESP32 e mostra tudo em um painel digital: velocidade, RPM, temperaturas, combustível, bateria e mais.

> **Projeto em desenvolvimento.** O aplicativo funciona em emulador. A conexão com o ESP32 e a leitura no carro ainda estão em validação.

<p align="center">
  <img src="imagens/dashboard-deitado.png" alt="Dashboard do NOBI com o celular deitado, em modo de demonstração" width="800">
</p>

## Telas

| Início | Conexão | Dashboard | Personalizar |
|:---:|:---:|:---:|:---:|
| <img src="imagens/inicio.png" alt="Tela inicial com os botões de conectar, abrir dashboard e ver demonstração" width="200"> | <img src="imagens/conexao.png" alt="Tela de busca do NOBI por Bluetooth" width="200"> | <img src="imagens/dashboard.png" alt="Dashboard com velocidade, conta-giros e seis indicadores" width="200"> | <img src="imagens/personalizar.png" alt="Escolha da cor do painel: azul, vermelho, verde ou roxo" width="200"> |

As imagens do painel foram feitas no **modo de demonstração**, em um emulador Android. Os valores são fictícios.

## Como funciona

```mermaid
flowchart LR
    A[Carro<br>porta OBD-II] -->|CAN| B[Transceptor<br>3,3 V]
    B --> C[ESP32]
    C -->|Bluetooth| D[Aplicativo Android]
    C -->|Wi-Fi| E[Painel no navegador]
```

1. O ESP32 pergunta os dados à central do carro pela rede CAN.
2. O firmware converte as respostas em valores como km/h, RPM e °C.
3. O celular recebe esses valores e atualiza o painel.

O ESP32 usa um modo por vez, Bluetooth ou Wi-Fi, escolhido ao gravar o firmware.

## Dados monitorados

| Dado | Origem |
|---|---|
| Velocidade | Carro |
| RPM | Carro |
| Temperatura do motor | Carro |
| Posição do acelerador | Carro |
| Temperatura do óleo | Carro, se ele informar |
| Nível de combustível | Carro, se ele informar |
| Tensão da bateria | Carro, se ele informar |
| Autonomia | Estimativa, a partir do nível de combustível |

Quando o carro não informa um dado, o aplicativo mostra **indisponível**. Ele não inventa valores.

## Recursos

- Painel em tempo real, com o celular em pé ou deitado
- Funciona sem internet
- Quatro cores: azul, vermelho, verde e roxo
- Reconexão automática se o Bluetooth cair
- Modo de demonstração para conhecer o painel sem o carro
- Leitura de códigos de falha pelo painel Wi-Fi, sem apagar nada do carro

## Hardware

- ESP32-WROOM-32 DevKit V1
- Transceptor CAN de 3,3 V, como o SN65HVD230
- Conector OBD-II

| De | Para |
|---|---|
| ESP32 GPIO 17 | TX do transceptor |
| ESP32 GPIO 16 | RX do transceptor |
| ESP32 3V3 e GND | Alimentação do transceptor |
| CANH | Pino 6 da OBD-II |
| CANL | Pino 14 da OBD-II |
| GND | Pino 5 da OBD-II |

> **Atenção:** o pino 16 da OBD-II tem 12 V. Nunca o ligue ao ESP32. Monte a fiação com tudo desligado e faça os testes com o carro parado.

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Firmware | C++ no Arduino IDE, para ESP32 |
| Comunicação com o carro | OBD-II sobre CAN, 500 kbit/s |
| Comunicação com o celular | Bluetooth Low Energy ou Wi-Fi |
| Aplicativo | Flutter e Dart |
| Painel | HTML, CSS e JavaScript |

## Situação do projeto

- [x] Firmware com leitura OBD-II
- [x] Painel Wi-Fi no navegador
- [x] Aplicativo Android, testado em emulador
- [ ] Conexão do aplicativo com o ESP32 real
- [ ] Validação no carro
- [ ] Diagnóstico de falhas pelo aplicativo
- [ ] Tela TFT no veículo
- [ ] Versão para iPhone

## Repositórios

| Repositório | Conteúdo |
|---|---|
| [NobiDash-app](https://github.com/Nobi-Tech/NobiDash-app) | Aplicativo Android |
| [NobiTech-firmware-](https://github.com/Nobi-Tech/NobiTech-firmware-) | Firmware do ESP32 |

Os dois são privados no momento: os links só abrem para quem tem acesso.
