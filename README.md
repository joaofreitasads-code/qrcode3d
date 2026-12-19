# Prime QR – Gerador de QR Codes em 3D

Transforma Pix, Instagram, cardápios, Wi-Fi, WhatsApp e links em placas, chaveiros e suportes 3D prontos para imprimir.

- Arquivo único (`index.html`), funciona direto no navegador, sem servidor.
- Exporta 3MF em 2 cores (base + relevo), STL único e STLs separados (.zip).
- Pix no padrão BR Code do Banco Central (com CRC), com validação de CPF, CNPJ, celular, e-mail e chave aleatória.
- Assistente tira-dúvidas embutido. Para ligar a uma IA externa, preencha `IA_ENDPOINT` no `index.html`
  (recebe `{pergunta, contexto, historico}` e devolve `{resposta}`).

Bibliotecas incluídas: three.js r128 (MIT), qrcode-generator (MIT, Kazuhiko Arase), opentype.js (MIT), fonte Montserrat (SIL Open Font License).
