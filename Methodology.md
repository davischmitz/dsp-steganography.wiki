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

















Utilizar:

wavelet morlet

Discrete Wavelet Transform (DWT)

Escolher as wavelets mother

Como iremos aplicar várias etapas, fica difícil alguém descobrir o que foi escondido na imagem pois necessita saber exatamente em qual ordem foi aplicado o que
 

