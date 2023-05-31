Steganography: hide the fact that we've sent a message
Steganography in images is done by slightly modifying the each color plane to hide the desired data

**Bibliography:**
* https://github.com/gunjannandy/steganography
* https://github.com/LudicrousWhale/ImageSteganography
* https://www.kaggle.com/code/manuelkraus89/steganography-for-beginners/notebook
* https://wavelets.pybytes.com/
* https://pywavelets.readthedocs.io/en/latest/ref/dwt-discrete-wavelet-transform.html
* https://ieeexplore.ieee.org/document/4017747
* https://ieeexplore.ieee.org/document/9335027
* https://research.ijcaonline.org/volume68/number3/pxc3886848.pdf
* https://www.youtube.com/watch?v=TWEXCYQKyDc

**Wavelets in Python:**
* https://www.youtube.com/watch?v=eJLF9HeZA8I


**Roteiro sugerido para metodologia:**
- Passo 1: Preparação e Ambiente de Desenvolvimento 

Instale as bibliotecas necessárias para processamento de imagens e manipulação matemática, como OpenCV e NumPy. 

Configure seu ambiente de desenvolvimento e importe as bibliotecas necessárias no seu projeto. 

- Passo 2: Seleção da Imagem e Mensagem 

Escolha a imagem na qual você deseja esconder a mensagem. 

Prepare a mensagem que será oculta na imagem. Certifique-se de que a mensagem esteja no formato adequado para o processamento e que seja compatível com os métodos matemáticos que você irá utilizar. 

- Passo 3: Conversão da Imagem em Matriz Numérica 

Carregue a imagem escolhida e converta-a em uma matriz numérica utilizando a biblioteca OpenCV. 

A matriz numérica representará os pixels da imagem, permitindo a manipulação dos valores RGB (ou outro sistema de cores, dependendo da imagem). 

- Passo 4: Conversão da Mensagem em Sequência Numérica 

Converta a mensagem que será oculta em uma sequência numérica. Por exemplo, você pode utilizar a tabela ASCII para converter cada caractere da mensagem em um valor numérico correspondente. 

- Passo 5: Manipulação da Matriz da Imagem 

Determine um método matemático para esconder os dados da mensagem na matriz da imagem.

Exemplos de métodos:

Substituição dos bits menos significativos: substitua os bits menos significativos dos valores RGB de certos pixels da imagem pelos bits da sequência numérica da mensagem. 

Modificação da intensidade dos pixels: altere a intensidade dos pixels da imagem de acordo com os valores da sequência numérica da mensagem. 

- Passo 6: Geração da Imagem Modificada 

Após manipular a matriz da imagem, gere uma nova imagem modificada que contenha os dados da mensagem oculta. 

Certifique-se de salvar a imagem em um formato adequado e que preserva a qualidade dos dados. 

- Passo 7: Extração da Mensagem Oculta 

Para extrair a mensagem oculta da imagem, você precisará reverter o processo realizado na etapa anterior. 

Acesse a matriz numérica da imagem modificada e utilize os métodos matemáticos inversos para obter os valores correspondentes à sequência numérica da mensagem. 

Converta os valores numéricos de volta para caracteres ou formato de mensagem legível. 

- Passo 8: Testes e Validação 

Realize testes utilizando diferentes imagens e mensagens para verificar a eficácia do seu algoritmo de esteganografia. 

Valide os resultados comparando a mensagem original com a mensagem extraída da imagem modificada. 

- Passo 9: Documentação e Relatório 

Explicar os métodos utilizados, mostrando exemplos de imagens modificadas e resultados da extração da mensagem. 


Transformada de fourier pode ser aplicada na etapa de pré-processamento da imagem e na extração da mensagem oculta.
Antes de ocultar a mensagem na imagem, pode utilizar para identificar regiões de baixa frequência e esconder a mensagem nessas áreas de forma a minimizar o impacto visual na imagem final.
Para recuperar a mensagem da imagem, também pode ser aplicada a transformada, podem ser aplicados métodos de filtragem ou outros algoritmos de processamento de frequência. 


Métodos matemáticos para esconder mensagens em imagens:
- Discrete Cosine Transform (DCT)
- Discrete Fourier Transform (DFT)
- Discrete Wavelet Transform (DWT)


Utilizar wavelet morlet
Escolher as wavelet mother
Como iremos aplicar várias etapas, fica difícil alguém descobrir o que foi escondido na imagem pois necessita saber exatamente em qual ordem foi aplicado o que
 



![image](https://github.com/alinenunessouza/dps-steganography/assets/72985725/1ee112f4-8811-4214-93a7-130b2a2f9887)

G. R. Lee, R. Gommers, F. Wasilewski, K. Wohlfahrt and A. O’Leary, PyWavelets/pywt: PyWavelets V1.0.3, Apr. 2019, [online] Available: https://doi.org/10.5281/zenodo.2634243.