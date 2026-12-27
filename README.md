# NOBI

**Monitoramento do veículo em tempo real, no celular.**

O NOBI lê os dados do carro pela porta OBD-II com um ESP32 e mostra tudo em um painel digital: velocidade, RPM, temperaturas, combustível, bateria e mais.

> **Projeto em desenvolvimento.** A leitura dos dados pelo ESP32 já foi testada em um Volkswagen Virtus 2021. O aplicativo Android funciona em emulador, e a conexão dele com o ESP32 ainda está em validação.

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
flowchart TD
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

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Firmware | C++ no Arduino IDE, para ESP32 |
| Comunicação com o carro | OBD-II sobre CAN, 500 kbit/s |
| Comunicação com o celular | Bluetooth Low Energy ou Wi-Fi |
| Aplicativo | Flutter e Dart |
| Painel | HTML, CSS e JavaScript |
