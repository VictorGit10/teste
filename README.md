# Tally Manual

Tally manual para câmeras, em um único `index.html`, feito para celular (Android e iOS).

- **Controlador** marca qual câmera (1–4) está no ar, ou nenhuma (0).
- **Operadores** veem a tela inteira em **vermelho (NO AR — NÃO MEXA NA CÂMERA)** ou **verde (LIVRE)**.
- Entrada na sala por **QR code**: no controlador, toque em **QR**, escolha a câmera e o operador escaneia com a câmera do celular.
- Sincronização em tempo real via MQTT sobre WebSocket (`wss://broker.emqx.io:8084/mqtt`), tópico `tally-manual-br/<SALA>/estado`, `qos: 1`, `retain: true`.
- Vibração ao mudar de estado e Screen Wake Lock para manter a tela acesa.

Links diretos: `?sala=MINHASALA&cam=2` entra direto como Câmera 2; `?sala=MINHASALA&cam=ctl` como controlador.

> O broker é público: use um código de sala pouco óbvio (botão **Gerar**).
