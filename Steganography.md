Hide the fact that we've sent a message 

Steganography in images is done by slightly modifying the each color plane to hide the desired data

Métodos matemáticos para esconder mensagens em imagens:
- Discrete Cosine Transform (DCT)
- Discrete Fourier Transform (DFT)
- Discrete Wavelet Transform (DWT)

**Transformada de fourier** pode ser aplicada na etapa de pré-processamento da imagem e na extração da mensagem oculta.
Antes de ocultar a mensagem na imagem, pode utilizar para identificar regiões de baixa frequência e esconder a mensagem nessas áreas de forma a minimizar o impacto visual na imagem final.
Para recuperar a mensagem da imagem, também pode ser aplicada a transformada, podem ser aplicados métodos de filtragem ou outros algoritmos de processamento de frequência. 